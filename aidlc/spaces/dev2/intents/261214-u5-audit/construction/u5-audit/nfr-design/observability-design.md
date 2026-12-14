# Observability Design — u5-audit (AuditUnit)

> **Unit**: U5 AuditUnit (`service`)
> **Upstream**: observability-requirements.md (NFR4.1–NFR4.3), performance-requirements.md, reliability-requirements.md, security-requirements.md, scalability-requirements.md, tech-stack-decisions.md, functional-spec.md, contract-summary.md (Contracts 4/6/7)
> **Confirmed answers**: nfr-design-questions.md Q5 (B)

## Collection Mechanism (Q5=B — structured logs only)

The unit emits its three signals as **structured JSON log lines** with agreed field names; no
in-process metrics registry or counters are used. Alerts derive from log-based metrics
(LogQL/CloudWatch-style log metric filters) once Infrastructure Design owns the backend — the
unit decides only what is emitted and names the fields.

Two log lines per signal carry it:

1. **Write outcome line** — emitted once per `logEvent` call, on success or failure:

```json
{
  "signal": "audit_write",
  "event_type": "BookingCancelled",
  "booking_id": "…",
  "outcome": "inserted | insert_failed",
  "error_code": null,
  "duration_ms": 12.4,
  "request_id": "…"
}
```

2. **Query line** — emitted once per `GET /audit` request:

```json
{
  "signal": "audit_query",
  "filters": { "action": null, "user_id": null, "room_id": null, "start_date": null, "end_date": null },
  "page": 1,
  "page_size": 50,
  "row_count": 50,
  "total": 173,
  "status_code": 200,
  "duration_ms": 84.2,
  "request_id": "…"
}
```

## Signal-to-Metric Mapping (SLI/SLO)

| ID | Signal | Derived metric | SLO / alert condition (as confirmed) |
|----|--------|----------------|--------------------------------------|
| NFR4.1 | `audit_write` lines with `outcome: insert_failed` | failed inserts / total booking operations (log metric filter on outcome) | **Alert on any occurrence — Critical severity**; a failure is a booking outage in progress (it blocks bookings, BR1.3) |
| NFR4.2 | `audit_query` lines with `duration_ms` | GET /audit p95 from the logged durations | Alert when p95 > 300ms for 5 consecutive minutes — **Warning severity** |
| NFR4.3 | audit table growth (rows/day) | row-count trend from the query line's `total` (plus the scalability trigger set) | Informational only, no alert |

These satisfy the operation-phase guardrails: NFR4.1 is both the unit's health metric and its
error-rate metric — the same signal by design.

## Logging Design

- All application logs are structured JSON with the fields above plus standard monolith context
  (correlation/request id, service label). The `request_id` is the correlation id: it is
  propagated from the incoming HTTP request (query line) and from the booking operation's
  context on the write line, so a failed insert line and the booking operation that failed are
  one investigation.
- **The audit table is the log of record** (BR1.1–BR1.2): application log lines never substitute
  for an audit row and never carry its role.
- **`reason` field discipline** (BR1.7): the cancellation reason lives only in the audit row.
  The write line records the event type and outcome — it does not echo reason text.
- No stack traces in HTTP responses (NFR2.8); the driver error text and stack go into the
  `insert_failed` log line's structured `error_code`/error detail fields instead.

## Tracing Design

- Workshop scope: no distributed tracing stack is adopted for this unit. Structured request logs
  with a request id satisfy the correlation need.
- If the monolith adopts tracing later, the unit's two instrumented points — the `logEvent`
  span inside the booking transaction and the GET /audit server span — are the module's only
  spans, and they join the caller's trace by propagating the request id they already emit.

## Dashboards & Alert Routing

One panel per signal, emitted by the log-based backend Infrastructure Design will own:

| Panel | Series | Alert |
|-------|--------|-------|
| Audit write failures | count and rate by `event_type` | ≥1 failure → Critical, routes with booking-impact severity |
| GET /audit latency | p95 (and p50 for context) from `duration_ms` | p95 > 300ms for 5 min → Warning |
| Audit table growth | `total` row count trend | none (informational) |

Alert routing thresholds sit exactly at the confirmed conditions: the Critical channel fires at
the first occurrence (bookings are being rejected), the Warning channel fires after the
5-minute sustained breach (early signal, before the budget breaks at scale).

## Traceability

- NFR4.1 → write-outcome log line, log-derived failure metric, any-occurrence Critical alert.
- NFR4.2 → query log line durations, p95 metric, 5-minute Warning alert.
- NFR4.3 → growth trend from query-line totals, informational.
- Correlation id propagation → `request_id` on both lines, shared with the booking context.