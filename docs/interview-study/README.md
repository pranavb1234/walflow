# CDC Lite interview study guide

This folder is a learn-from-zero explanation of the actual CDC Lite repository. Read it in order. It is intentionally more explanatory than the normal project documentation: the goal is to help you explain the project honestly in an interview, including what it does **not** solve.

## Prerequisites covered in this guide

You do not need prior experience with Go, PostgreSQL replication, Redis, Docker, or Next.js. The first chapter defines the terms used later. A little programming familiarity helps, but every important project-specific idea is explained where it is used.

## What you should be able to explain after reading

- Why CDC Lite exists: it turns committed PostgreSQL row changes into signed webhook requests.
- The difference between the **control plane** (the dashboard/configuration APIs) and the **data plane** (the path carrying row changes).
- Why PostgreSQL logical replication uses a publication, slot, LSN, and the `pgoutput` protocol.
- Why the connector buffers changes until Commit and publishes to Redis before acknowledging PostgreSQL.
- Why the design provides at-least-once delivery, and how event IDs let receivers deduplicate.
- How Redis Streams, SQLite metadata, encrypted secrets, HMAC signing, SSE, and Docker Compose fit together.
- The current first-release limits: one running pipeline per installation, one Redis stream, sequential delivery, Webhook sinks only, and simple retries.

## Reading order

1. [00 — Foundations and vocabulary](00-foundations.md)
2. [01 — Project overview and startup](01-project-overview-and-startup.md)
3. [02 — Control plane: dashboard, APIs, and metadata](02-control-plane.md)
4. [03 — CDC data plane: PostgreSQL to Redis](03-cdc-data-plane.md)
5. [04 — Delivery, webhooks, and reliability](04-delivery-reliability.md)
6. [05 — UI, packaging, and repository map](05-ui-packaging-repository.md)
7. [06 — Demo, debugging, and operations](06-demo-debugging-operations.md)
8. [07 — Interview answers and design discussion](07-interview-answers.md)

## How to use the guide before the interview

Read chapters 00–04 once slowly. Then run the demo in chapter 06 and narrate each step aloud. Finally, practice the short answers in chapter 07. Do not memorize every function name; understand the invariants and be able to trace one database `UPDATE` from PostgreSQL to the receiver.

## The one-sentence project description

> CDC Lite is a self-hosted PostgreSQL change-data-capture demo: users configure a source database and selected tables in a web console; a Go connector reads committed logical-replication changes, buffers and writes them to Redis Streams, then sends signed webhook events and shows delivery health in the dashboard.

## Important honesty statement

This is a strong student/resume project, not a production SaaS platform. It intentionally does not implement multi-tenant accounts, horizontal worker coordination, a durable retry scheduler or DLQ, initial snapshots, schema evolution, arbitrary database vendors, or exactly-once delivery. Calling out these limits shows sound engineering judgment.
