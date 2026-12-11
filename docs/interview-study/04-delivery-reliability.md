# 04 — Delivery, webhooks, and reliability

## Prerequisites

Read [Foundations](00-foundations.md) and [CDC data plane](03-cdc-data-plane.md). You should know Redis Streams, consumer groups, at-least-once semantics, HTTP, and HMAC.

## 1. Why delivery is separate from capture

The connector's responsibility is to safely move committed changes from PostgreSQL into Redis. Webhook delivery is an external I/O concern: the destination might be slow, down, or return an error.

Putting webhook calls directly in the replication loop would couple PostgreSQL acknowledgement to endpoint latency and failure. Redis is therefore the boundary:

```text
PostgreSQL commit -> connector -> Redis Stream -> delivery loop -> external webhook
```

Once Redis contains the event, the connector can safely acknowledge PostgreSQL. The delivery loop can handle HTTP separately.

## 2. Delivery loop lifecycle

The integrated server starts `go application.deliveryLoop(ctx)` during startup. The important implementation steps in `worker/cmd/server/main.go` are:

```text
deliveryLoop(context)
  -> XGroupCreateMkStream("cdc:events", "server-delivery")
  -> repeatedly XREADGROUP with consumer group
  -> decode stream fields / payload
  -> read pipeline_id
  -> Store.ListEnabledSinksForPipeline(pipeline_id)
  -> deliverWebhook() for each enabled linked sink, sequentially
  -> Store.RecordDeliveryAttempt(...)
  -> XACK only if all relevant deliveries succeeded
```

The group is created idempotently. Redis returns a “group already exists” condition after first startup, which is expected.

The loop reads new entries with `>` and also considers its pending entries (`0`) when idle. This matters after an HTTP failure: a message left unacknowledged remains pending rather than disappearing.

## 3. Pipeline isolation

Every event published by a pipeline includes `pipeline_id` as a stream field. Every sink is associated with exactly one pipeline in SQLite. The delivery loop asks for enabled sinks matching the event's pipeline ID.

That gives a simple but important ownership rule:

```text
event pipeline A -> only enabled sinks for pipeline A
event pipeline B -> only enabled sinks for pipeline B
```

This prevents a webhook configured for one source from accidentally receiving changes from a different source within the same installation.

## 4. Exact webhook request format

For a successful delivery the worker sends:

```http
POST /webhook HTTP/1.1
Content-Type: application/json
X-CDC-Event-Id: 0/1C25AF0:1
X-CDC-Timestamp: 1794678276
X-CDC-Signature: v1=<hex HMAC-SHA256>

{...raw JSON event bytes...}
```

The signing operation is exact:

```text
signature input = timestamp + "." + raw request body
signature = HMAC-SHA256(webhook secret, signature input)
```

The raw bytes are signed before sending. The receiver must verify the exact raw body before parsing/reformatting JSON; re-serializing JSON could change whitespace or field ordering and therefore produce a different HMAC input.

`deliverWebhook()` accepts HTTP 2xx as success. Any transport error, redirect, or non-2xx status is recorded as failure.

## 5. Receiver verification

The included `sample/receiver/` is a small Go server listening on `POST /webhook`.

Its security flow is:

1. Read raw request bytes.
2. Read timestamp and signature headers.
3. Compute HMAC-SHA256 over `timestamp + "." + raw bytes` using `WEBHOOK_SECRET`.
4. Compare expected and supplied signatures securely.
5. Parse enough JSON to print event ID and operation.
6. Return `200` for valid requests and `401` for invalid signatures.

This proves the signature design end to end. A real receiver should additionally:

- reject timestamps outside a small allowed clock window
- persist and deduplicate `event.id`
- protect its own endpoint with normal TLS/network controls

## 6. Webhook SSRF protection

A user-provided webhook URL can be dangerous. Without safeguards, a server might be tricked into requesting `http://localhost`, private networks, or cloud metadata endpoints on its own network. That is Server-Side Request Forgery (SSRF).

CDC Lite's `validateWebhookURL()` and HTTP transport take layered precautions:

- Only `http` and `https` schemes are accepted.
- URL user information is rejected.
- The hostname is DNS-resolved and each resulting IP is inspected.
- Loopback, private, link-local, unspecified, multicast, and similar non-public addresses are rejected.
- The custom dialer repeats safe DNS resolution at connection time, reducing DNS-rebinding risk.
- Redirect following is disabled; a safe public URL cannot redirect the server to a private target.
- A request timeout prevents indefinitely hanging calls.

This is materially better than checking whether a URL merely starts with `https://`. It still cannot replace all network-level egress policies in a hardened production deployment, so be precise if asked.

## 7. Delivery attempts and health

For each attempted sink delivery, metadata records safe, bounded information:

- sink ID and event ID
- timestamp
- success/failure result
- HTTP status where available
- redacted error summary

It does not store the secret or a full sensitive payload in delivery history. After inserting an attempt, the store trims history beyond the bounded retention count (recent entries per sink).

Health interpretation is evidence-based:

| UI state | Meaning |
| --- | --- |
| Unknown | Sink exists but no delivery was attempted. |
| Healthy | Latest observed delivery succeeded. |
| Degraded | A recent failure occurred but not enough consistent failures to call it failing. |
| Failing | Recent delivery results are consistently failing. |
| Paused | The sink is disabled. |

This distinction is valuable: successful configuration only says the server accepted a URL; it does not prove the remote endpoint can receive events.

## 8. Retries: what exists and what does not

Current behavior is intentionally minimal:

- A failed event is not `XACK`ed.
- It remains pending in the Redis consumer group.
- The delivery loop can retry it when it checks pending work.
- Successful events are acknowledged.

Not implemented:

- exponential backoff or jitter
- max attempt count
- dead-letter queue
- scheduled retry timestamps
- multiple consumers with robust pending-message claiming
- rate limits or circuit breakers

Say this clearly in an interview. The project demonstrates correct acknowledgement boundaries, not an enterprise-grade delivery platform.

## 9. End-to-end reliability story

There are two independent at-least-once boundaries:

| Boundary | Acknowledgement | Duplicate scenario | Deduplication owner |
| --- | --- | --- | --- |
| PostgreSQL -> Redis | PostgreSQL LSN is acknowledged only after `XADD` succeeds. | Crash after Redis write before LSN acknowledgement. | Downstream event consumer / sink receiver using event ID. |
| Redis -> webhook | Redis entry is XACKed only after HTTP 2xx. | Receiver processed request but response was lost or server died before XACK. | Webhook receiver using event ID. |

The same event ID is the stable thread across the pipeline. A receiver should treat “same event ID again” as a no-op or safe update.

## 10. Common delivery failure examples

| Symptom | Likely cause | What to check |
| --- | --- | --- |
| HTTP 404 | URL path is wrong, for example `/events` when receiver exposes `/webhook`. | Configure exact endpoint path. |
| Connection refused | Receiver is not running or wrong host/port. | Start sample receiver, check `WEBHOOK_URL`. |
| HTTP 401 | Different webhook secret or altered body/signature. | Align secret; verify raw body HMAC input. |
| No sink delivery | Sink disabled, wrong pipeline association, or no enabled sinks. | Sink page enabled state and associated pipeline. |
| Delivery repeats | HTTP failed/response lost before `XACK`. | Expected at-least-once behavior; receiver deduplicates. |
| Sink “Unknown” | No event has tried to reach it. | Send test event or change captured row. |

## 11. What to say in an interview

> “I separated capture from delivery with Redis Streams. The delivery loop reads through a consumer group, filters sinks by pipeline ID, signs the exact JSON body with an HMAC, records a safe attempt, and only XACKs after a 2xx response. Failures stay pending, so delivery is at least once. The receiver must deduplicate by stable event ID. I also validate destinations with DNS/IP checks, block redirects, and use a checked dialer to reduce SSRF risk.”

## 12. Check-yourself questions

1. Why must an HMAC sign raw bytes rather than parsed JSON?
2. What happens when the receiver completes work but the sender never receives its `200` response?
3. Why block redirects after validating a webhook URL?
4. Why can Healthy not mean “sink saved successfully”?

Answers: (1) Serialization can alter bytes and invalidate a signature. (2) The event may retry; the receiver must deduplicate. (3) A public URL could redirect to an internal target. (4) Only a real successful HTTP response demonstrates delivery evidence.
