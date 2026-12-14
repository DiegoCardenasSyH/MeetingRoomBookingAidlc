<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs.

## Interpretations
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->
- 2026-12-14T16:58:26Z — person answered all 6 design questions by editing the file (self-guided mode), then signalled done; answers recorded as-is: single module, generic Result envelope, UTC-instant business-hours checks, 5 ms @ n=1000, exported filter helper, interval-arithmetic alternatives.

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->
- 2026-12-14T17:36:43Z — infrastructure-design (u3-scheduling): person chose a dedicated path-scoped CI workflow for the kernel (Q1 B) over one monolith pipeline, and accepted the extra runner/toolchain prerequisite row (Q5 B) while rejecting a security-scan gate for a zero-dependency, no-I/O library (Q2 A). Library rollback documented as git revert + re-run gates (Q4 A), version stamped by tag with no publishing (Q3 A).

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->
