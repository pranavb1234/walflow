# 02 — Control plane: dashboard, APIs, and metadata

## Prerequisites

Read [Foundations](00-foundations.md) and [Project startup](01-project-overview-and-startup.md). You should understand HTTP requests, SQLite, encryption at rest, and the difference between control plane and data plane.

## 1. What the control plane is responsible for

The control plane lets a local administrator configure and observe CDC Lite. It does **not** carry a source row change in real time. Its responsibilities are:

- save and test PostgreSQL connection settings
- safely browse source database structure and sample rows
- create/start/stop/delete pipeline configuration
- create/enable/disable/test webhook sinks
- show event, delivery, and health information

The browser talks only to the Go server's `/api/...` routes. It never receives a stored database password or webhook secret.

## 2. Browser-to-server flow

The customer console is a Next.js App Router application under `web/`. It is statically built and embedded in the Go binary. Components use browser `fetch()` calls against same-origin relative paths such as `/api/databases`; no public API base URL must be configured in the packaged setup.

```mermaid
sequenceDiagram
  participant U as Administrator browser
  participant W as Next.js static UI
  participant S as Go HTTP server
  participant M as SQLite metadata
  participant P as Customer PostgreSQL
  U->>W: Open /databases
  W->>S: GET /api/databases
  S->>M: List safe database metadata
  M-->>S: display names/statuses only
  S-->>W: JSON
  U->>W: Test connection
  W->>S: POST /api/databases/test
  S->>P: timeout-bound SQL + replication prerequisite checks
  S-->>W: safe success/actionable error
```

## 3. Metadata model

SQLite stores the product's configuration. It does not store customer source rows or WAL.

```mermaid
erDiagram
  administrators ||--o{ source_connections : "manages locally"
  source_connections ||--o{ pipelines : backs
  pipelines ||--o{ pipeline_tables : selects
  pipelines ||--o{ sinks : feeds
  sinks ||--o{ delivery_attempts : records
```

| Table | What it holds | Sensitive fields |
| --- | --- | --- |
| `administrators` | Local admin identity and bcrypt password hash. | Hash is not reversible; plaintext password is never stored. |
| `source_connections` | Display name plus encrypted PostgreSQL URL and safe metadata. | Connection URL encrypted with AES-256-GCM. |
| `pipelines` | Name, source connection, deterministic slot/publication names, status, safe last error. | No source password duplicated here. |
| `pipeline_tables` | Selected schema/table rows. | Not secret. |
| `sinks` | Pipeline association, type, URL, encrypted HMAC secret, enabled state. | Secret encrypted; never returned after create. |
| `delivery_attempts` | Recent event ID, time, result, HTTP status, safe error summary. | Payload and secrets are not retained here. |

The migration file is versioned under `worker/internal/metadata/migrations/`. `Store.Migrate()` records applied migrations so startup is repeatable. SQLite runs with foreign keys, WAL journal mode, busy timeout, and one open connection; that is appropriate for a low-write single-server installation.

## 4. Encryption and password treatment

`worker/internal/metadata/crypto.go` uses AES-256-GCM:

1. The server validates `APP_ENCRYPTION_KEY` as a base64-encoded 32-byte key.
2. When saving a connection or sink secret, it creates a random nonce and encrypts the plaintext.
3. The ciphertext is stored in SQLite with a small version prefix.
4. The value is decrypted only in memory when the server must connect or sign a request.

AES-GCM provides confidentiality and tamper detection. The deployment consequence matters: losing or changing the encryption key makes existing encrypted values unreadable. A backup plan must preserve both the SQLite volume and access to the same key.

Administrator passwords use bcrypt hashing instead. Hashing is deliberately one-way because the app only needs to verify a password, not recover it.

## 5. Database connection workflow

### UI pieces

`web/components/databases.tsx` renders the saved databases list, add form, test action, rename, and delete controls.

### API flow

```text
POST /api/databases/test
  -> decode databaseInput
  -> testPostgres(connection string)
       -> pgx.ParseConfig
       -> require TLS for remote target
       -> pgx.ConnectConfig with context timeout
       -> Ping
       -> SHOW wal_level
       -> query current role replication privilege
  -> return only safe result/error

POST /api/databases
  -> same validation as needed
  -> Store.CreateSourceConnection
  -> encrypt connection string
  -> insert source_connections row
```

Ordinary SQL connectivity is tested separately from logical replication compatibility. A database can accept `SELECT 1` but still fail CDC because `wal_level` is not logical, the role lacks replication privileges, the provider has not enabled logical replication, or the supplied endpoint is a pooled endpoint unsuitable for replication.

Connection failures are redacted before they become UI/API errors or stored status. The implementation does not log the raw URL.

## 6. Safe browsing workflow

When an administrator opens a saved database, `web/components/database-browser.tsx` calls routes such as:

- `GET /api/databases/{id}/schemas`
- `GET /api/databases/{id}/schemas/{schema}/tables`
- `GET /api/databases/{id}/schemas/{schema}/tables/{table}`
- `GET /api/databases/{id}/schemas/{schema}/tables/{table}/preview`

The server's `readOnlyDatabase` helper decrypts the saved URL in memory, opens a short-lived connection with a strict context timeout, begins a read-only transaction, runs a fixed query, then closes it.

Important safety choices:

- The browser never submits arbitrary SQL.
- Schema/table names are treated as identifiers and safely quoted with `pgx.Identifier`, not concatenated as raw SQL.
- System schemas are excluded by default.
- Preview results have a small fixed row limit (25), not an unbounded table scan.
- The UI reports primary-key and replica-identity details, but browsing does not modify source schema/data.

## 7. Pipeline configuration workflow

The pipeline creation dialog chooses existing eligible tables. The control-plane sequence is:

```text
Browser: Create pipeline
  -> POST /api/pipelines with name, connection ID, selected tables
  -> createPipeline()
       -> validatePipelineTables(): source still has each requested table
       -> pipelineNames(): deterministic slot/publication names within PostgreSQL limits
       -> Store.CreatePipeline(): persist pipeline + pipeline_tables as stopped
       -> launchPipeline(): start actual data-plane job
```

Persisting configuration before running the job is important. Runtime goroutines are ephemeral; a restart must not erase the definition of what the user configured.

`pipelineManager` holds only runtime cancellation functions in memory. It is not a source of truth. The SQLite `pipelines` row is the source of truth for configuration/status.

### Status behavior

| Status | Meaning |
| --- | --- |
| `stopped` | Saved but no connector goroutine currently runs. |
| `running` | A connector goroutine was launched in this process. |
| `failed` | A start/run error occurred; `last_error` contains a safe summary. |

The first release allows **one running pipeline per installation**. This avoids pretending to have robust multi-job scheduling, resource isolation, and distributed leadership. More pipelines can be saved, but only one is launched at once.

### Stop/delete semantics

- **Stop** cancels the in-memory job and records `stopped`. It is idempotent: stopping an already stopped job should still leave it stopped.
- **Delete** requires the pipeline to be stopped first. Then it carefully tries to clean up only its known publication and slot before deleting metadata. This guard avoids dropping a replication resource that an active job might still use.

## 8. Sink configuration workflow

`web/components/sinks.tsx` creates and displays Webhook sinks. The initial sink type is only `webhook`, but the data model has a type field so other types could be added later without redesigning every table.

```text
POST /api/sinks
  -> createSink()
       -> verify pipeline exists
       -> validateWebhookURL()
       -> generate 32 random secret bytes if user did not provide one
       -> Store.CreateWebhookSink()
            -> encrypt secret
            -> insert sink associated with exactly one pipeline
       -> return safe sink DTO (never the saved secret)
```

The sink cannot receive unrelated pipeline events because delivery later queries enabled sinks by the event's `pipeline_id`.

## 9. Overview, Live Events, and health

| Page | Main component | Data source | Meaning |
| --- | --- | --- | --- |
| Overview | `web/components/overview.tsx` | `GET /api/overview`, polling | Basic counts and latest delivery state. |
| Live Events | `web/components/event-list.tsx` | `GET /api/events` + SSE | Recent Redis events plus new stream entries without reload. |
| Databases | `databases.tsx` and `database-browser.tsx` | Database control-plane APIs | Saved connections and safe inspection. |
| Pipelines | Browser/pipeline controls | Pipeline APIs + SQLite status | Starts/stops capture configurations. |
| Sinks | `sinks.tsx` | Sink/delivery APIs | Configuration and evidence-based health. |

Health is based on stored delivery attempts, not on “the sink was saved successfully.” The states are:

- **Unknown:** no attempt exists yet.
- **Healthy:** latest observed attempt succeeded.
- **Degraded:** a recent attempt failed but failures are not consistently terminal.
- **Failing:** recent outcomes consistently fail (for example, three failed attempts).
- **Paused:** sink is disabled.

Delivery history is bounded (recent history per sink is retained) so a small SQLite file cannot grow forever. This is a useful trade-off for a demo; a production system would ship metrics/logs to durable observability storage.

## 10. How to explain control plane in an interview

> “The control plane is a same-origin Go API behind the dashboard. SQLite is the persistent configuration source of truth: connections, pipeline table selections, sinks, and bounded delivery history. Secrets are AES-GCM encrypted at rest, passwords are bcrypt hashes, and database inspection is read-only with fixed queries and timeouts. Starting a pipeline writes configuration first, then creates the runtime job; the runtime manager itself is intentionally not durable.”

## 11. Check-yourself questions

1. Why is testing a normal PostgreSQL query not enough to approve a CDC source?
2. Why encrypt a connection URL if the Docker host can access the SQLite volume?
3. Why is runtime job state not enough to represent a pipeline?
4. Why should sink health come from delivery evidence rather than configuration success?

Answers: (1) CDC also needs logical WAL and replication permission/provider support. (2) It reduces exposure if the database file/backups are read and prevents plaintext secrets at rest; key management still matters. (3) Goroutines disappear on restart while user configuration must survive. (4) A valid URL can still be down, reject requests, or be unreachable.
