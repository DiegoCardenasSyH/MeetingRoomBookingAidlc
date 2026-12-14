# NFR Design Questions — u5-audit (AuditUnit)

> **Unit**: U5 AuditUnit (`service`) — immutable audit trail, admin-only query
> **Source**: nfr-requirements/* (NFR1.1–NFR4.1 coverage), functional-spec.md, contract-summary.md (Contracts 4/6/7)
> **Mode**: I'll edit the file

---

## Q1. [Reliability] How should the audit insert behave when it fails inside the booking transaction?

Context: the audit insert shares the booking transaction (BR1.3) and an in-process call to the same database cannot meaningfully be retried after a constraint or connection failure — the transaction is already tainted. Circuit breakers and retries pattern-wise make sense across a network boundary, which this call does not cross.

- A. Fail fast, no retry, no circuit breaker: one attempt, any error rolls the booking transaction back and surfaces as the booking operation's error (BR1.3, NFR3.4/NFR3.5)
- B. Fail fast, but add a single immediate re-attempt of the insert statement on transient connection errors before rolling back (a one-shot retry inside the still-open transaction)
- X. Other (please specify)

[Answer]: A. Fail fast, no retry, no circuit breaker: one attempt, any error rolls the booking transaction back and surfaces as the booking operation's error (BR1.3, NFR3.4/NFR3.5)

---

## Q2. [Performance] Which index set should back the audit table?

Context: the insert must stay p95 < 50ms and GET /audit p95 < 300ms with filters (action, userId, roomId, date range, BR2.2) plus newest-first pagination (BR2.1). Every extra index slows the insert path slightly.

- A. One composite index on `(timestamp DESC)` only — filters are applied as a scan over recent rows; simplest, cheapest for the insert, and pilot-scale volumes are small
- B. Composite indexes matching the query shapes: `(timestamp DESC)` plus `(roomId, timestamp DESC)` and `(user_id, timestamp DESC)` — filter queries stay index-driven as the table grows
- C. B plus a partial index per action value — maximum read performance, most insert overhead
- X. Other (please specify)

[Answer]: A. One composite index on `(timestamp DESC)` only — filters are applied as a scan over recent rows; simplest, cheapest for the insert, and pilot-scale volumes are small

---

## Q3. [Performance] Is offset pagination (page/pageSize, BR2.1) acceptable for GET /audit, or should it be keyset?

Context: offset pagination (`OFFSET n LIMIT m`) matches the confirmed API shape (page, pageSize, total) but degrades linearly on deep pages; keyset pagination stays fast but cannot return a `total` count cheaply and does not fit the confirmed `page` parameter.

- A. Keep offset pagination exactly as the contract defines it (page/pageSize/total) — admin-only, paginated to 50, and pilot-scale totals make deep-page degradation a non-issue; revisit only if the scalability trigger fires
- B. Keep the contract shape but add a defensive maximum page size (e.g. 200) and a `MAX_OFFSET` guard so a deep page cannot become a denial-of-service vector
- X. Other (please specify)

[Answer]: A. Keep offset pagination exactly as the contract defines it (page/pageSize/total) — admin-only, paginated to 50, and pilot-scale totals make deep-page degradation a non-issue; revisit only if the scalability trigger fires

---

## Q4. [Security] Does the audit data need protection beyond the shared monolith's transport and storage encryption?

Context: transport encryption (TLS) and storage-level encryption are infrastructure decisions owned by the monolith/Infrastructure Design. The audit-specific question is whether anything in the audit row is sensitive enough to need more — the only free-text field is the admin's cancellation `reason`, and all rows are admin-readable anyway (BR1.5).

- A. No audit-specific encryption: inherit the monolith's transport/storage encryption; the reason field needs no column-level protection because only admins can read the log (BR1.5) and admins are its intended audience
- B. Column-level encryption on `reason` (application-side encrypt/decrypt) — protects against direct-read of backups, at the cost of losing SQL searchability of reason text
- X. Other (please specify)

[Answer]: A. No audit-specific encryption: inherit the monolith's transport/storage encryption; the reason field needs no column-level protection because only admins can read the log (BR1.5) and admins are its intended audience

---

## Q5. [Observability] How should the audit metrics (write-failure count, GET /audit p95, table growth) be collected?

Context: the confirmed alert set (NFR4.1–NFR4.3) needs a collection mechanism. The choice is monolith-wide and Infrastructure Design will own the backend; this unit only decides what it emits.

- A. Emit to the monolith's standard metrics channel (a shared metrics registry/hook the whole monolith reports through — e.g. Prometheus-style counters and histograms) with unit-labelled series; the exact backend is Infrastructure Design's decision
- B. Structured logs only: emit the three signals as JSON log lines with agreed field names; alerts scrape log-based metrics
- X. Other (please specify)

[Answer]: B. Structured logs only: emit the three signals as JSON log lines with agreed field names; alerts scrape log-based metrics

---

## Q6. [Scalability] Should the audit insert share the monolith's main connection pool or use a dedicated small pool?

Context: the confirmed stack shares the connection pool monolith-wide (Q4=A of tech stack). A dedicated audit pool would isolate the insert path from read-connection exhaustion, but a booking transaction already holds its connection — the audit insert reuses it, so a separate pool would actually add a second connection per booking.

- A. No dedicated pool: the audit insert always uses the booking transaction's existing connection (that is what same-transaction means); pool sizing is the monolith's concern
- B. Dedicated read pool for GET /audit only (writes keep the transaction connection); isolates admin reads from booking traffic
- X. Other (please specify)

[Answer]: A. No dedicated pool: the audit insert always uses the booking transaction's existing connection (that is what same-transaction means); pool sizing is the monolith's concern

---

## Consolidated Summary Confirmation

- Looks correct
- Request changes

[Answer]: Looks correct
