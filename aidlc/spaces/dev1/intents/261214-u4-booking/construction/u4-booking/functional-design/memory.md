<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs.

## Interpretations
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->

- 2026-12-14T20:51:03Z — mapped AC6.2.1–AC6.2.3 (rate-limit enforcement) as N/A → u1-auth rather than covered here: the story map's US6.2 row names U1 for enforcement while u4-booking only stores/serves the config (BR4.4); this keeps enforcement tests from being double-counted.
- 2026-12-14T20:51:03Z — marked AC4.5.2 (other-room suggestions) N/A on BR3.3 with justification instead of OK: the person chose same-room-only suggestions, so that criterion is intentionally narrowed, not covered.
- 2026-12-14T20:51:03Z — kept two booking statuses with "past" as a query-time view (Q1 A) over a lazy/job-based completed status; simplest model, no scheduler dependency.

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->

- 2026-12-14T20:51:03Z — opened 7 questions for u4-booking; the settled ground (contracts, overlap, idempotency, audit) stayed out; AC3.1.2 vs AC3.1.3 conflict and the contract-vs-requirements holiday discrepancy are the ones needing a real decision.
