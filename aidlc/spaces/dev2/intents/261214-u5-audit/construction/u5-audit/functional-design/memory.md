<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs.

## Interpretations
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->

- 2026-12-14T19:32:48Z — treated the lead's Contract 4 same-transaction audit write as the default stance and asked only to confirm it; the person confirmed (Q1=A), so u5-audit inherits the contract's failure semantics verbatim
- 2026-12-14T19:32:48Z — the lead's contract-summary says idempotencyKey is "added to AuditLog entity in Components.md", but the inherited components.md AuditLog attributes omit it; surfaced as a data-model question rather than silently adding it

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->

- 2026-12-14T19:32:48Z — no booking_id column on AuditLog: the confirmed field set (Q2=A) added only idempotency_key, cancelled_by and reason, so Booking correlation stays logical (room + time range + idempotency_key) rather than a stored FK; the ER view and relationship block document this explicitly

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->

- 2026-12-14T19:32:48Z — asked about sort order for GET /audit (contract pins filters and pagination but not ordering); recommended newest-first for admin triage and the person accepted

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->

