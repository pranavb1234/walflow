# 07 — Interview answers and design discussion

## Prerequisites

Read chapters 00–06 first. This chapter is a rehearsal aid, not a substitute for understanding the implementation. Answer in your own words and be honest about the first-release scope.

## 1. Thirty-second introduction

> “CDC Lite is a self-hosted PostgreSQL change-data-capture project. A user saves a PostgreSQL connection, selects tables, and starts a pipeline from a Next.js dashboard. A Go connector uses PostgreSQL logical replication with `pgoutput`, buffers row changes until transaction commit, publishes committed JSON events into Redis Streams, and only then acknowledges the PostgreSQL LSN. A delivery loop signs and sends those events to pipeline-specific webhooks, while the dashboard shows live events and evidence-based sink health. The design is intentionally at-least-once, so receivers deduplicate stable LSN-based event IDs.”

## 2. Two-minute architecture explanation

> “I split the design into a control plane and a data plane. The control plane is the dashboard and Go API. It stores encrypted source URLs and webhook secrets, bcrypt password hashes, pipeline selections, and bounded delivery history in SQLite. It lets an admin test replication prerequisites, browse tables safely, create a pipeline, and configure a webhook sink.
>
> The data plane starts when a pipeline runs. The Go replication package uses pgx and pglogrepl to connect to a direct PostgreSQL endpoint, validate logical replication, create or reuse a publication and slot, and parse `pgoutput`. It caches relation metadata, decodes supported types, and holds every row change in a transaction buffer. Commit assigns IDs like `commitLSN:sequence`. The connector writes to `cdc:events` in Redis before sending a standby-status acknowledgement to PostgreSQL. That ordering means a crash can create duplicates, but it avoids acknowledging data that was never buffered.
>
> Another server loop reads Redis through a consumer group. It filters enabled sinks by pipeline ID, validates the destination against SSRF, signs `timestamp.rawBody` with HMAC-SHA256, records the attempt, and only XACKs a stream message after every relevant sink gets a 2xx. Compose packages the Go server plus Redis, with SQLite and Redis volumes. It is a focused single-installation design with one active pipeline, sequential delivery, and no advanced retry scheduler.”

## 3. Five-minute walkthrough structure

Use this order if asked to present the project:

1. **Problem:** services need reliable reactions to committed database changes without putting webhook code in every write path.
2. **Source:** PostgreSQL logical replication is a better fit than polling because it follows WAL commit order and observes inserts/updates/deletes.
3. **Control plane:** an admin saves a source, inspects tables, creates a pipeline, and creates a sink. Configuration persists in encrypted SQLite metadata.
4. **Capture:** publication filters tables; slot stores progress; `pgoutput` sends Begin/Relation/row/Commit messages.
5. **Correctness invariant:** do not emit uncommitted data; write Redis before acknowledging source LSN.
6. **Delivery:** Redis consumer group posts signed webhooks and leaves failures pending.
7. **Observability:** SSE shows events; delivery attempts power health.
8. **Security:** TLS/direct endpoints, encrypted at-rest credentials, password hashes, redaction, HMAC, and SSRF defenses.
9. **Limits/next steps:** at-least-once, single active pipeline, sequential delivery, simple retry; describe how you would scale.

## 4. Likely technical questions with strong answers

### Why CDC instead of polling?

Polling repeatedly queries tables and needs timestamps/IDs/watermarks. It can miss changes, makes deletes difficult, increases database load, and does not naturally preserve transaction boundaries. Logical replication reads committed changes from PostgreSQL's WAL stream. CDC Lite does not silently fallback to polling because that would alter correctness semantics.

### Why buffer until Commit?

Rows inside a transaction are not final. A later rollback means those changes never happened from the application perspective. Buffering preserves the source transaction boundary and only emits committed business events.

### What is an LSN and why do you acknowledge it?

An LSN is a position in the PostgreSQL WAL. A replication slot tracks confirmed consumer progress. Acknowledging a commit LSN tells PostgreSQL the connector has safely handled WAL up to that point, allowing retention to progress. CDC Lite delays that acknowledgement until Redis accepts the events.

### Why have both a publication and a slot?

A publication defines which tables are emitted. A slot defines progress and causes PostgreSQL to retain needed WAL. One is a filter; the other is a durable cursor.

### What happens if Redis is down?

Publishing fails, so the connector does not acknowledge the corresponding PostgreSQL LSN. It reports the failure and PostgreSQL can resend from the slot after recovery. This favors duplicates/retry over an acknowledged loss.

### Does the system guarantee exactly once?

No. It is explicitly at least once. A crash after Redis `XADD` but before PostgreSQL acknowledgement can duplicate an event. Likewise, a receiver might process a webhook before an acknowledgement is lost. Stable IDs let consumers deduplicate. Exactly-once across database, Redis, and HTTP would need coordinated transactional/idempotency infrastructure beyond project scope.

### Why Redis Streams instead of a normal Redis list/pub-sub?

Streams are durable append-only records with IDs, consumer groups, pending entries, and acknowledgements. Redis Pub/Sub would drop messages for disconnected consumers. Lists lack the same consumer group/pending semantics.

### Why SQLite for product metadata?

This is one self-hosted installation with low metadata write concurrency. SQLite keeps deployment to two services, persists configuration in a mounted volume, and fits relational foreign-keyed data well. It would need reconsideration for many server replicas or high concurrent metadata writes.

### How do you protect database credentials?

They are encrypted in SQLite with AES-256-GCM under a stable `APP_ENCRYPTION_KEY`, decrypted only in memory when needed, omitted from APIs/logs, and not baked into images. Admin passwords are bcrypt hashes, not encrypted plaintext.

### How do you protect a webhook secret?

It is encrypted at rest, returned only at creation if the user needs to copy a generated one, never displayed again, and used in memory to calculate HMAC-SHA256 over timestamp plus raw body.

### How did you address SSRF?

The server accepts only HTTP(S), rejects URL userinfo, DNS-resolves the host and blocks loopback/private/link-local/metadata-like destinations, checks again in a custom dialer to reduce DNS rebinding risk, disables redirects, and uses a timeout. Network egress controls would still complement this in a production environment.

### How do you avoid SQL injection when browsing tables?

The browser never sends arbitrary SQL. The server uses fixed query patterns and `pgx.Identifier` quoting for selected schema/table identifiers, plus read-only transactions, timeouts, and bounded preview rows.

### Why separate control and data planes?

Configuration/admin requests have different lifecycle, authorization, and latency needs from an always-running event path. The dashboard can restart or be idle without changing source transaction correctness. It also makes it easier to identify reliability boundaries.

### How do you show real-time events in the UI?

The Go server reads new Redis stream entries and returns them as Server-Sent Events. The browser's `EventSource` adds them to the Live Events list. SSE is simpler than WebSockets because only the server needs to push updates.

### What if there is no primary key/replica identity?

The UI identifies that limitation. PostgreSQL may provide insufficient old row data for complete updates/deletes. The sample uses `REPLICA IDENTITY FULL` for rich before images. CDC Lite does not silently alter customer schema; the admin must make an intentional source-side decision.

### What if a replication slot is abandoned?

PostgreSQL may retain WAL for it, potentially consuming storage. The project has clear lifecycle cleanup on stopped/deleted known pipelines but does not yet implement mature slot monitoring or automatic abandoned-slot cleanup. That is an important operational limitation.

## 5. Questions about scaling to millions of users

Do not say the current design already handles millions. Explain a migration path.

| Current limit | Why it exists | Scaled direction |
| --- | --- | --- |
| One active pipeline/server | No durable scheduler, resource quotas, or ownership/leadership. | Store assignments in a durable DB; use a worker pool and lease/fencing mechanism. |
| SQLite metadata | One installation/one server. | Managed PostgreSQL for control-plane metadata, migrations, HA. |
| One Redis stream | Small demo topology. | Partition by tenant/source/pipeline; use durable broker/sharding strategy. |
| Sequential delivery | Simple ordering and implementation. | Controlled per-sink concurrency with ordering/idempotency rules and rate limits. |
| Simple pending retries | No delay schedule/DLQ. | Exponential backoff, bounded attempts, DLQ, replay UI, alerts. |
| Single server binary | Simplified customer package. | Separate API/control-plane, capture workers, delivery workers, and frontend edge deployment. |

An interview-quality answer:

> “I would scale the control plane and data plane separately. Control-plane metadata would move from SQLite to a highly available relational store. Pipelines would be scheduled onto stateless worker instances with a lease/fencing mechanism so only one worker owns a replication slot at a time. I would partition event streams by pipeline/tenant and scale delivery independently, adding backoff, dead-letter queues, metrics, rate limits, and a durable idempotency strategy. The key is not merely adding replicas: replication slots and ordered delivery make ownership and partitioning correctness problems.”

## 6. What you would improve next

Pick one or two depending on the interviewer:

1. **Durable retry/DLQ:** delayed exponential retries, max attempts, replay tooling, and alerts.
2. **Pipeline scheduler:** safely run multiple pipelines with explicit bounded resources and slot ownership.
3. **Initial snapshot:** capture existing table state before streaming new changes, with clear consistency semantics.
4. **Schema evolution:** track relation/schema changes and communicate versioned event contracts.
5. **Observability:** metrics for replication lag, Redis backlog, delivery latency/failures, WAL retained by slots.
6. **Receiver idempotency SDK/example:** make event-ID dedupe easier for users.

## 7. Things not to claim

- Do not call it a complete production CDC platform.
- Do not claim exactly-once delivery.
- Do not say it supports all PostgreSQL types, providers, or schema changes.
- Do not say webhook retries are production-grade.
- Do not say there are unlimited simultaneous pipelines.
- Do not say it runs customer PostgreSQL in Docker; customers bring their own database.
- Do not say encrypted-at-rest secrets eliminate all risk; the encryption key and host security still matter.

## 8. Questions you can ask the interviewer

These show good system design instincts:

- “How do you currently decide whether consumers need at-least-once or exactly-once semantics?”
- “How do you monitor replication lag and unconsumed WAL in your systems?”
- “Where would you draw the boundary between a control plane and an event-processing data plane?”
- “What is your approach to idempotent webhook or queue consumers?”

## 9. Final rehearsal checklist

- [ ] Explain one `UPDATE` from Commit through receiver without notes.
- [ ] Define publication, slot, LSN, and `pgoutput` correctly.
- [ ] State the Redis-before-LSN-ack invariant.
- [ ] Explain why duplicate delivery is acceptable and how to handle it.
- [ ] Explain the difference between event stream ID and stable CDC event ID.
- [ ] Explain HMAC verification and SSRF protections.
- [ ] State one active pipeline/sequential delivery as current explicit limits.
- [ ] Give one realistic scaling direction without claiming it already exists.
