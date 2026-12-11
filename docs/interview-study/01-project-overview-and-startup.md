# 01 — Project overview and startup

## Prerequisites

Read [Foundations and vocabulary](00-foundations.md). You should understand the words CDC, Redis Stream, Docker Compose, SQLite, publication, and replication slot.

## 1. What exists in this repository

CDC Lite evolved from a local Neon demonstration into a small self-hosted product prototype. The repository therefore contains both the current integrated server and some useful legacy developer commands.

| Area | Main location | Role |
| --- | --- | --- |
| Integrated server | `worker/cmd/server/main.go` | Current customer-facing runtime: API, embedded frontend, pipeline manager, CDC jobs, delivery loop. |
| CDC protocol implementation | `worker/internal/replication/` | Connects to PostgreSQL logical replication and decodes `pgoutput`. |
| Redis client/publisher | `worker/internal/redis/` | Publishes decoded committed events into `cdc:events`. |
| Metadata persistence | `worker/internal/metadata/` | SQLite migrations, encryption, administrator credentials, pipelines, sinks, delivery history. |
| Customer web console | `web/` | Next.js/TypeScript dashboard built as static files and embedded into the Go server image. |
| Public docs/landing site | `website/` | Separate Fumadocs site. It is not part of the customer runtime. |
| Sample source schema | `sample/source-init.sql` | `users`/`orders` setup script to run in a real PostgreSQL database. |
| Sample receiver | `sample/receiver/` | Small Go webhook endpoint that verifies HMAC signatures. |
| Customer Compose package | `release/docker-compose/` | Files a customer downloads to run the published image plus Redis. |

## 2. Runtime architecture at a glance

```mermaid
flowchart LR
  Browser[Browser] -->|HTTP + SSE :3000| Server[cdc-lite-server]
  Server -->|SQLite metadata| Volume[(Mounted /data volume)]
  Server -->|XADD / XREADGROUP| Redis[(Redis: cdc:events)]
  Server -->|logical replication pgoutput| PG[(Customer PostgreSQL)]
  Server -->|signed HTTP POST| Sink[Customer webhook]
```

There is one main process in the `cdc-lite-server` container. It owns the HTTP API, starts up to one pipeline job, reads Redis for delivery, and serves the static web console. That choice minimizes services for a student project, but it also establishes a scaling limit explained later.

## 3. What happens when Docker Compose starts

The relevant customer Compose file is `release/docker-compose/docker-compose.yml`.

1. Docker starts the `redis` service. Redis persists its data in the named `cdc-lite-redis-data` volume.
2. Docker starts `cdc-lite-server` from the configurable `CDC_LITE_IMAGE` image reference.
3. Compose supplies `REDIS_URL=redis://redis:6379`, not `localhost`, because containers communicate by Compose service name.
4. Compose mounts the named `cdc-lite-data` volume at `/data` in the server container.
5. The server reads `/data/cdc-lite.db` as its SQLite metadata file.
6. Docker health checks call the server health endpoint and Redis health command.
7. The browser reaches the server through the configurable host port, default `http://localhost:3000`.

Redis is not published to the host by default. This reduces accidental exposure and is enough because the server is the only component that needs it.

## 4. Server startup: actual Go call sequence

The entry point is `worker/cmd/server/main.go`. The conceptual call chain is:

```text
main()
  ├─ if `-admin-password` requested: runAdminPasswordCommand()
  └─ run()
       ├─ logging.New()
       ├─ signal.NotifyContext(SIGINT, SIGTERM)
       ├─ metadata.Open(METADATA_DB_PATH, APP_ENCRYPTION_KEY)
       ├─ store.Migrate()
       ├─ store.MarkInterruptedPipelinesStopped()
       ├─ bootstrapAdmin()
       ├─ redis.ParseURL(REDIS_URL) and Ping()
       ├─ new pipelineManager
       ├─ go application.deliveryLoop(context)
       ├─ configure HTTP routes + embedded frontend handler
       └─ HTTP server ListenAndServe(PORT)
```

### Why each step exists

| Step | Reason |
| --- | --- |
| Structured logger | Produces searchable timestamped JSON-style logs without printing secrets. |
| Signal context | Lets the process cancel background work during Docker stop/SIGTERM. |
| Metadata open/migrate | Makes schemas exist before API requests use them. |
| Interrupted pipelines stopped | A goroutine does not survive a process restart. A stored `running` state would be misleading, so it is changed to `stopped`. |
| Admin bootstrap | Initializes the first local administrator from configured bootstrap behavior. |
| Redis ping | Fails early with an actionable startup error instead of discovering it later during a capture. |
| Delivery goroutine | Starts the Redis-to-webhook data-plane consumer. |
| HTTP server | Exposes the control plane and static web console. |

## 5. Environment variables

The packaged server uses runtime configuration, not credentials baked into the image.

| Variable | Purpose | Important rule |
| --- | --- | --- |
| `PORT` | HTTP listen port. | Defaults to `3000`. |
| `REDIS_URL` | Redis address. | In Compose it must use `redis`, not host `localhost`. |
| `METADATA_DB_PATH` | SQLite database location. | Should point to `/data/cdc-lite.db` on a mounted volume. |
| `APP_ENCRYPTION_KEY` | Base64 32-byte encryption key. | Keep stable and secret; changing it breaks decryption of existing saved secrets. |
| Bootstrap admin variables | First administrator initialization. | Do not use a universal default password. |
| `CDC_LITE_IMAGE` | Compose image reference. | Customer package does not invent a registry/image name; release publisher sets it. |
| `CDC_LITE_PORT` | Host port mapped to `3000`. | Defaults to `3000`. |

Older development commands use `SOURCE_DB_URL`, `WEBHOOK_URL`, and `WEBHOOK_SECRET`. They belong to the original fixed single-source demo, whereas the integrated customer server saves per-connection/per-sink settings in SQLite.

## 6. Why a multi-stage Dockerfile is used

The root `Dockerfile` has three logical parts:

1. **Web build stage:** a Node Alpine image installs web dependencies and produces a static Next.js export. API routes are removed for the packaged build because Go serves the actual API.
2. **Server build stage:** a Go Alpine image downloads Go modules, copies the static export to `cmd/server/web`, and builds one stripped `cdc-lite-server` binary.
3. **Runtime stage:** a small Alpine image contains the binary only, creates a non-root `cdc` user, owns `/data`, and runs the server.

The final image excludes Node, the Go compiler, source tree, and development tooling. This reduces size and attack surface. It does not magically make the app production-grade; it is simply clean packaging.

## 7. Graceful shutdown

When Docker sends `SIGTERM` (for example, `docker compose down`):

1. `signal.NotifyContext` cancels the root context.
2. The HTTP server receives a bounded graceful shutdown request.
3. The delivery loop and pipeline replication loops observe context cancellation and return.
4. Connections are closed by deferred cleanup.

What graceful shutdown does **not** guarantee: a webhook request or a Redis message at the exact instant of process termination might be retried later. That is normal for an at-least-once system and is why stable event IDs exist.

## 8. The two startup paths you might mention

### Customer/self-hosted path

```powershell
cd release/docker-compose
Copy-Item .env.example .env
# Edit .env with image reference, encryption key, and bootstrap administrator settings.
docker compose up -d
```

This runs the integrated server and Redis. It is the correct story for the customer-facing architecture.

### Developer path for the original demo

```powershell
docker compose up -d redis
Set-Location worker
go run ./cmd/connector
go run ./cmd/delivery
```

This uses global environment variables and separate Go processes. It is useful for understanding the initial project, but the self-hosted server is the evolved architecture.

## 9. What to say in an interview

> “I packaged the runtime as one Go server plus Redis. The Go server owns configuration APIs, SQLite metadata, one bounded CDC job, webhook delivery, and serves the exported Next.js console. Compose persists SQLite and Redis in named volumes. On startup it migrates metadata, verifies Redis, restores safe pipeline state, launches HTTP, and installs SIGTERM-aware cancellation.”

## 10. Check-yourself questions

1. Why does the server use `redis://redis:6379` inside Compose instead of `localhost`?
2. What data survives a container restart, and where?
3. Why can a pipeline not safely remain marked `running` after a process crash?
4. Why is the frontend built before the Go binary rather than running a Node server in production?

Answers: (1) `localhost` means the current container; Compose service DNS is `redis`. (2) SQLite in `cdc-lite-data` and Redis stream data in `cdc-lite-redis-data`. (3) Its goroutine was lost and the actual capture connection is gone. (4) The app only needs static UI files; one Go server is a smaller runtime.
