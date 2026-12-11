# 00 — Foundations and vocabulary

## Prerequisites

None. This chapter supplies the vocabulary needed for the rest of the guide. Read it before looking at the Go code.

## 1. The problem CDC Lite solves

An application often needs to react when data changes in a database. For example, when an `orders` row becomes `paid`, another system might send a receipt, update analytics, or notify a warehouse.

The simplest approach is for the application that changes the row to call every downstream service directly. That creates coupling: every writer must know about every downstream action, and a temporary downstream outage can break the original transaction.

**Change Data Capture (CDC)** separates those concerns. It observes committed database changes and represents them as events. CDC Lite observes PostgreSQL `INSERT`, `UPDATE`, and `DELETE` changes, turns them into JSON, buffers them in Redis, and delivers them to a webhook.

CDC Lite does not replace PostgreSQL. PostgreSQL remains the source of truth. CDC Lite is an event bridge attached to it.

## 2. PostgreSQL transactions and Commit

A **transaction** is a group of database changes that succeeds or fails as one unit. Consider:

```sql
BEGIN;
UPDATE users SET name = 'Ada Updated' WHERE id = 1;
INSERT INTO orders (user_id, amount, status) VALUES (1, 19.99, 'paid');
COMMIT;
```

Before `COMMIT`, other database clients must not treat the changes as permanently successful. If the transaction instead runs `ROLLBACK`, none of its changes should be emitted as business events.

This is why CDC Lite does **not** publish events immediately when it sees an `Update` or `Insert` protocol message. It buffers them and publishes only after the matching PostgreSQL `Commit` message. This is one of the most important implementation decisions in the project.

## 3. WAL: PostgreSQL's change log

PostgreSQL writes changes to its **Write-Ahead Log (WAL)** before considering a transaction durable. WAL exists primarily for database crash recovery and replication.

Each position in WAL is an **LSN** (Log Sequence Number), shown as a value such as `0/1C25AF0`. Think of an LSN as an ordered bookmark in the database change history, not as a row ID.

CDC Lite uses the committed LSN for two reasons:

1. It tells PostgreSQL how far the consumer has safely processed changes.
2. Together with a per-transaction sequence number, it makes a stable event ID: `0/1C25AF0:1`.

## 4. Logical replication, publications, and slots

PostgreSQL has physical replication (copy every low-level database change) and **logical replication** (decode row-level changes in a usable form). CDC Lite uses logical replication.

These terms matter:

| Term | Meaning | CDC Lite use |
| --- | --- | --- |
| `wal_level=logical` | PostgreSQL setting that emits enough information for logical decoding. | The connector checks it before starting. |
| Publication | A named PostgreSQL object that says which tables publish changes. | One is created for a pipeline's selected tables. |
| Replication slot | A durable PostgreSQL cursor/bookmark for a replication consumer. PostgreSQL retains needed WAL until the slot advances. | One deterministic slot per pipeline. |
| `pgoutput` | PostgreSQL's built-in logical replication output protocol. | The Go connector parses its messages using `pglogrepl`. |
| Replica identity | Information PostgreSQL includes for identifying old rows during `UPDATE`/`DELETE`. | The UI reports tables without a primary key or sufficient identity; the project does not secretly change it. |

A publication answers “which tables?” A slot answers “how far has this consumer safely read?” They are different objects and both are needed.

## 5. `pgoutput` messages

The connector receives a protocol stream rather than SQL result rows. Important message types are:

| Message | Meaning | What CDC Lite does |
| --- | --- | --- |
| `Begin` | A source transaction starts. | Clears the in-memory transaction buffer. |
| `Relation` | Describes a table and its columns. | Caches relation metadata so tuple values get column names. |
| `Insert` | A row was inserted. | Decodes and buffers an after-image. |
| `Update` | A row changed. | Decodes and buffers before/after data when PostgreSQL supplies it. |
| `Delete` | A row was removed. | Decodes and buffers old row data when supplied. |
| `Commit` | The transaction became durable. | Assigns commit LSN/event IDs, publishes buffered events, then acknowledges the LSN. |
| Keepalive | PostgreSQL asks whether the consumer is alive. | Sends a status reply when requested. |

The `Relation` cache is necessary because a tuple contains values ordered by column position; it does not carry the human-readable column name every time.

## 6. Redis Streams

Redis is an in-memory data store. A **Redis Stream** is an append-only, ordered log of messages. CDC Lite uses one stream, `cdc:events`, as a buffer between capture and webhook delivery.

Why a stream instead of calling the webhook directly from the replication loop?

- Capturing a database change and delivering a webhook are separate concerns.
- A slow/unavailable endpoint should not make the connector perform HTTP in its WAL-reading loop.
- The dashboard can read recent events from the same stream.
- Consumer groups give the delivery loop acknowledgement and pending-message behavior.

Each Redis stream entry gets a Redis-generated stream ID, for example `1794678276158-0`. This is different from CDC Lite's stable business event ID such as `0/1C25AF0:1`.

## 7. Consumer groups and acknowledgements

A Redis consumer group lets consumers read entries and explicitly acknowledge successful handling with `XACK`.

CDC Lite's server creates a delivery consumer group named `server-delivery`:

1. `XREADGROUP` reads an event.
2. It delivers the event to enabled sinks for the same pipeline.
3. If all relevant deliveries succeed, it calls `XACK`.
4. If a delivery fails, it leaves the entry pending so the loop can try again.

This is deliberately simple. It is not a complete production retry scheduler: no exponential backoff, retry limit, dead-letter queue, or multiple worker ownership scheme exists.

## 8. At-least-once, not exactly-once

CDC Lite offers an **at-least-once** path at important boundaries. It can emit a duplicate if it writes to Redis successfully and crashes before telling PostgreSQL that the LSN is safe. PostgreSQL will send the same committed changes again after reconnect.

That is safer than losing an event. The receiver should deduplicate using the stable event ID.

Exactly-once would require coordinated atomic state across PostgreSQL, Redis, HTTP receiver, and any receiver-side database. That is much more complicated and is intentionally outside this student project.

## 9. Webhooks and HMAC signatures

A webhook is an HTTP request sent to a URL chosen by the customer. CDC Lite sends a JSON body and these headers:

- `X-CDC-Event-Id`
- `X-CDC-Timestamp`
- `X-CDC-Signature: v1=<hex hmac>`

The signature is `HMAC-SHA256(secret, timestamp + "." + rawBody)`. An HMAC lets the receiver verify that a sender with the shared secret created the message and that the body was not changed in transit.

The timestamp is included in the signed input so a receiver can optionally reject very old requests and reduce replay risk. The included sample receiver verifies the signature; real receivers should also store event IDs to deduplicate.

## 10. Control plane versus data plane

This distinction gives you a clean system-design explanation.

**Control plane** means configuration and management:

- administrator login and metadata
- saved source connections
- inspecting schemas/tables
- creating, stopping, and deleting pipelines
- creating sinks and viewing health

**Data plane** means the actual movement of change events:

```text
PostgreSQL WAL -> Go replication connector -> Redis Stream -> delivery loop -> webhook receiver
```

The dashboard configures and observes the data plane; it should not be on the critical path for a source transaction.

## 11. SQLite, encryption, and password hashes

CDC Lite needs a small persistent store for its own metadata. It uses SQLite because this is one self-hosted installation with modest write concurrency. It stores:

- an administrator password **hash**, made with bcrypt (not the plaintext password)
- encrypted source connection strings
- encrypted webhook signing secrets
- pipelines, selected tables, sinks, and recent delivery attempts

Encryption uses AES-256-GCM with `APP_ENCRYPTION_KEY`. The key must remain stable across restarts; losing it means saved connection strings and secrets cannot be decrypted. SQLite data and the encryption key must be backed up together, but the key should be stored securely and separately from the database backup where possible.

## 12. Docker images and Docker Compose

A Docker **image** is a packaged executable environment. A **container** is a running image. Docker Compose starts multiple related containers from one YAML file.

For the customer package, Compose starts only:

- `cdc-lite-server`: Go server, embedded built dashboard, SQLite metadata, pipeline manager, and delivery loop.
- `redis`: the event buffer.

Customers bring their own PostgreSQL database. No local PostgreSQL container is part of this product.

## 13. Server-Sent Events (SSE)

SSE is a simple server-to-browser streaming HTTP response. The Live Events page opens an `EventSource` connection to `/api/events/stream`. The server reads newly appended Redis stream entries and sends them to the browser, plus heartbeat messages. SSE is one-way, which is enough for live dashboard updates.

## 14. Terms worth remembering

| Word | Short interview-ready definition |
| --- | --- |
| CDC | Observing committed database changes and emitting them as events. |
| WAL | PostgreSQL's durable ordered log of changes. |
| LSN | A position/bookmark in WAL. |
| Publication | PostgreSQL list of tables to expose through logical replication. |
| Slot | PostgreSQL's durable replication progress cursor. |
| `pgoutput` | PostgreSQL logical replication protocol used by the connector. |
| Redis Stream | Ordered append-only event buffer. |
| HMAC | Shared-secret message-integrity/authenticity check. |
| idempotency | Repeating an operation has the same final result; receivers should use event ID for this. |
| control plane | Configuration and lifecycle management. |
| data plane | The event-processing path. |
