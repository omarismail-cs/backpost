# backpost — Design

> **backpost**: a reliable, Stripe/GitHub-style webhook delivery engine written in Go.

## 1. What it is

A backend service that lets clients (tenants) register webhook endpoint URLs and push events into an API. The API accepts events fast and hands delivery off to background workers. The workers:

- sign each payload (HMAC-SHA256),
- deliver it with **at-least-once** guarantees,
- retry failed or slow endpoints with exponential backoff + jitter,
- move events that exhaust their retries to a **dead-letter queue (DLQ)**, with replay.

In one sentence: *"Stripe-style webhooks: accept events fast, deliver them reliably, never lose one."*

## 2. Scope

### v1 — core (do this first)
- REST API: tenants, endpoints, event ingestion
- Postgres as the queue and the source of truth
- Concurrent worker pool claiming deliveries with `SELECT … FOR UPDATE SKIP LOCKED` + leases
- HMAC-SHA256 signing
- Retries with exponential backoff + jitter
- DLQ + replay endpoint
- Idempotency keys on ingestion
- Graceful shutdown (SIGTERM drains in-flight work)
- Mock receiver with configurable failure modes
- Integration tests, chaos test, k6 load test
- Docker Compose for local runs

### Stretch (after v1)
- Per-tenant token-bucket rate limiting in Redis (Lua script)
- Per-endpoint circuit breaker (closed → open → half-open)
- Prometheus metrics + Grafana dashboard
- gRPC ingestion API
- Cloud deploy (AWS or Fly.io) for a live demo link

### Non-goals
- No UI/dashboard beyond metrics
- No auth beyond simple per-tenant API keys
- No Kafka/RabbitMQ; Postgres is the queue on purpose
- No "distributed at scale" claims

## 3. Architecture

```
  client ──POST /events──▶  API server (Go)
                              │  validate, idempotency check,
                              │  insert event + one delivery row per endpoint
                              ▼
                         Postgres  ◀──── claim (SKIP LOCKED + lease) ────┐
                              ▲                                         │
                              │ record attempt / update state      Worker pool
                              └─────────────────────────────────── (goroutines,
                                                                    N instances)
                                                                        │
                                                       signed POST ─────▼
                                                                 Receiver endpoint
                                                                 (mock in tests)
```

- **Ingestion and delivery are decoupled.** The API never calls receivers; it only writes rows. Ingestion latency stays flat no matter how slow receivers are.
- **Workers are stateless.** Any number of worker processes can run; Postgres coordinates them.

## 4. Data model (draft)

| Table | Purpose | Key columns |
|---|---|---|
| `tenants` | API clients | `id`, `name`, `api_key_hash`, `created_at` |
| `endpoints` | Registered webhook URLs | `id`, `tenant_id`, `url`, `secret`, `event_types[]`, `active` |
| `events` | Accepted events | `id`, `tenant_id`, `type`, `payload jsonb`, `idempotency_key` (unique per tenant), `created_at` |
| `deliveries` | One per (event, endpoint) | `id`, `event_id`, `endpoint_id`, `status`, `attempt_count`, `next_attempt_at`, `lease_owner`, `lease_expires_at`, `last_error` |
| `delivery_attempts` | Audit log of every try | `id`, `delivery_id`, `attempt_no`, `status_code`, `latency_ms`, `error`, `created_at` |

Index to think about: `deliveries (status, next_attempt_at)`, which the claim query depends on.

### Delivery state machine

```
pending ──claim──▶ in_flight ──2xx──▶ succeeded
   ▲                  │
   │                  ├─ fail & attempts left ──▶ pending (next_attempt_at = now + backoff)
   │                  │
   │                  └─ fail & attempts exhausted ──▶ dead (DLQ)
   │
   └── lease expired (worker died) ── reclaimed by another worker
dead ──replay──▶ pending
```

## 5. API (draft)

| Method | Path | Purpose |
|---|---|---|
| POST | `/v1/endpoints` | Register an endpoint (returns signing secret) |
| GET | `/v1/endpoints` | List endpoints |
| PATCH | `/v1/endpoints/{id}` | Update / disable |
| POST | `/v1/events` | Ingest an event (`Idempotency-Key` header) → `202 Accepted` |
| GET | `/v1/events/{id}` | Event + per-endpoint delivery status |
| GET | `/v1/deliveries/{id}/attempts` | Attempt history |
| GET | `/v1/dlq` | List dead deliveries |
| POST | `/v1/dlq/{id}/replay` | Re-queue a dead delivery |
| GET | `/healthz`, `/metrics` | Health + Prometheus (stretch) |

Auth: `Authorization: Bearer <tenant API key>`.

## 6. Delivery semantics

- **At-least-once, not exactly-once.** A worker can deliver successfully and then crash before marking it `succeeded`; the lease expires and it gets re-delivered. Receivers dedupe using the event ID header.
- **Claiming work:** `SELECT … WHERE status='pending' AND next_attempt_at <= now() ORDER BY next_attempt_at LIMIT n FOR UPDATE SKIP LOCKED`, then set `in_flight` + `lease_owner` + `lease_expires_at`.
- **Leases:** a crashed worker's deliveries become claimable again after `lease_expires_at`. Stale workers must not overwrite newer state (check `lease_owner` on update, a simple fencing check).
- **Signing:** headers `Webhook-Id`, `Webhook-Timestamp`, `Webhook-Signature: v1=<hex(HMAC_SHA256(secret, id.timestamp.body))>`. The timestamp lets receivers reject replays.
- **Backoff:** `delay = min(cap, base * 2^attempt)` with full jitter. Example: base 1s, cap 1h, max ~10 attempts, then DLQ.
- **What counts as failure:** non-2xx, timeout (e.g. 5–10s), connection errors. Decide whether 4xx should retry (probably not for most 4xx; yes for 429).
- **Idempotent ingestion:** same `(tenant, Idempotency-Key)` returns the original event instead of creating a duplicate.
- **Graceful shutdown:** on SIGTERM, stop claiming, finish in-flight HTTP calls (with a deadline), release or let leases expire.

## 7. Tech stack

- **Go** with `net/http` + chi (keep it boring, no big framework)
- **pgx** for Postgres; plain SQL migrations (e.g. goose or golang-migrate)
- **Docker Compose**: api, worker(s), postgres, mock-receiver (+ redis/prometheus for stretch)
- **k6** for load tests; a Go or shell harness for chaos tests
- **Go testing** + testcontainers (or the Compose DB) for integration tests

## 8. Milestones

| # | Milestone | Done when |
|---|---|---|
| M1 | API + Postgres schema + single worker delivering + attempt logging | An event posted via the API reaches the mock receiver and the attempt is recorded. |
| M2 | Worker pool + SKIP LOCKED/leases + HMAC + backoff + DLQ + replay + integration tests | Multiple workers, no double-claims, failed deliveries retry then land in the DLQ, replay works. |
| M3 | Proof: mock receiver failure modes, `kill -9` chaos test, k6 benchmarks | Headline numbers measured and written in the README. |
| M4 | (Stretch) Redis rate limiter + circuit breaker + metrics | Limits enforced per tenant; dead endpoints trip the breaker. |
| M5 | (Stretch) Deploy | Live demo link. |


## 9. How we prove it works

- **Mock receiver** with configurable failure rate: random 500s, 3s+ timeouts, connection drops, slow responses.
- **Chaos test:** run N workers, `kill -9` workers at random mid-delivery, verify **zero lost events** and measure recovery time (≈ lease timeout).
- **Duplicates:** count duplicate deliveries under chaos (should be small and explainable, never zero-claimed-twice in normal operation).
- **Load:** k6 against `/v1/events` with ingestion p50/p99 latency and sustained events/s; separately measure delivery throughput.
- **Before/after experiments** worth running and writing down: no SKIP LOCKED vs SKIP LOCKED (watch double-claims), no index vs index on `(status, next_attempt_at)` (watch latency).

### Headline numbers to collect
- Ingestion p99 latency at X req/s
- Delivery throughput (deliveries/s) with K workers
- Lost events across N forced worker crashes (target: 0)
- Recovery time after a crash
- Behaviour at a 30% receiver failure rate

All published numbers will include the machine and setup used to measure them.

## 10. Open decisions

- [ ] Retry policy for 4xx (retry 429/408 only?)
- [ ] Max attempts and backoff cap
- [ ] One binary with `api`/`worker` subcommands vs two binaries
- [ ] Whether stretch goals (Redis limiter, circuit breaker) make v1.1 or are skipped
