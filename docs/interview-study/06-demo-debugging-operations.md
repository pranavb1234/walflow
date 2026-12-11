# 06 — Demo, debugging, and operations

## Prerequisites

Read [Startup](01-project-overview-and-startup.md), [CDC data plane](03-cdc-data-plane.md), and [Delivery](04-delivery-reliability.md). You should understand the expected path from PostgreSQL commit to Redis to webhook.

## 1. Best interview demo sequence

Use a database where logical replication has already been enabled and where you have the right permissions. Do not paste credentials into slides, terminal recordings, commits, or public chat.

### Step A — Start the server package

From the customer package directory:

```powershell
Copy-Item .env.example .env
# Edit .env: use a real published image reference, a securely generated APP_ENCRYPTION_KEY,
# and the chosen bootstrap administrator settings.
docker compose up -d
docker compose ps
```

Open `http://localhost:3000`.

Expected result: both Redis and CDC Lite report healthy/running. If using a locally built image during development, build it first from repository root:

```powershell
docker build -t cdc-lite-server:local .
```

Then set the Compose image variable to `cdc-lite-server:local` in the release package `.env` before starting.

### Step B — Add and test source database

In the console:

1. Open **Databases**.
2. Enter a display name and direct PostgreSQL connection string.
3. Click **Test Connection**.
4. Confirm both ordinary SQL and logical-replication compatibility succeed.
5. Save the database.

Use a direct, non-pooled endpoint. With Neon, this means the direct endpoint rather than a hostname containing `-pooler`. Remote PostgreSQL should use TLS (`sslmode=require` or provider equivalent).

### Step C — Browse tables and verify eligibility

1. Open the saved database.
2. Choose a user schema such as `public`.
3. Inspect `users` and `orders` columns, primary-key information, and preview rows.
4. Note any warning about missing primary key or replica identity.

The sample source SQL creates both tables and sets `REPLICA IDENTITY FULL`, which makes before-image demonstrations clearer.

### Step D — Create/start a pipeline

1. Select one or more tables.
2. Give the pipeline a meaningful name.
3. Review selected tables.
4. Create/start it.

Expected server behavior: validate tables, create/reuse publication and replication slot, open replication connection, then set status to `running`. Only one active pipeline is supported in this release.

### Step E — Start a local signed receiver

The included receiver is useful because it verifies the actual signature.

```powershell
Set-Location sample\receiver
$env:WEBHOOK_SECRET = "use-the-same-secret-configured-for-the-sink"
go run .
```

Expected output:

```text
Sample receiver listening on http://localhost:8080/webhook
```

If you use Webhook.site instead, it is good for visually confirming requests but it does not demonstrate local HMAC verification the same way the sample receiver does.

### Step F — Create a sink

1. Open **Sinks**.
2. Select **Webhook**.
3. Associate it with the running pipeline.
4. Enter `http://localhost:8080/webhook` only in a local development arrangement where the server process can reach the receiver. Note: inside a Docker server container, `localhost` means the container itself; you may need a reachable host/container address for Docker Desktop.
5. Provide/copy the secret once, or let the app generate one.
6. Review and create it.
7. Optionally use **Send Test Event** first.

The saved secret is intentionally never displayed again. Store it securely before closing the creation step.

### Step G — Change the source row

Run a source SQL statement directly against the configured source database:

```sql
UPDATE users
SET name = 'Ada Interview Demo'
WHERE id = 1;
```

Or insert an order:

```sql
INSERT INTO orders (user_id, amount, status, created_at)
VALUES (1, 19.99, 'paid', now());
```

### Step H — Narrate observed result

1. PostgreSQL commits the transaction.
2. The connector logs/protocol loop sees `Begin`, relation/row changes, and `Commit`.
3. The committed event appears in Redis `cdc:events`.
4. Live Events receives it through SSE without refresh.
5. Delivery sends the signed HTTP request.
6. Receiver prints `event_id=... operation=update` or `insert`.
7. Sink page shows a successful attempt and Healthy state.

This is the cleanest end-to-end proof of the project.

## 2. Useful inspection commands

### Container and server logs

```powershell
Set-Location release\docker-compose
docker compose ps
docker compose logs -f cdc-lite-server
docker compose logs -f redis
```

Look for safe messages such as pipeline started, replication message types during development, `webhook delivered`, and safe error descriptions. Never expect passwords/connection URLs/secrets in logs.

### Inspect Redis events

For a developer Compose Redis container, identify its container name with `docker ps`, then:

```powershell
docker exec -it <redis-container-name> redis-cli XRANGE cdc:events - +
```

You should see fields like `event_id`, `table`, `operation`, `commit_lsn`, `pipeline_id`, and `payload`.

To see the newest record only:

```powershell
docker exec -it <redis-container-name> redis-cli XREVRANGE cdc:events + - COUNT 1
```

### Health endpoint

```powershell
Invoke-WebRequest http://localhost:3000/healthz
```

The endpoint confirms that the HTTP server is alive. It is not a proof that every remote source/sink is healthy; sink health comes from actual delivery attempts.

## 3. Debugging by locating the broken boundary

When events do not arrive, do not guess. Trace the data path in order:

```text
Source row committed?
  -> pipeline running and connected?
     -> event present in Redis?
        -> matching enabled sink exists?
           -> receiver reachable and returns 2xx?
              -> HMAC secret matches?
```

### Case 1: pipeline will not start

Likely causes:

- Source uses a pooled connection string instead of a direct endpoint.
- Provider has not enabled logical replication.
- `wal_level` is not logical or unavailable under provider policy.
- Database role lacks replication/publication privileges.
- Selected table no longer exists.

Actions: use the **Test Connection** feedback, check source provider settings and role, confirm direct TLS URL, and inspect pipeline's safe `last_error`.

### Case 2: pipeline says running, but no Live Event

Likely causes:

- Modified a table not included in publication selection.
- Transaction did not commit.
- Source change was made before slot/publication began monitoring (depending on slot start position).
- Connector lost network/permission access.

Actions: make a new committed update on a selected table, inspect server logs, then inspect `XRANGE cdc:events`.

### Case 3: Live Event appears but webhook does not

This proves PostgreSQL -> Redis works. Focus only on the delivery side:

- Check sink enabled state.
- Check it is associated with the same pipeline ID.
- Use Send Test Event.
- Read sink attempt error/HTTP status.
- Verify URL path (`/webhook`, not `/events` for included receiver).
- Confirm receiver networking; Docker container `localhost` is not host Windows.
- Confirm identical signing secret at sink creation and receiver environment.

### Case 4: receiver returns 401

HMAC validation failed. Typical causes are a mismatched secret, different timestamp/body input, or a receiver that parsed/re-serialized the JSON before verifying. The correct procedure is raw body read first, then HMAC over `timestamp + "." + raw bytes`.

### Case 5: webhook delivery repeats

This may be correct. If server cannot prove the prior delivery succeeded, it does not acknowledge Redis. Deduplicate on `X-CDC-Event-Id` in the receiver. That is at-least-once semantics, not a bug by itself.

## 4. Operations and backup

### Stop without deleting data

```powershell
Set-Location release\docker-compose
docker compose down
```

Named volumes remain.

### Back up named volumes

The important content is SQLite metadata in `cdc-lite-data`; Redis persistence is useful for buffered events. Back up before upgrades. Exact volume names can include a Compose project prefix, so list them first:

```powershell
docker volume ls
```

Use a temporary container to archive a specific resolved volume to a local backup directory, following the release README for the installed project name. Preserve access to the stable encryption key as part of the backup plan.

### Update application image without deleting data

1. Back up persistent volumes.
2. Update `CDC_LITE_IMAGE` in `.env` to a published newer tag.
3. Run `docker compose pull`.
4. Run `docker compose up -d`.

Do **not** run `docker compose down -v` during a normal update. `-v` removes the very volumes containing configuration/history.

## 5. Good demo narration

> “I will modify an `orders` row. PostgreSQL emits row protocol messages but the connector keeps them in memory until Commit, so uncommitted work is never sent. Commit creates a stable LSN-based event ID. It writes the JSON to Redis before acknowledging source progress. The dashboard receives the Redis entry through SSE, while a separate delivery loop signs the exact body and POSTs it. A 2xx causes Redis acknowledgement; otherwise the receiver can see a duplicate on retry and deduplicates by ID.”

## 6. Check-yourself questions

1. If the event is visible in Live Events, which part of the pipeline is already proven?
2. If the webhook has a 404, should PostgreSQL capture stop permanently?
3. Why is `localhost:8080` often wrong from inside a Docker container?
4. Which command risks deleting saved configuration?

Answers: (1) PostgreSQL decoding and Redis publishing. (2) No; Redis isolates capture, and delivery remains pending/retryable. (3) It refers to the container itself, not the host process. (4) `docker compose down -v`.
