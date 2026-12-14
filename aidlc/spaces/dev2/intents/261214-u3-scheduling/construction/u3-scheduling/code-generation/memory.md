<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs.

## Interpretations
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->
- 2026-12-14T17:56:04Z — duration bounds (BR3.10) held as kernel constants 1–480 minutes; no upstream artifact pins values and the 1-minute minimum is forced by the mandated BR3.12 boundary pair (17:59–18:00 must be valid)
- 2026-12-14T17:56:04Z — PAST_START compares against the evaluation instant (Date.now()); Contract 3's signature has no `now` parameter, so determinism is bounded by the wall clock for that one check
- 2026-12-14T17:56:04Z — `RoomAvailability.alternatives?` added though entities.md does not name it; approved plan Step 9 and the test instructions require returning BR3.7 suggestions, so the plan is the asking source

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->
- 2026-12-14T17:56:04Z — vitest pinned to ^5.1.2 instead of an unspecific dev dependency; the documented workspace-root run command resolves that version, and the kernel keeps zero runtime dependencies
- 2026-12-14T17:56:04Z — created a workspace-root resolution shim `node_modules/.bin/vitest` (symlink into the repo's vitest) so the recorded unit run commands execute as written from the workspace root; tooling plumbing, not application source
- 2026-12-14T18:05:00Z — revisión monorepo aprobada por la persona: el pin vitest ^5.1.2 queda sustituido por el runner compartido de la raíz del monorepo (^2.1.0, resuelto 2.1.9); suite 22/22 green tras la adaptación
- 2026-12-14T18:05:00Z — añadido shim `node_modules/.bin/tsc` en la raíz del workspace AI-DLC: `npx tsc -b repos/meeting-room-booking-app` no resolvía TypeScript desde la raíz; con el shim el comando grabado corre tal cual
- 2026-12-14T18:05:00Z — tsconfig raíz solution-style añadido al repo (el monorepo del líder no traía ninguno y `tsc -b` con project references lo requiere); señalado al revisor como único añadido fuera de `packages/scheduling/`
- 2026-12-14T18:05:00Z — la raíz del monorepo declara el script `lint: eslint .` sin archivo de configuración ESLint; lint no es ejecutable y no se inventó configuración (brecha a resolver a nivel de monorepo)

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->
