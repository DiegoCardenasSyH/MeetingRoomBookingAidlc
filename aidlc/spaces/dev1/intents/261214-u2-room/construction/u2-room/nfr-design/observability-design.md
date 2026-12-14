# Observability Design — u2-room (RoomUnit)

> **Unit**: u2-room (RoomUnit, `service`) — Room catalog management
> **Consumes**: `nfr-requirements/observability-requirements.md` (NFR-OBS-1–9, SLI/SLO), `nfr-requirements/tech-stack-decisions.md` (D-1), `functional-design/functional-spec.md` (WF2.1–WF2.6), `nfr-design-questions.md` (Q3)
> **Stance**: room endpoints ride the monolith's shared telemetry. The unit's own additions are a route label on the shared metrics middleware and one named domain-conflict counter.

---

## Metrics collection mechanism (per Q3 answer A)

- **Shared request-metrics middleware**: the monolith's existing per-request metrics middleware is extended with a **room-endpoint route label**. Each room route (`GET /rooms`, `GET /rooms/{roomId}`, `POST /rooms`, `PUT /rooms/{roomId}`, `DELETE /rooms/{roomId}`) is registered so the middleware tags request rate and latency histogram (NFR-OBS-1) and HTTP status-class counters (NFR-OBS-2, NFR-OBS-4) with the room route. The collection mechanism is whatever the shared middleware already uses — no second instrumentation pipeline is introduced.
- **Deactivation-conflict counter (NFR-OBS-3)**: a named counter incremented in the room handlers, not the middleware, because the two conflict kinds are handler decisions: 409 responses from `DELETE /rooms/{roomId}` (BR2.4 blocking bookings) and name-collision 409s (BR2.3). Distinct from client-misuse 4xx noise; informational, not alerting.

## Structured logging (NFR-OBS-5, NFR-OBS-6)

- Every room-endpoint request is logged by the shared structured logging with `room_id` where the request names one (path or body), plus method, path, status, duration, and authenticated user id. No field masking is needed (room data is non-personal, Q5).
- **Boundary errors are logged, never swallowed** (NFR-OBS-6): token validation failure, database errors on room or bookings-table reads, and a failed BR2.4 precondition read each log with enough context to diagnose (error kind, room id, correlation context from the shared logger). This backs the reliability rule that empty ≠ error (NFR3.3.2) and the fail-closed deactivation gate (NFR3.5.1).

## Tracing (NFR-OBS-7)

- **No distributed tracing for u2-room in v1**: the system is a single monolith and room reads do not cross a process boundary. Trace spans on `getBookings` (Option C) remain available later if u4-booking integration needs them; not required now.

## Alerting (NFR-OBS-8)

Thresholds sit below any SLO breach with time to remediate (Operation guardrail). At pilot scale:

| Alert | Condition | Window |
|-------|-----------|--------|
| Room 5xx rate | sustained > 1% of room-endpoint requests | 5 minutes |
| Room latency | room-endpoint p95 breaches NFR1.4 budgets (100ms reads / 200ms writes) | 10 minutes |

The deactivation-conflict counter (NFR-OBS-3) is informational, not alerting. These alerts are runtime guards and remain in force regardless of the manual verification stance for the latency budgets themselves.

## Dashboards (NFR-OBS-9)

Room endpoints appear on the shared monolith dashboard: per-endpoint request rate, latency histogram, 5xx rate, 4xx breakdown by status code, and the deactivation-conflict counter. No dedicated u2-room dashboard in v1.

## SLI/SLO

- **SLI (latency)**: fraction of room-endpoint requests under the NFR1.4 budget.
- **SLI (availability)**: `successful_requests / total_requests` per room endpoint (2xx/4xx vs 5xx).
- **SLO**: pilot scale is verified per ASM5 (manual testing), so no formal SLO percentage is committed for v1. The SLIs above are recorded now so a production SLO can be set from measured data later; when one is set, the Operation guardrail's quantified windows (specific percentage over a rolling window) apply, and the alert thresholds above sit below it.
