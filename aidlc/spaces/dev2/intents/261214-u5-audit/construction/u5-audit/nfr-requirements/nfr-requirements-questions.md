# NFR Requirements Questions — u5-audit (AuditUnit)

> **Unit**: U5 AuditUnit (`service`) — immutable audit trail, admin-only query
> **Source**: functional-spec.md + rules.md (BR1.1–BR2.2), requirements.md (NFR1–NFR4), contract-summary.md (Contracts 4/6/7)
> **Mode**: I'll edit the file

---

## Q1. [Performance] What latency budgets apply to the audit unit?

Context: the audit insert runs inside the booking transaction, so its cost lands directly on the booking creation budget (NFR1.2: booking create p95 < 500ms). The admin query GET /audit has no target anywhere yet; the audit table grows by ~2 rows per booking operation.

- A. Audit insert p95 < 50ms (measured inside the booking transaction) and GET /audit p95 < 300ms at pilot scale
- B. Audit insert p95 < 20ms and GET /audit p95 < 200ms (tighter, more headroom demanded from indexes)
- C. No separate audit targets: the audit insert only needs to stay well inside the 500ms booking budget, and GET /audit inherits the general availability query budget of 200ms (NFR1.1)
- X. Other (please specify)

[Answer]: A. Audit insert p95 < 50ms (measured inside the booking transaction) and GET /audit p95 < 300ms at pilot scale

---

## Q2. [Security] Is tamper evidence wanted beyond the database-level append-only enforcement?

Context: the confirmed design enforces immutability by revoking UPDATE/DELETE from the application's DB role (BR1.4). That stops the application from rewriting history; it does not detect a privileged actor (DBA, compromised admin credential with direct DB access) modifying rows out of band. A per-row hash chain would make any tampering detectable, at the cost of extra design and test effort.

- A. None for this release: DB-role revocation is the accepted control; tamper evidence is not required for the workshop scope
- B. Add a per-row hash chain (each row hashes its payload plus the previous row's hash; nightly verification job detects gaps)
- X. Other (please specify)

[Answer]: A. None for this release: DB-role revocation is the accepted control; tamper evidence is not required for the workshop scope

---

## Q3. [Observability] What should be monitored and alerted on for the audit unit?

Context: because an audit write failure rolls the booking back (BR1.3), an audit problem becomes a booking outage — the failure rate on `AuditComponent.logEvent` must be watched closely. The log query is admin-facing and lower stakes. Org operation guardrails require at least one health metric and one error-rate metric per service.

- A. Standard set: audit write failure rate (alert on any failure — it blocks bookings), GET /audit p95 latency (alert when above the Q1 target for 5 minutes), and audit table growth rate (informational)
- B. Write-failure alert only (the minimum the guardrails demand); no latency or growth monitoring in this release
- C. A. plus a daily consistency job that reconciles committed bookings against audit rows and alerts on any gap
- X. Other (please specify)

[Answer]: A. Standard set: audit write failure rate (alert on any failure — it blocks bookings), GET /audit p95 latency (alert when above the Q1 target for 5 minutes), and audit table growth rate (informational)

---

## Q4. [Tech stack] Which technology stack should u5-audit be built on?

Context: the tech stack is still formally undecided (CON8), and this stage must record the stack decision. The lead's contract artifacts already assume TypeScript interfaces and PostgreSQL (exclusion/unique constraints, app-role privileges), and the monolith deploys as one artifact.

- A. Confirm TypeScript (Node.js) + PostgreSQL, monolith-shared: the audit unit is a module in the single deployable, sharing the connection pool, with its tables owned by an audit-scoped DB role
- B. TypeScript (Node.js) + PostgreSQL, but flag the audit tables for an earlier extraction to a separate schema so a future audit-service split needs no data migration
- C. Another stack (say which)
- X. Other (please specify)

[Answer]: A. Confirm TypeScript (Node.js) + PostgreSQL, monolith-shared: the audit unit is a module in the single deployable, sharing the connection pool, with its tables owned by an audit-scoped DB role

---

## Consolidated Summary Confirmation

Your answers, all together:

- Audit latency (Q1): audit insert p95 < 50ms measured inside the booking transaction; GET /audit p95 < 300ms at pilot scale
- Tamper evidence (Q2): none for this release — DB-role revocation is the accepted control for the workshop scope
- Monitoring (Q3): audit write failure rate (alert on any failure), GET /audit p95 latency (alert above target for 5 minutes), audit table growth rate (informational)
- Tech stack (Q4): TypeScript (Node.js) + PostgreSQL, monolith-shared — the audit unit is a module in the single deployable, sharing the connection pool, tables owned by an audit-scoped DB role

- Looks correct
- Request changes

[Answer]: Looks correct
