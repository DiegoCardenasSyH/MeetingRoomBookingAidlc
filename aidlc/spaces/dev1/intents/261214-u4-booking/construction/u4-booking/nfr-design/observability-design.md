# Observability Design — u4-booking (BookingUnit)

> **Unit**: u4-booking (U4 BookingUnit, `service`)
> **Upstream**: observability-requirements.md, reliability-requirements.md, performance-requirements.md, security-requirements.md, scalability-requirements.md, tech-stack-decisions.md, functional-spec.md, contract-summary.md
> **Answers**: nfr-design-questions.md (Q2 gateway rate-limit headers, Q4 config cache, Q6 `/metrics`)

## Metrics Collection Architecture (Q6)

- **In-process metrics registry** exposed on **`GET /metrics` in Prometheus text format**; the staging dashboard scrapes it. One small, standard dependency; no metrics push agent.
- Counters are registered once at startup and incremented at the point of outcome; the registry is process-local (consistent with the stateless scaling design — each instance's `/metrics` is scraped independently and aggregated by the dashboard).

## Metric Catalogue (OBS-u4.3)

| Metric | Type | Labels | Meaning |
|---|---|---|---|
| `bookings_created_total` | counter | `outcome` = `success` \| `conflict` \| `rejected` \| `error` | Booking creates by outcome |
| `bookings_cancelled_total` | counter | `outcome`, `canceller_role` = `owner` \| `admin` | Cancellations by outcome and canceller role |
| `booking_requests_failed_total` | counter | `error_class` = `unauthorized` \| `forbidden` \| `invalid` \| `conflict` \| `not_found` \| `upstream_timeout` \| `server_error` | Failed requests by RFC 7807 error class |
| `process_uptime_seconds` | gauge | — | Process liveness (mirrors `/health`) |

- **No latency histograms** (explicitly out of scope for the pilot): the p95 targets (NFR1.1/NFR1.2) remain design targets verified functionally, not dashboard-visible.
- **No alerting** (Q3 of the requirements stage): dashboards suffice for the pilot. The metrics above are still emitted so alerting can be added later without code changes; if an SLO is adopted, alert thresholds are set below the SLO breach point per the org operation guardrails.

## Structured Logging Design (OBS-u4.1)

- **One structured (JSON) log line per request outcome** at the boundary: `method`, `path`, `status`, `userId`, `role`, `durationMs`, plus a request/correlation ID.
- **Domain events** (create/cancel, success and failure) log with at minimum: `bookingId`, `userId`, `roomId`, `action` (`BookingCreated` / `BookingCancelled`), `outcome`, and for failures the error class (401/403/400/409/503). No PII beyond the IDs the domain already uses.
- **Correlation**: the request/correlation ID ties log lines together; the booking ID ties create/cancel log lines to the audit event written in the same transaction (the AuditLog carries the idempotency key for creates, per Contract 4) — an incident on one booking traces across log and audit views.
- **Log hygiene**: no secrets, tokens, or full request bodies in logs; the optional cancellation reason is logged only as present/absent (it is user content, SEC-u4.2).

## Health Endpoint (OBS-u4.2)

- `GET /health`: process liveness plus DB connectivity (`SELECT 1` on the pool) as the one deep check; unauthenticated, exposes no data. Its status feeds the dashboard's health panel and any future restart automation.

## Dashboards

A staging dashboard shows:

- Bookings created / cancelled over time (`bookings_created_total`, `bookings_cancelled_total`)
- Failure counts by class (`booking_requests_failed_total`)
- Health status (from `/health` and `process_uptime_seconds`)
- Booking-table row counts (the first operational growth signal, per scalability-requirements.md SC-u4.3)

## SLI/SLO Definitions

- **SLI (shipped)**: request success rate per endpoint (non-5xx / total) derived from the request-outcome log lines and counters, and uptime as seen by the `/health` probe — measured and charted, not committed (best-effort pilot).
- **SLO**: none for the pilot. If one is adopted later, the org operation guardrails apply: a specific percentage over a stated window, with alerting thresholds below the SLO breach point.

## Explicitly Not In Scope (pilot)

- No alerting rules or escalation paths (dashboards suffice; thresholds come with a future SLO).
- No latency histograms, no distributed tracing (all collaborators are in-process — there is no cross-service trace to follow; request-ID correlation in logs is sufficient).

## Rate-Limit Observability Note (Q2)

The gateway/auth middleware owns enforcement and the `X-RateLimit-*` headers; this unit only serves the config. Gateway-side rate-limit metrics are the gateway's own instrumentation, not this unit's — nothing here double-counts 429s.
