<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs.

## Interpretations
- 2026-12-14T16:40:48Z — treated NFR2.6 as "OK with a documented N/A target" rather than a bare N/A coverage row; the questions file records an explicit disposition (Q5), so a derived row NFR2.6.1 documents it in security-requirements.md and the coverage row points there.
- 2026-12-14T16:40:48Z — hosted the reliability (NFR3.1.1, NFR3.2.1) and the derived latency budget (NFR1.2.1) inside security-requirements.md and tech-stack-decisions.md because the unit kind `library` produces no separate performance/reliability/scalability/observability artifacts, yet Q2, Q3, Q7 and Q8 did derive real U3 obligations that had to stay traceable.

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->

## Tradeoffs
- 2026-12-14T16:40:48Z — chose zero runtime dependencies including no date library (TS2/TS3): UTC-instant comparison at minute precision needs no tzdb; business-hours interpretation over BusinessHoursConfig stays a pure, tested mapping. Adding a dependency would amend BR3.8 and is flagged as a reversibility-sensitive decision.

## Open questions
- 2026-12-14T16:40:48Z — NFR Design may want to size a property-based/fuzz test for the Q12(b)/(f) extreme-range and overflow inputs; deferred there as a candidate, not a v1 commitment (tech-stack-decisions.md, Deferred Choices).
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->
