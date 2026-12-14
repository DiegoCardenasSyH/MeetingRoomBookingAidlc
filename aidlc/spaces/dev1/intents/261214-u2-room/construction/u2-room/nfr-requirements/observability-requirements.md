# Observability Requirements — u2-room (RoomUnit)

> **Unit**: u2-room (RoomUnit, `service`) — Room catalog management
> **Sources**: `functional-spec.md` (WF2.1–WF2.6), `rules.md` (BR2.4), Operation phase guardrails (health + error-rate metric per new component), `nfr-requirements-questions.md` (Q3)

---

## Metrics (Q3: standard set, unit-scoped)

- **NFR-OBS-1 (health)**: Request rate and latency histogram per room endpoint (`GET /rooms`, `GET /rooms/{roomId}`, `POST /rooms`, `PUT /rooms/{roomId}`, `DELETE /rooms/{roomId}`) — at least one health metric per the Operation guardrail.
- **NFR-OBS-2 (error rate)**: HTTP 5xx rate per room endpoint — at least one error rate metric per the Operation guardrail.
- **NFR-OBS-3**: A deactivation-conflict counter: 409 responses from `DELETE /rooms/{roomId}` (BR2.4 blocking bookings) and from name-collision 409s (BR2.3) — the unit's domain-conflict signal, distinct from client misuse 4xx noise.
- **NFR-OBS-4**: Client-error (4xx) counts per room endpoint by status code, so 401/403/409/400 spikes are distinguishable from server faults.

## Logging

- **NFR-OBS-5**: Structured request logs for every room endpoint request include `room_id` where the request names one (path or body), plus method, path, status, duration, and authenticated user id. No room field values need masking (Q5: non-personal data).
- **NFR-OBS-6**: Errors at the integration boundaries (token validation failure, database errors on room or bookings-table reads, failed BR2.4 precondition read) are logged with enough context to diagnose — never silently swallowed (Construction guardrail, NFR3.3.1/NFR3.5.1).

## Tracing

- **NFR-OBS-7** (Q3): No distributed tracing for u2-room: the system is a single monolith and room reads do not cross a process boundary. (Option C's later trace spans on `getBookings` remain available if u4-booking integration later needs them; not required in v1.)

## Alerting

- **NFR-OBS-8**: Alert thresholds sit below any SLO breach with time to remediate (Operation guardrail). At pilot scale: alert on sustained room-endpoint 5xx rate above 1% over 5 minutes, and on room-endpoint p95 latency breaching NFR1.4 budgets (100ms reads / 200ms writes) over 10 minutes. The deactivation-conflict counter (NFR-OBS-3) is informational, not alerting.

## Dashboards

- **NFR-OBS-9**: The room endpoints appear on the shared monolith dashboard (per-endpoint request rate, latency histogram, 5xx rate, 4xx breakdown, deactivation-conflict counter). No dedicated u2-room dashboard in v1.

## SLI/SLO

- **SLI (latency)**: fraction of room-endpoint requests under the NFR1.4 budget.
- **SLI (availability)**: `successful_requests / total_requests` per room endpoint (2xx/4xx vs 5xx).
- **SLO**: pilot scale is verified per ASM5 (manual testing), so no formal SLO percentage is committed for v1; the SLIs above are recorded now so a production SLO can be set from measured data later (Operation guardrail: quantified windows apply when an SLO is set).
