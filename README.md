# backpost

**A reliable, Stripe/GitHub-style webhook delivery engine written in Go.**

backpost lets clients register webhook endpoints and push events into an API. Events are accepted fast and handed off to background workers that sign payloads (HMAC-SHA256), deliver them with at-least-once guarantees, retry failing endpoints with exponential backoff and jitter, and move exhausted deliveries to a replayable dead-letter queue.

> 🚧 **Status:** early development. See [`DESIGN.md`](DESIGN.md) for the full design and roadmap.

## Planned features

- REST API for tenants, endpoints and event ingestion (with idempotency keys)
- Postgres-backed queue: workers claim deliveries with `SELECT … FOR UPDATE SKIP LOCKED` and leases
- HMAC-SHA256 payload signing with timestamped headers
- Exponential backoff + jitter retries, dead-letter queue with replay
- Graceful shutdown and crash recovery (leases expire, another worker picks up)
- Chaos tests (`kill -9` workers mid-delivery) and k6 load benchmarks
- Stretch: Redis token-bucket rate limiting, circuit breakers, Prometheus metrics

## Architecture (planned)

```
client ──POST /v1/events──▶ API (Go) ──▶ Postgres ◀── worker pool (goroutines)
                                                          │
                                                 signed POST ▼
                                                   receiver endpoint
```

Ingestion and delivery are decoupled: the API only writes rows, workers do all outbound HTTP.

## Roadmap

- [ ] **M1** — API + Postgres schema + single worker + attempt logging
- [ ] **M2** — Worker pool, SKIP LOCKED leases, HMAC signing, backoff, DLQ + replay, integration tests
- [ ] **M3** — Mock receiver failure modes, chaos tests, k6 benchmarks
- [ ] **M4** — (stretch) Redis rate limiter, circuit breaker, metrics
- [ ] **M5** — (stretch) Deploy

## Tech stack

Go · PostgreSQL · Docker Compose · k6

## License

[MIT](LICENSE)
