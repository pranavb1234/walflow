# 03 — CDC data plane: PostgreSQL to Redis

## Prerequisites

Read [Foundations](00-foundations.md), especially transactions, WAL/LSN, logical replication, publications, slots, and at-least-once delivery. Read [Control plane](02-control-plane.md) to understand how a saved pipeline launches this work.

## 1. The data plane's job

The data plane converts a committed source-database row change into a durable buffered event. It begins only after an administrator starts a saved pipeline.

```mermaid
sequenceDiagram
  participant PG as PostgreSQL WAL / pgoutput
  participant R as Go replication loop
  participant D as Event decoder
  participant X as Redis Stream cdc:events
  PG->>R: Begin
  PG->>R: Relation + Insert/Update/Delete
  R->>D: cache relation, decode and buffer changes
  PG->>R: Commit(commit LSN)
  D-->>R: events with stable LSN:sequence IDs
  R->>X: XADD all committed events
  X-->>R: success
  R->>PG: StandbyStatusUpdate(ack commit LSN)
```

The key rule is highlighted in the last three steps: **Redis publish first, PostgreSQL LSN acknowledgement second**.

## 2. How a pipeline starts the replication loop

`createPipeline()` eventually calls `launchPipeline()` in `worker/cmd/server/main.go`.

```text
launchPipeline(pipeline ID)
  -> pipelineManager allows only one active job
  -> Store.GetPipelineWithConnection()
       -> decrypt saved connection URL only in memory
  -> redis.NewPipelineStreamPublisher(redis client, pipeline ID)
  -> replication.Run(context, replication.Config, publisher, logger)
```

The `replication.Config` contains the source URL, deterministic slot name, publication name, and selected table list. The publisher is injected through a small interface. This keeps protocol decoding independent of Redis details and makes it easy to reason about the guarantee: `Run` only acknowledges commit progress after the publisher returns success.

## 3. Replication setup in detail

The implementation is `worker/internal/replication/replication.go` and uses `pgx`/`pglogrepl` rather than polling tables.

### 3.1 Validate prerequisites

Before starting replication, `verifyPrerequisites()` performs safe checks:

1. Connect using the saved direct PostgreSQL URL.
2. Check `SHOW wal_level` where the provider exposes it; logical replication requires `logical`.
3. Check whether the current role has replication capability (`rolreplication`) and surface provider/permission errors clearly.

This prevents a misleading “pipeline started” state for a source that can handle ordinary SQL but cannot stream WAL. There is no silent fallback to polling, because polling has different semantics and would make the project's CDC claim false.

### 3.2 Create/use the publication

`ensurePublication()` issues a fixed, identifier-quoted `CREATE PUBLICATION ... FOR TABLE ...` statement for selected tables. It uses `pgx.Identifier` quoting, so an unusual schema/table name is treated as an identifier rather than executable SQL.

The publication belongs in the source database. It tells PostgreSQL exactly which table changes to expose to this pipeline.

### 3.3 Create/use the replication slot

The replication connection is opened with a URL configured for `replication=database`. `ensureSlot()` uses PostgreSQL logical-replication commands to create the named slot with the `pgoutput` plugin if it does not already exist.

If the slot already exists, the connector reuses it rather than beginning from an arbitrary position. The slot's confirmed position is PostgreSQL's retained recovery point for that consumer.

Slots are powerful and require operational care: an inactive slot can force PostgreSQL to retain WAL, consuming disk. CDC Lite surfaces failures but does not yet implement sophisticated monitoring/auto-recovery for abandoned slots.

### 3.4 Start replication

`pglogrepl.StartReplication()` requests logical replication with:

- output plugin: `pgoutput`
- protocol version: 1
- publication name: the deterministic pipeline publication

From then on the server reads PostgreSQL CopyData messages in a loop.

## 4. Receiving messages

`readMessages()` waits for messages on the replication connection.

There are two notable wire-level cases:

| Input | Handling | Why |
| --- | --- | --- |
| Primary keepalive | If PostgreSQL requests a reply, send a standby status update. | Avoids the source deciding a healthy consumer is dead. |
| XLogData | Extract WAL data, parse with `pglogrepl.Parse`, then pass it to the decoder. | Contains `Begin`, row messages, `Commit`, and relation metadata. |

During development, the connector logs parsed message types (`Begin`, `Relation`, `Update`, `Commit`, etc.). That was useful proof that Neon logical replication was working before full JSON event decoding was added.

## 5. Relation metadata cache

`worker/internal/replication/event.go` owns the event decoder. A PostgreSQL `RelationMessage` contains a relation ID, schema/table name, columns, type OIDs, and replica-identity information. The decoder stores it in a map:

```text
relation ID -> relation metadata -> ordered column descriptions
```

Later row tuples contain positional values, not repeated column names. The relation cache converts a tuple into readable JSON like:

```json
{
  "id": 1,
  "name": "Ada Updated",
  "email": "ada@example.com",
  "created_at": "2026-11-14T15:56:49.154491Z"
}
```

This cache lives in memory and is rebuilt from relation messages when the replication stream provides them. It is not product metadata and does not need SQLite persistence.

## 6. Decoding tuples and supported types

The decoder intentionally supports the types needed by the sample schema rather than attempting PostgreSQL's entire type system.

| Sample type | Typical decoded JSON form | Reason |
| --- | --- | --- |
| `text` | JSON string | User names/emails/statuses. |
| `int2`, `int4`, `int8` | JSON number | IDs/user IDs. |
| `bool` | JSON boolean | Common basic type. |
| `numeric` | JSON number-compatible value | Order amounts. Numeric handling avoids treating money as a Go float where possible. |
| timestamp/timestamptz | ISO-8601/RFC3339 string | `created_at`. |
| SQL `NULL` | JSON `null` | Preserves absence rather than using an invented string. |

For other types the limited decoder uses a safe string representation rather than claiming full universal type support. That is appropriate for the project scope; broader type fidelity would be a dedicated roadmap item.

## 7. Transaction buffering: exact behavior

The decoder has an in-memory `changes` slice for the current transaction.

```text
Begin message
  -> reset changes slice

Insert / Update / Delete message
  -> decode tuple(s) using relation cache
  -> append rowChange to changes slice

Commit message
  -> transform buffered rowChanges into Event values
  -> set same commit_lsn on each event
  -> set IDs commit_lsn:1, commit_lsn:2, ... in observed order
  -> return event batch to replication loop
```

For inserts, `after` and the top-level `data` describe the new row. For updates, the event can include both `before` and `after` when PostgreSQL sends sufficient old-row data; top-level `data` represents the after image. For deletes, `data` represents old data and `before` is included when available.

Example event:

```json
{
  "id": "0/1C25AF0:1",
  "table": "users",
  "operation": "update",
  "commit_lsn": "0/1C25AF0",
  "data": { "id": 1, "name": "Ada Updated" },
  "before": { "id": 1, "name": "Ada Lovelace" },
  "after": { "id": 1, "name": "Ada Updated" },
  "created_at": "2026-11-14T17:25:12Z"
}
```

### Why `REPLICA IDENTITY FULL` appeared in the sample

PostgreSQL needs to know which older row columns to send on updates/deletes. A primary key is usually enough to identify a row, but it may not include every old column. The sample SQL sets `REPLICA IDENTITY FULL` on `users` and `orders` so demonstrations can show richer before-images. CDC Lite warns about identity but never silently changes a customer's table setting.

## 8. Redis publishing

`worker/internal/redis/redis.go` implements `StreamPublisher.Publish(events)`.

For every decoded event it:

1. JSON-marshals the complete event payload.
2. Adds it to `cdc:events` using `XADD`.
3. Stores convenient indexed-style fields alongside the payload: `event_id`, `table`, `operation`, `commit_lsn`, and `pipeline_id`.
4. Executes the write sequence through a Redis transaction pipeline.

The `pipeline_id` is especially important after the project became customer-configurable. It lets the delivery loop find only sinks linked to the pipeline that produced the event.

## 9. Acknowledge only after Redis succeeds

After a PostgreSQL `Commit`:

```text
events = decoder.Process(commit)
if events exist:
    publisher.Publish(events)
    if Publish fails:
        return error / do NOT acknowledge LSN
acknowledgeCommit(commit.TransactionEndLSN)
```

The acknowledgement is a `pglogrepl.StandbyStatusUpdate` whose write/flush/apply positions advance to the transaction's ending LSN.

### Failure matrix

| Failure point | What happens | Result |
| --- | --- | --- |
| Source row change before Commit | Rows stay only in decoder memory. | No event is published. |
| Process dies before Redis publish | Slot has not been acknowledged. | PostgreSQL can resend after restart; no acknowledged loss. |
| Redis write fails | Connector does not acknowledge LSN. | PostgreSQL resends later; connector reports error. |
| Redis write succeeds, process dies before LSN acknowledgement | Redis has event but PostgreSQL will resend. | Duplicate possible; safe with event-ID dedupe. |
| LSN acknowledged only after Redis success | Redis has durable buffered event first. | This is the intended safety invariant. |

This is the best technical point to emphasize in an interview. The system chooses duplicates over silent loss.

## 10. Why this is not exactly-once

There is no single transaction that atomically commits both PostgreSQL slot acknowledgement and Redis `XADD`; they are different systems. A crash between them creates duplicates. Later, another crash between Redis delivery and receiver acknowledgement can create another duplicate at the webhook boundary.

The design handles this honestly:

- event IDs are stable per committed LSN/sequence
- downstream receivers should record processed IDs
- CDC Lite never promises exactly once

## 11. How to explain the full CDC path in 30 seconds

> “When a pipeline starts, the server validates logical replication, creates or reuses a publication and `pgoutput` slot, and reads the WAL stream. Relation messages populate a metadata cache, row messages are decoded but held in a transaction buffer, and Commit turns them into ordered events with `commitLSN:sequence` IDs. The connector writes those events to Redis first; only then does it advance PostgreSQL's acknowledged LSN. So a crash can duplicate, but it should not lose an acknowledged committed event.”

## 12. Check-yourself questions

1. Why not publish on every `Insert` message immediately?
2. Why is a relation cache necessary?
3. What is the difference between a publication and a slot?
4. What creates duplicate events in this design?
5. Why is direct/non-pooled source access important for managed PostgreSQL providers?

Answers: (1) The enclosing transaction could roll back. (2) Tuples identify values by column position. (3) Publication filters tables; slot preserves consumer progress. (4) Any crash after a downstream write but before upstream acknowledgement. (5) Logical replication needs a long-lived replication-capable PostgreSQL connection; poolers often do not support that protocol.
