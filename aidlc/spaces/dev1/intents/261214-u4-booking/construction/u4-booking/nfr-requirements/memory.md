<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs.

## Interpretations
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->
- 2026-12-14T21:04:11Z — Interpreted Q1's "best-effort, no formal SLO" as still shipping the /health probe and uptime measurement; measurement without commitment keeps a later SLO adoption plumbing-free.
- 2026-12-14T21:04:11Z — Tradeoff: pg with raw parameterized SQL over an ORM (Prisma/Knex); the tsrange exclusion constraint and partial indexes are the unit's core invariant and ORMs model them awkwardly.
- 2026-12-14T21:04:11Z — Tradeoff: Express over Fastify/NestJS; throughput is not a pilot constraint (50 users) and ecosystem familiarity matters more for the workshop team.
