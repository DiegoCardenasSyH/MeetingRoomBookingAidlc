<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs.

## Interpretations
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->
- 2026-12-14T00:00:00Z — read Q1 answer A as superseding the scripted load check in performance-requirements.md § Benchmarks, not as an edit to that frozen artifact; the supersession is stated in performance-design.md so the manual stance governs u2-room while the requirement file keeps its recorded text.

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->
- 2026-12-14T00:00:00Z — NFR2.3 (rate limiting 10 req/min/user) is recorded as a deliberate non-goal for room endpoints (requirements.md scopes it to booking endpoints); documented in security-design.md rather than silently omitted.

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->
- 2026-12-14T00:00:00Z — no caching layer and no tracing (NFR1.5.2, NFR-OBS-7): invalidation risk and unused spans outweigh measurable gains at ≤10 rooms inside one process; revisit triggers recorded instead of machinery.

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->

