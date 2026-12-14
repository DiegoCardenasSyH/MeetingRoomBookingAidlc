# NFR Design Questions — u4-booking (BookingUnit)

> **Unit**: u4-booking (U4 BookingUnit, `service`)
> **Mode**: I'll edit the file
> **Depth**: Standard · **Test strategy**: Minimal

## What your documents already answer

Settled by the approved NFR requirements and contracts; no need to re-answer:

- Performance budgets: availability p95 < 200 ms (100 rooms), booking create p95 < 500 ms, 50 concurrent users (NFR1.1–1.3); pageSize clamped at 100.
- Resilience: 2 s timeout on RoomServiceV1 calls, no retries inside the booking transaction, fail-closed write path, exclusion constraint as the concurrency backstop.
- Security: JWT on every endpoint via AuthServiceV1, owner/admin authorization, rate-limit config served here / enforced at the gateway, same-transaction audit, parameterized SQL, RFC 7807 errors, secrets from environment.
- Observability: structured logs on create/cancel/failure, `/health`, counters for created/cancelled/failed; no alerting, no histograms, no tracing for the pilot.

## Questions

### Q1: Token-validation mechanism (review finding R-01)

NFR-requirements D3 was ambiguous: does this unit verify the JWT itself, or delegate to `AuthServiceV1.validateToken` (Contract 1, in-process)? One mechanism must win.

- A. Delegate entirely: this unit calls `AuthServiceV1.validateToken` on every request and never parses or verifies tokens itself; no JWT library appears in this unit's dependencies. (Recommended — single validation semantics, matches Contract 1.)
- B. Verify locally with `jsonwebtoken` and use AuthServiceV1 only for revocation checks — two mechanisms, divergent semantics risk.
- C. Verify locally with `jsonwebtoken` only; AuthServiceV1 is not called at runtime.

[Answer]: A. Delegate entirely: this unit calls `AuthServiceV1.validateToken` on every request and never parses or verifies tokens itself; no JWT library appears in this unit's dependencies. (Recommended — single validation semantics, matches Contract 1.)

### Q2: Who emits the rate-limit headers (review finding R-02)

Contract 7 mandates `X-RateLimit-Limit/Remaining/Reset` headers and 429 responses on every booking endpoint, but enforcement was placed at the gateway (BR4.4). Someone must emit the headers.

- A. The gateway/auth middleware emits headers and 429s; this unit emits none — its endpoints assume the gateway already ran. (Recommended — matches BR4.4; this unit only serves the config.)
- B. This unit emits the headers and 429s itself, reading the config it serves, and the gateway does not.
- C. Both layers emit; the gateway's values win when present.

[Answer]: A. The gateway/auth middleware emits headers and 429s; this unit emits none — its endpoints assume the gateway already ran. (Recommended — matches BR4.4; this unit only serves the config.)

### Q3: Availability query fan-out (review finding R-03)

`getBookings(roomId, …)` is per-room (Contract 2). At the 100-room certification point, how does the availability query stay under 200 ms p95?

- A. Issue the per-room calls in parallel (bounded concurrency, e.g. 10 at a time) with an aggregate budget: the whole fan-out must complete within the 2 s call timeout; expected per-call cost is milliseconds at pilot scale. (Recommended — simple, respects the contract shape.)
- B. Batch: ask RoomUnit for one query returning bookings for all rooms in the range — requires a Contract 2 change (out of this unit's ownership).
- C. Single SQL join in this unit directly over the bookings table, bypassing RoomServiceV1 — breaks the unit boundary (RoomUnit owns bookings data access).

[Answer]: A. Issue the per-room calls in parallel (bounded concurrency, e.g. 10 at a time) with an aggregate budget: the whole fan-out must complete within the 2 s call timeout; expected per-call cost is milliseconds at pilot scale. (Recommended — simple, respects the contract shape.)

### Q4: What gets cached, and at what TTL

The functional design already caches BusinessHoursConfig + holidays with a TTL. Confirm the caching scope for this unit.

- A. Config only: business hours, holidays, and rate-limit values in one TTL cache (60 s TTL, invalidated on admin write); room data always fetched fresh via RoomServiceV1. (Recommended — config changes are rare; room status changes matter for availability correctness.)
- B. Config + rooms list (60 s TTL) — faster availability path, but a deactivated room can appear bookable for up to a minute.
- C. No caching at all — every request reads config from the DB.

[Answer]: A. Config only: business hours, holidays, and rate-limit values in one TTL cache (60 s TTL, invalidated on admin write); room data always fetched fresh via RoomServiceV1. (Recommended — config changes are rare; room status changes matter for availability correctness.)

### Q5: Database connection pool sizing

Booking transactions hold the audit write, so pool exhaustion under the 50-user target is the risk to manage.

- A. Pool max 10, connection timeout 5 s; transactions are short (bounded by the 2 s downstream timeout), and the exclusion-constraint index keeps inserts cheap. (Recommended — 50 concurrent users rarely hold 50 simultaneous transactions; oversizing wastes DB connections shared with other units.)
- B. Pool max 25, connection timeout 2 s — more headroom, more DB memory.
- C. Pool max 50 (one per concurrent user) — no queuing, but heavy for a shared pilot DB.

[Answer]: A. Pool max 10, connection timeout 5 s; transactions are short (bounded by the 2 s downstream timeout), and the exclusion-constraint index keeps inserts cheap. (Recommended — 50 concurrent users rarely hold 50 simultaneous transactions; oversizing wastes DB connections shared with other units.)

### Q6: Metrics exposure mechanism

The observability baseline fixed WHAT to emit (counters, logs, /health) but not HOW they are exposed for the dashboard.

- A. In-process metrics registry exposed on `GET /metrics` in Prometheus text format; the dashboard scrapes it. (Recommended — standard, one small dependency, works with the staging dashboard.)
- B. Log-derived metrics only — the dashboard parses structured logs; no metrics endpoint.
- C. Defer exposure to infrastructure-design — the unit emits counters to stdout and the platform decides.

[Answer]: A. In-process metrics registry exposed on `GET /metrics` in Prometheus text format; the dashboard scrapes it. (Recommended — standard, one small dependency, works with the staging dashboard.)

## Consolidated Summary Confirmation

Answers carried in this file (all questions answered):

- **Token validation (Q1)**: A — delegate entirely to `AuthServiceV1.validateToken` on every request; this unit never parses or verifies tokens itself, and no JWT library appears in this unit's dependencies.
- **Rate-limit headers (Q2)**: A — the gateway/auth middleware emits the `X-RateLimit-*` headers and 429s; this unit emits none and only serves the rate-limit config.
- **Availability fan-out (Q3)**: A — per-room `getBookings` calls in parallel with bounded concurrency (10 at a time) and an aggregate budget inside the 2 s call timeout.
- **Caching scope (Q4)**: A — config only (business hours, holidays, rate-limit values) in one 60 s TTL cache, invalidated on admin write; room data always fetched fresh via `RoomServiceV1`.
- **DB connection pool (Q5)**: A — pool max 10, connection timeout 5 s; short transactions bounded by the 2 s downstream timeout.
- **Metrics exposure (Q6)**: A — in-process metrics registry exposed on `GET /metrics` in Prometheus text format; the staging dashboard scrapes it.

Please confirm:

- Looks correct
- Request changes

[Answer]: Looks correct

For any question, answer in your own words instead of a letter if none fits.
