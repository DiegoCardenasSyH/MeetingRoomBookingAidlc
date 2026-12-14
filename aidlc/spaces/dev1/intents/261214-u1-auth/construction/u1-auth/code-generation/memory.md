<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs.

## Interpretations
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->

- 2026-12-14T18:00:02Z — refresh-token lookup implemented as findActiveByUserId + bcrypt.compare per candidate; bcrypt's per-hash salt makes a hash-keyed findUnconsumedByHash impossible, and UC3's semantics only need user-scoped candidates.
- 2026-12-14T18:43:20Z — vitest 2.1 project discovery: named projects live in apps/api/vitest.projects.ts (defineWorkspace), because vitest 2.1 does not read inline test.projects (that arrived in 2.2); keeps the documented test:unit/test:integration scripts working.

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->

- 2026-12-14T18:00:02Z — delivered 27 tests vs the plan Summary's "14 tests" line; the plan's own itemized Step 8/Step 10 behaviors sum higher and every itemized behavior is covered, so nothing itemized was dropped.
- 2026-12-14T18:00:02Z — added a test-only /probe route (tests only) to exercise the auth middleware; no extra production endpoint invented.
- 2026-12-14T18:43:20Z — monorepo integration (Steps 13–18) at the lead's request: leader's root configs adopted, unit root configs removed, code relocated by git mv byte-unchanged; vitest ^1→^2.1.0 (leader pin); commits e7a0608 + merge + ade3b6f on u1-auth, no push. C3 (.env.* vs .env.example) and root-script gaps (tsc -b, format:check, Dockerfile npm ci) flagged to the lead, not changed.

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->

- 2026-12-14T18:00:02Z — ESLint ^9 flat config over the tech-stack draft's eslint ^8; the plan pinned no ESLint version and eslint.config.js implies flat config; keeping v8 would fight the config format the plan names.
- 2026-12-14T18:43:20Z — eslint/prettier/lefthook declared as @mrbooking/api devDependencies instead of editing the leader's root package.json; npm hoisting makes the leader's root `lint` work while leaving the leader's file untouched.

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->

- 2026-12-14T18:00:02Z — unit-assembled coverage is 78.97% vs the 80% project floor (untested bootstrap: main.ts, pool.ts, migrate.ts, config/); Build and Test judges the floor on the assembled suite — watch there.
- 2026-12-14T18:00:02Z — npm audit reports 21 vulnerabilities (3 critical) in transitive deps at plan-pinned versions; routed for security review at the gate.
- 2026-12-14T18:43:20Z — Dockerfile build context apps/api leaves the root lockfile outside it (npm install, not npm ci); reproducibility choice belongs to the lead.
