<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs.

## Interpretations
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->

- 2026-12-14T19:55:53Z — single `(timestamp DESC)` index over filter-matching composites (Q2=A): the insert shares the booking p95 budget, so insert cost beats read-side filter speed at pilot scale; the extension plan is a deployment-time index addition, so the choice is cheap to reverse.

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->

- 2026-12-14T19:55:53Z — log-based metrics (Q5=B) depend on Infrastructure Design owning the backend; the unit only emits JSON lines with agreed field names. Confirm the field-name contract survives into Infrastructure Design.
