<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs.

## Interpretations
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->
- 2026-12-14T21:29:47Z — resumed with the plan already approved; building directly from the 13 plan steps without re-writing them. The approved plan bakes in the functional-spec's Phase-2 behaviour (real RoomServiceV1 calls), which supersedes the sequencing note's Phase-1 mock wording since the repo already carries u1/u2/u5 collaborators and packages/scheduling.

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->
- 2026-12-14T21:52:10Z — rewrote the two unit-scoped commands in unit-test-instructions.md from `npm --prefix … exec -- vitest run --project unit <files>` to `npm --prefix … run test:unit -- <files>`: the exec form keeps the outer workspace root as cwd, so vitest resolved the file filters against the wrong root and exited 1 with "No test files found" (verified before editing). The run-script form runs the filters against apps/api and both commands were verified green from the workspace root (40/40 unit, 15/15 integration). Guard Policy is off, so the edit continues the build without a re-approval stop; the engine's change notice carries it.

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->
