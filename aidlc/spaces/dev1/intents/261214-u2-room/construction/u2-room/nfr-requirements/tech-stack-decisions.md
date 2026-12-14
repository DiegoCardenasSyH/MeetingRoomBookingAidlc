# Tech Stack Decisions — u2-room (RoomUnit)

> **Unit**: u2-room (RoomUnit, `service`) — Room catalog management
> **Sources**: `nfr-requirements-questions.md` (Q4), team practice `## Way of Working` (npm-workspaces monorepo paths), `contract-summary.md` (Contract 2 TypeScript interfaces), `tech-stack-decisions` of u1-auth (Q4: follow u1-auth's stack)

---

## Decision

- **D-1 (Q4: follow u1-auth's stack)**: u2-room is implemented in **TypeScript inside `apps/api`** (the npm-workspaces monorepo service path), reusing the shared root configs (`tsconfig`, ESLint, Prettier) and the same database/ORM setup u1-auth already uses. u2-room adds its module inside `apps/api`; no root-level config files are created (team practice, learned 2026-12-14).

## Rationale

- The team practice mandates building service Units directly at the npm-workspaces monorepo paths, reusing shared root configs (learned at u1-auth code generation).
- Contract 2 and Contract 5 already fix the unit's interfaces in TypeScript (`RoomServiceV1`, `AuthServiceV1.validateToken`), so the language decision is already made upstream.
- The unit is simple CRUD on a small table plus two in-process reads; an independent stack decision (option B) would add toolchain divergence for no benefit.

## Selections (inherited, recorded for traceability)

| Area | Choice | Source |
|------|--------|--------|
| Language | TypeScript (strict, via shared root `tsconfig`) | u1-auth, Contract 2/5 |
| Runtime/service module | `apps/api` workspace package, monolith deployable | team `## Way of Working` |
| Lint/format | Shared root ESLint + Prettier configs | org `## Code Style`, team `## Code Style` |
| Database/ORM | Same setup as u1-auth (shared `bookings`/`rooms` tables; parameterized queries per NFR2.11.1) | u1-auth, FR3.5, BR2.9 |
| Interface versioning | In-code interface versions (`RoomServiceV1`) | Contract 2, contract-summary ownership rules |

## Consequences

- u2-room code lands under `apps/api` (module folder for the room catalog), the `RoomServiceV1` interface is exported for u4-booking to consume in-process (WF2.6).
- No new infrastructure tooling, no new database technology (OQ3 was resolved to the shared DB at contract design), no additional deployment artifact — the monolith's existing pipeline carries it.
- Linter and type-check run through the shared root configs in CI before merge (team `## Code Style`).
