<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs.

## Interpretations
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->

- 2026-12-14T19:46:33Z — mapped detailed inception sub-IDs to this Unit: the sensor pulled NFR1.1–NFR4.1 sub-IDs (availability query p95, cancel authorization, rate limiting, security headers, overlap constraint) that actually belong to other Units; recorded them as N/A with reasons rather than inventing coverage.

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->

- 2026-12-14T19:46:33Z — wrote the fail-closed rule explicitly (no degraded audit mode) even though the stage prose only implies it via BR1.3; committing a booking without its audit row is a correctness violation, not a degradation candidate.

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->

- 2026-12-14T19:46:33Z — indefinite audit retention (BR1.8) may collide with a future right-to-erasure obligation; flagged in security-requirements.md as a future compliance question, not a requirement now.
