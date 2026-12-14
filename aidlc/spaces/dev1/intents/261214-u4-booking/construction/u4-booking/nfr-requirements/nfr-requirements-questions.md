# NFR Requirements Questions — u4-booking (BookingUnit)

> **Unit**: u4-booking (U4 BookingUnit, `service`)
> **Mode**: I'll edit the file
> **Depth**: Standard · **Test strategy**: Minimal

## What your documents already answer

Settled by the approved upstream artifacts; no need to re-answer:

- **Performance (NFR1)** — availability query p95 < 200ms for 100 rooms (NFR1.1); booking creation p95 < 500ms including overlap check (NFR1.2); 50 concurrent users without errors (NFR1.3). Pilot is ~5–10 rooms, so the room-count target has headroom.
- **Security (NFR2)** — all endpoints authenticated (NFR2.1); owner/admin authorization (NFR2.2); rate limiting 10 req/min/user on booking endpoints, enforced at the gateway, config stored here (NFR2.3); audit on all booking actions (NFR2.4); no stack traces to clients (NFR2.5); parameterized queries/ORM only (NFR2.6); security headers at middleware/proxy (NFR2.7).
- **Reliability (NFR3)** — zero data loss on restart via DB persistence (NFR3.1); overlap prevention enforced at the storage layer by the exclusion constraint (NFR3.2); audit written in the same transaction as the booking — failure rolls both back (Contract 4, BR4.1).
- **Data retention (NFR4)** — booking history retained indefinitely (NFR4.1); idempotency keys likewise permanent (Q7 of functional design).
- **Contract timeouts** — AuthUnit calls: 5s timeout, no retries (Contract 1); SchedulingKernel is pure/in-process (Contract 3).

## Questions

### Q1: Availability target for the pilot

The requirements set no uptime/SLO target. What should u4-booking's staging availability commitment be?

- A. Best-effort — no formal SLO for the workshop pilot; measure uptime but don't commit.
- B. 99% availability over a 30-day rolling window (about 7 hours downtime budget/month) — modest, honest for a pilot.
- C. 99.9% over a 30-day rolling window (about 43 minutes/month) — needs health checks and restart automation.

[Answer]: A. Best-effort — no formal SLO for the workshop pilot; measure uptime but don't commit.

### Q2: Observability baseline for this unit

Nothing upstream specifies metrics or logging for u4-booking. What is the minimum observability the unit must ship?

- A. Structured logs on every booking create/cancel/failure (with booking ID, user, room), a `/health` endpoint, and counters for bookings created/cancelled and failed requests.
- B. A only, plus latency histograms for the availability and create-booking endpoints (p95 visible in dashboards).
- C. Logs only — no metrics or health endpoint for the workshop.

[Answer]: A. Structured logs on every booking create/cancel/failure (with booking ID, user, room), a `/health` endpoint, and counters for bookings created/cancelled and failed requests.

### Q3: Alerting thresholds

If alerting is in scope for staging, what thresholds on this unit's error rate and latency?

- A. No alerting for the pilot — dashboards suffice.
- B. Alert when booking-endpoint 5xx rate exceeds 5% over 5 minutes, or create-booking p95 exceeds 1s over 5 minutes (2× the NFR1.2 budget).
- C. Stricter: 5xx > 1% over 5 minutes, create-booking p95 > 750ms over 5 minutes.

[Answer]: A. No alerting for the pilot — dashboards suffice.

### Q4: Upper bound on list pagination

`pageSize` defaults to 20 but has no maximum. A client could request 1,000,000 rows. What cap applies?

- A. Hard cap of 100 per page; larger values are clamped to 100 with the response reporting the effective size.
- B. Hard cap of 100; larger values are rejected with HTTP 400.
- C. No cap for the pilot (trusted internal clients).

[Answer]: A. Hard cap of 100 per page; larger values are clamped to 100 with the response reporting the effective size.

### Q5: Timeout budget for RoomUnit calls inside the booking transaction

The contract fixes a 5s timeout on AuthUnit calls but says nothing about the RoomServiceV1 calls (`getRooms`, `getBookings`) that the availability and booking flows depend on — and the booking transaction also holds the audit write. What budget applies?

- A. 2s timeout on each RoomServiceV1 call, no retries inside the transaction; a timeout fails the booking with a 503-class error and rolls back cleanly.
- B. 5s timeout matching the auth contract, no retries, same failure behaviour.
- C. 1s timeout plus one retry before failing (retry is safe: read-only calls).

[Answer]: A. 2s timeout on each RoomServiceV1 call, no retries inside the transaction; a timeout fails the booking with a 503-class error and rolls back cleanly.

## Consolidated Summary Confirmation

- Availability (Q1): best-effort for the pilot — no formal SLO; uptime measured, not committed.
- Observability baseline (Q2): structured logs on every booking create/cancel/failure (booking ID, user, room), a `/health` endpoint, and counters for bookings created/cancelled and failed requests.
- Alerting (Q3): none for the pilot — dashboards suffice.
- Pagination cap (Q4): hard cap of 100 per page; larger `pageSize` clamped, effective size reported.
- RoomUnit budget (Q5): 2s timeout per `RoomServiceV1` call, no retries inside the booking transaction; timeout fails the booking with a 503-class error and rolls back cleanly.

Does this all look correct?

[Answer]: Looks correct
