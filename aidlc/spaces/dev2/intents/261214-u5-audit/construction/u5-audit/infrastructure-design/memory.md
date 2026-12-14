<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs.

## Interpretations
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->

- 2026-12-14T20:08:33Z — the person's confirmed answers (no CI platform, local builds only, staging only, self-hosted everything) deliberately relax three affirmed team practices (CI linter before merge, staging deploys on merge, production manual approval). Recorded the relaxation as a conscious choice in cicd-pipeline.md rather than silently contradicting team.md.

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->

- 2026-12-14T20:08:33Z — backup/PITR posture for the self-hosted PostgreSQL (volume snapshots + logical dumps, no point-in-time recovery) is accepted workshop-grade; if audit integrity ever becomes a compliance obligation (security-design NFR2.5), revisit both.
