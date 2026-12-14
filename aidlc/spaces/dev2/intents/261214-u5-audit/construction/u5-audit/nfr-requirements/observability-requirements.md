# Observability Requirements — u5-audit (AuditUnit)

> **Unit**: U5 AuditUnit (`service`)
> **Upstream**: requirements.md (NFR1, NFR2.4), contract-summary.md (Contract 7), functional-spec.md, rules.md
> **Confirmed answers**: nfr-requirements-questions.md Q1 (A), Q3 (A)

## SLI/SLO Definitions

| ID | SLI | SLO / Alert condition | Rationale |
|----|-----|----------------------|-----------|
| NFR4.1 | Audit write failure rate: `failed audit inserts / total booking operations` | **Alert on any failure** — any audit insert failure blocks bookings (BR1.3), so a failure is a booking outage in progress. This is the unit's health metric. | An audit problem is a booking problem by design (functional-spec.md WF1/WF2). |
| NFR4.2 | GET /audit p95 latency | Alert when p95 exceeds the 300ms target (NFR1.2 of performance-requirements.md) for 5 consecutive minutes | Protects the confirmed query budget; slower-than-target is an early signal before it breaks the budget at scale. |
| NFR4.3 | Audit table growth rate (rows/day) | Informational only — no alert | Confirmed Q3=A: growth is expected (indefinite retention, BR1.8); the signal supports the scalability triggers (scalability-requirements.md). |

These are the unit's required one health metric (NFR4.1) and one error-rate metric (NFR4.1 — the same signal, as the write failure rate **is** this unit's error rate) per the operation-phase guardrails; NFR4.2 and NFR4.3 complete the confirmed standard set.

## Monitoring Requirements

- **Instrumentation**: the insert path is timed around the `AuditServiceV1.logEvent` call inside the booking transaction (latency histogram for NFR1.1 verification); the query path is timed at the HTTP boundary for GET /audit (p95, NFR4.2).
- **Dashboards**: one panel per metric — audit write failures (count and rate, by event type), GET /audit p95, audit row count trend.
- **Alert routing**: NFR4.1 fires at any occurrence with booking-impact severity; NFR4.2 fires after the 5-minute sustained breach at warning severity.

## Logging Standards

- Application logs are structured (JSON) and carry the event type, booking id, and correlation context — but the **audit table itself is the log of record** (BR1.1–BR1.2): application logs never substitute for it.
- Log entries never contain reason text twice-removed from the audit row: the `reason` field of admin cancellations lives only in the audit entry (BR1.7) and is not additionally logged at application level beyond the audit insert result.

## Distributed Tracing

- **Traces**: the audit insert participates in the booking operation's transaction and trace; GET /audit is a single-span server request. A full tracing stack is not required for this unit in this release (workshop scope): structured request logs with a request id satisfy the need. If the monolith adopts tracing, the audit module's `logEvent` spans join the booking trace.

## Alerting Thresholds Summary

| Alert | Condition | Severity |
|-------|-----------|----------|
| Audit write failure | ≥ 1 failed insert | Critical (booking impact) |
| Audit query latency | GET /audit p95 > 300ms for 5 min | Warning |
| Audit table growth | none (informational) | — |
