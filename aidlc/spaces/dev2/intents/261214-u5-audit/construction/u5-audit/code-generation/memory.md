<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs.

## Interpretations
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->

- 2026-12-14T20:15:12Z — the approved plan's paths (`src/audit/`, `src/db/migrations/005_audit_log.sql`, `test/audit/`) are monolith-relative shorthand; the actual monolith lives at `repos/meeting-room-booking-app/apps/api` with TypeScript migrations under `apps/api/migrations/`. The build maps plan paths onto the real monolith layout (and its `.ts` migration convention) rather than creating a parallel `src/db/migrations` tree, keeping the approved step order and schema content unchanged.

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->

- 2026-12-14T20:20:41Z — the build wrote outside the audit module once: `apps/api/tests/unit/api/authApi.test.ts` needed its config-literal assertions extended because `AUDIT_LOG_TABLE` joined the config schema; the suite would not compile otherwise. Listed in source-manifest.json for the reviewer's attention.

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->

- 2026-12-14T20:20:41Z — DB tests run on real PostgreSQL via a disposable container (`DATABASE_URL`) instead of the monolith's testcontainers helper: `@testcontainers/postgresql` is declared but not installed in this clone, and the test instructions sanction the `DATABASE_URL` route. `npm ci` restored lockfile state so the named test command could run; no new dependency.

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->

- 2026-12-14T20:20:41Z — plan says "8 tests across 3 files" but its own steps enumerate 16 cases; the build built all 16 (Minimal is a floor). Flagged in code-summary.md for the reviewer.
