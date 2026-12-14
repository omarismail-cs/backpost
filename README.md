<p align="center">
  <img src="assets/logo.png" alt="backpost" width="320">
</p>

# backpost

backpost is a webhook delivery service written in Go. Clients register endpoint URLs and send events to its API. The API stores each event in Postgres and returns right away. Background workers then sign the payload with HMAC-SHA256 and deliver it, retrying failed endpoints with exponential backoff. Deliveries that run out of retries go to a dead-letter queue, where they can be replayed.

Status: early development. The full design is in [DESIGN.md](DESIGN.md).

## How it works

```
client -> POST /v1/events -> API -> Postgres <- workers -> signed POST -> receiver
```

- The API only writes rows. Workers make all outbound HTTP calls, so a slow receiver doesn't slow down ingestion.
- Workers claim deliveries with `SELECT ... FOR UPDATE SKIP LOCKED` and hold a lease while sending. If a worker crashes, its lease expires and another worker picks the delivery up.
- Delivery is at-least-once. Each request carries an event ID so receivers can drop duplicates.

## Roadmap

- [ ] M1: API, Postgres schema, single worker, attempt logging
- [ ] M2: worker pool with leases, HMAC signing, retries, dead-letter queue and replay, integration tests
- [ ] M3: mock receiver with injected failures, crash tests that kill workers mid-delivery, k6 load tests
- [ ] M4 (stretch): per-tenant rate limiting in Redis, circuit breaker, Prometheus metrics
- [ ] M5 (stretch): public deployment

## Stack

Go, PostgreSQL, Docker Compose, k6

## License

MIT
