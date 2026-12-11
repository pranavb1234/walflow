# 05 — UI, packaging, and repository map

## Prerequisites

Read [Project startup](01-project-overview-and-startup.md) and [Control plane](02-control-plane.md). You should understand static frontend files, HTTP APIs, Docker images, and Server-Sent Events.

## 1. There are two web applications — do not confuse them

| Application | Folder | Audience | Runtime relationship |
| --- | --- | --- | --- |
| Customer console | `web/` | An administrator operating CDC Lite. | Built statically and embedded in `cdc-lite-server`. |
| Landing page/docs | `website/` | A visitor learning about the project. | Separate Fumadocs project; not served by customer container. |

This separation is intentional. The operational console stays compact and same-origin with the Go API. Public documentation can evolve independently without adding Node.js to the customer runtime.

## 2. Customer console pages

The console uses Next.js App Router, TypeScript, Tailwind, and shadcn-style UI primitives. It is a local single-administrator interface, not a multi-tenant SaaS frontend.

| Experience | Main component(s) | Server communication | User purpose |
| --- | --- | --- | --- |
| Overview | `web/components/overview.tsx` | `/api/overview` polling | See counts and recent delivery state. |
| Live Events | `web/components/event-list.tsx` | `/api/events` plus `/api/events/stream` SSE | View/filter/expand live event JSON. |
| Databases | `web/components/databases.tsx` | Database CRUD/test routes | Save/test source DB connections. |
| Database Browser | `web/components/database-browser.tsx` | Schema/table/detail/preview routes | Inspect source schema safely and choose tables. |
| Pipeline controls | Browser components | Pipeline CRUD/start/stop routes | Configure capture lifecycle. |
| Sinks | `web/components/sinks.tsx` | Sink CRUD/toggle/test/history routes | Configure signed webhooks and inspect health. |

The UI only handles presentation and user input. Server-side Go code enforces the security-sensitive decisions: decrypting a URL, connecting to PostgreSQL, quoting identifiers, starting replication, signing webhooks, and applying SSRF checks.

## 3. Live Events and SSE in detail

The Live Events page follows this sequence:

1. It initially calls `GET /api/events` so a page load shows recent stream entries immediately.
2. It creates an `EventSource` connection to `/api/events/stream?after=<last stream ID>`.
3. The Go handler waits for new Redis stream records using stream reads.
4. When a record arrives, the handler emits an SSE message containing the Redis stream ID and CDC event payload.
5. The browser inserts it into its list without a full page refresh.
6. The UI can filter locally by table or operation and expand payload JSON.
7. The server sends heartbeats while idle; when the browser disconnects, request context cancellation ends reading.

SSE is a good fit here because the browser only needs server-to-client updates. WebSockets would be additional complexity without a two-way real-time need.

## 4. Why the frontend has no packaged Next.js API runtime

During Docker build, the web app is statically exported using `NEXT_STATIC_EXPORT=true`. The root Dockerfile removes `web/app/api` before building because those older Next.js API routes are not the packaged source of truth.

The Go server serves both:

- API paths (`/api/...`, `/healthz`)
- static frontend files from the Go embedded filesystem for other paths

Benefits:

- only one customer-facing port (`3000` by default)
- no separate Node.js runtime in the final image
- browser API requests use same-origin paths
- one process manages HTTP, jobs, delivery, and graceful termination

The older `web/app/api` routes remain relevant historical/development code, but do not describe the self-hosted production path. Mentioning this distinction shows you understand the transition rather than confusing duplicated route names.

## 5. Docker build anatomy

The root `Dockerfile` is multi-stage.

```text
node:alpine build stage
  -> npm ci in web/
  -> static Next.js export in web/out/

golang:alpine build stage
  -> go mod download in worker/
  -> copy worker source
  -> copy web/out into cmd/server/web
  -> go build cdc-lite-server

alpine runtime stage
  -> create non-root cdc user
  -> create /data owned by cdc
  -> copy only compiled server binary
  -> run cdc-lite-server
```

This separation means the final image does not contain the Node executable, Go compiler, source code, `node_modules`, or build caches. The static assets are compiled into the Go executable using `//go:embed all:web`.

## 6. Customer Docker Compose package

`release/docker-compose/` is intentionally a small distributable directory. It contains the Compose YAML, `.env.example`, README, and packaging helpers, not source code or local data.

Compose responsibilities:

- start Redis 7 with an internal named volume
- start a configurable published CDC Lite image
- mount a metadata volume at `/data`
- pass Redis internal service DNS URL to server
- publish only web console port `3000` by default
- keep Redis unexposed to the host
- configure restart policies/health checks

### Persistent data

| Named volume | Data | Why it matters |
| --- | --- | --- |
| `cdc-lite-data` | SQLite metadata database | Holds saved connections, pipelines, encrypted secrets, and history. |
| `cdc-lite-redis-data` | Redis stream persistence | Helps preserve buffered/pending events across Redis container restarts. |

Removing containers does not remove named volumes. `docker compose down -v` does remove them, so documentation warns users to back up data before that destructive command.

## 7. Release ZIP workflow

The release packaging target/script builds a ZIP from tracked `release/docker-compose` files, validates that required files are present, prints the output path, and calculates a checksum. The ZIP deliberately excludes source code, `.git`, Node modules, Go caches, local SQLite, Redis data, and credentials.

The package needs a published container image before a customer can run it. `CDC_LITE_IMAGE` is configurable rather than the documentation inventing a registry URL that does not exist.

## 8. Legacy commands and why they remain

`worker/cmd/connector` and `worker/cmd/delivery` are separate standalone commands from the original demo architecture:

- connector reads one global `SOURCE_DB_URL` and publishes to Redis
- delivery reads one global stream and posts to global `WEBHOOK_URL`

They are useful for local learning and debugging. The newer `cmd/server` folds those responsibilities into the customer-facing server, with saved connection/pipeline/sink metadata. Do not present both as running simultaneously in a normal packaged deployment.

## 9. High-level repository map

```text
cdc-lite/
├── worker/
│   ├── cmd/server/           integrated self-hosted runtime
│   ├── cmd/connector/        legacy standalone CDC command
│   ├── cmd/delivery/         legacy standalone delivery command
│   └── internal/
│       ├── replication/      pgoutput protocol, decode, transaction buffer
│       ├── redis/            Redis client/stream publisher
│       ├── metadata/         SQLite, migrations, crypto, stores
│       ├── postgres/         PostgreSQL connection helpers
│       ├── config/           environment configuration (legacy path)
│       └── logging/          structured logger helper
├── web/                      customer Next.js console
├── website/                  separate Fumadocs landing/docs site
├── sample/                   source SQL and HMAC receiver
├── release/docker-compose/   customer package inputs
├── docs/                     architecture, flows, and this study guide
├── Dockerfile                multi-stage server image
└── docker-compose.yml        developer Redis-focused compose configuration
```

## 10. What to say in an interview

> “The console and the public documentation site are deliberately separate. The console is statically built and embedded in the Go server, so customers run one application port plus Redis. Live events use SSE because the browser only needs server-push from the Redis stream. The Docker image is multi-stage and non-root; Compose persists SQLite configuration and Redis stream data in volumes but does not run a source database.”

## 11. Check-yourself questions

1. Why use SSE instead of polling every second or adding WebSockets?
2. Why remove Next API routes from the static packaged build?
3. What should never go inside the downloadable ZIP?
4. What does `docker compose down -v` risk deleting?

Answers: (1) It gives lightweight one-way real-time updates without WebSocket infrastructure. (2) Go is the authoritative API/runtime, and static export needs no Next server. (3) Source, secrets, local databases, cache directories, and customer data. (4) Named persistent volumes, including metadata and Redis data.
