# Observability Requirements — u4-booking (BookingUnit)

> **Unit**: u4-booking (U4 BookingUnit, `service`)
> **Upstream**: functional-spec.md, requirements.md, contract-summary.md
> **Answers**: nfr-requirements-questions.md (Q2 observability baseline, Q3 alerting)

## Baseline (what this unit ships — Q2 option A)

| ID | Requirement | Detail |
|----|-------------|--------|
| OBS-u4.1 | **Structured logs on every booking create and cancel** — success and failure — carrying at minimum: booking ID, user ID, room ID, action (`BookingCreated` / `BookingCancelled`), outcome, and for failures the error class (401/403/400/409/503). One log line per request outcome; no PII beyond the IDs the domain already uses. | Q2 |
| OBS-u4.2 | **A `/health` endpoint** reporting process liveness (and DB connectivity as the one deep check). | Q2, REL-u4.2 |
| OBS-u4.3 | **Counters** for: bookings created, bookings cancelled, and failed requests (per error class). | Q2 |

## Explicitly Not In Scope for the Pilot

- **No alerting** (Q3): dashboards suffice; thresholds would be defined only if/when an SLO is adopted (Q1 chose best-effort). The metrics below are still emitted so alerting can be added later without code changes.
- **No latency histograms** (Q2 option B was not selected): p95 targets (NFR1.1/NFR1.2) remain design targets verified functionally, not dashboard-visible in the pilot.
- No distributed tracing in v1 — all collaborators are in-process (Contracts 1–4), so there is no cross-service trace to follow; request-ID correlation in logs is sufficient.

## Logging Standards

- Structured (JSON) log lines, one per request, at the boundary: method, path, status, userId, role, duration.
- Domain events (create/cancel) log with the fields in OBS-u4.1, correlated to the audit event already written in the same transaction (BR4.1) — the audit trail is the durable record; these logs are the operational view of it.
- No secrets, tokens, or full request bodies in logs; the optional cancellation reason is logged only as present/absent (it is user content).

## Metrics

| Metric | Type | Labels |
|--------|------|--------|
| `bookings_created_total` | counter | outcome (`success`, `conflict`, `rejected`, `error`) |
| `bookings_cancelled_total` | counter | outcome, canceller role (`owner`, `admin`) |
| `booking_requests_failed_total` | counter | error class (`unauthorized`, `forbidden`, `invalid`, `conflict`, `not_found`, `upstream_timeout`, `server_error`) |
| `process_uptime_seconds` / health probe status | gauge | — |

Dashboard requirement: a staging dashboard shows bookings created/cancelled over time, failure counts by class, and health status (Q2: "dashboards suffice").

## SLI/SLO Definitions

- **SLI (shipped)**: request success rate per endpoint (non-5xx / total), and uptime as seen by the `/health` probe — measured and charted (Q1: measured, not committed).
- **SLO**: none for the pilot (Q1, best-effort). If one is adopted later, the org operation guardrails apply: a specific percentage over a stated window, with alert thresholds set below the SLO breach point.

## Correlation

- Each request logs a request/correlation ID; the booking ID ties create/cancel log lines to the corresponding audit event (AuditLog carries the idempotency key for creates, per Contract 4), so an incident on one booking can be traced across log and audit views.
