<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs.

## Interpretations
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->
- 2026-12-14T00:00:00Z — treated u1-auth's answered platform decisions (docker-compose single VM, staging only, self-hosted Postgres, Prometheus+Loki, no CI, .env secrets) as project-level facts rather than re-asking them; only the room-specific deltas (inherit-as-is, alert routing) went to questions.

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->
- 2026-12-14T00:00:00Z — several upstream NFR IDs (NFR1.1, NFR1.2, NFR2.11, NFR2.12, NFR2.3, NFR4.1) marked N/A in traceability.json with reasons: they are owned by other units or need no infrastructure resource; the stage allows N/A with a reason.

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->
- 2026-12-14T00:00:00Z — recreate deploy strategy with manual smoke test instead of automated probes: matches the no-CI workshop platform and the ASM5 manual verification stance; automated post-deploy checks deferred with the CI platform itself.

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->

