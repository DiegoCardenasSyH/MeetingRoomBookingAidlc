# Tech Stack Decisions — u5-audit (AuditUnit)

> **Unit**: U5 AuditUnit (`service`)
> **Upstream**: requirements.md (CON8), contract-summary.md (Contracts 4/6/7), functional-spec.md, rules.md
> **Confirmed answers**: nfr-requirements-questions.md Q4 (A)

## Decision

**Confirmed: TypeScript (Node.js) + PostgreSQL, monolith-shared.** The audit unit is a module in the single deployable — it shares the monolith's HTTP server, process, and database connection pool — and its audit tables are owned by a dedicated, audit-scoped database role (Q4=A). This resolves constraint CON8 (tech stack undecided) for this Unit.

## Selections and Rationale

| Layer | Choice | Rationale |
|-------|--------|-----------|
| Language | TypeScript (Node.js) | Matches the contract artifacts: `AuditServiceV1`, `AuthServiceV1` interfaces are already specified in TypeScript (Contracts 1/4/6). Strong typing fits the versioned-interface model (interface versions in code). |
| Framework | Node.js HTTP server within the shared monolith deployable | Contract 7 is REST/HTTPS with RFC 7807 errors; the audit unit owns GET /audit as one route of the monolith. No separate audit service or process (Q4=A). |
| Database | PostgreSQL, same database as the rest of the monolith | BR1.3 requires the audit insert to share the booking transaction — only a shared database makes same-transaction inserts possible. PostgreSQL's role-based privilege system directly implements BR1.4 (INSERT/SELECT-only audit role). |
| Query access | PostgreSQL client with parameterized queries only (NFR2.6-inception) | No SQL concatenation; required by security-requirements.md NFR2.7. |
| Formatter / linter | Prettier + ESLint (project root configuration) | Deferred choice per the team's Code Style practice: configured at the monolith root, runs in CI before merge, failure blocks the PR. No team-specific conventions beyond the linter. |

## Database Role and Privilege Model

- An **audit-scoped DB role** owns the audit table. The application's primary DB role holds INSERT and SELECT on the audit table only — no UPDATE, no DELETE (BR1.4). The audit role itself is not used by application code; it owns the schema objects (tables, indexes, constraints).
- This is the enforcement point for the immutability requirement and the future extraction path: a future audit-service split reconfigures the role grant, not the data.

## Decisions Explicitly Not Taken

- **Not an async/evented audit pipeline**: the write must be transactional (BR1.3, NFR3.1 of reliability-requirements.md); a queue-based design would break strong consistency and is rejected.
- **No separate audit database or service in this release** (Q4=A); the earlier-extraction flag (option B) was not chosen.

## Traceability

This decision set resolves inception CON8 and OQ3 (database choice) for this Unit: PostgreSQL, monolith-shared.
