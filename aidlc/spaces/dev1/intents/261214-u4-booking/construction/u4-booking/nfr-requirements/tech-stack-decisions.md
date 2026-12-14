# Technology Stack Decisions — u4-booking (BookingUnit)

> **Unit**: u4-booking (U4 BookingUnit, `service`)
> **Upstream**: contract-summary.md (TypeScript interfaces, PostgreSQL internals), requirements.md (CON8, OQ3), components.md (PostgreSQL per component)
> **Answers**: nfr-requirements-questions.md

This unit's stack is largely pinned by upstream decisions; the genuinely open choices this stage settles are the HTTP framework and the data-access layer.

## Settled Upstream

| Choice | Decision | Why settled |
|--------|----------|-------------|
| Language | **TypeScript** | Contracts 1–4 are specified as TypeScript interfaces (`AuthServiceV1`, `RoomServiceV1`, `SchedulingKernelV1`, `AuditServiceV1`); the build-time link to SchedulingKernelV1 (Contract 3) is a TypeScript import. |
| Database | **PostgreSQL** | The overlap backstop requires the exclusion constraint on `(room_id, tsrange)` for confirmed bookings (BR1.3, NFR3.2); components.md assigns PostgreSQL to every persistence-bearing component. |
| Repository layout | **npm-workspaces monorepo**: this service Unit builds at `apps/api`, consuming the shared `packages/scheduling` library (SchedulingKernelV1) | Team practice (learned 2026-12-14): build service Units directly at the monorepo paths, reuse shared root configs, never create root-level config files. |

## Decisions Made Here

### D1: HTTP framework — Express

- **Decision**: Express 5 as the HTTP layer for `apps/api`.
- **Why**: the unit is a plain REST/JSON service (Contract 7) with no framework-specific needs; Express is the lowest-friction, most widely known Node framework for a workshop team, and the middleware model fits the cross-cutting concerns this unit already owns (auth check, RFC 7807 error mapping, security headers at the proxy/middleware layer per NFR2.7).
- **Alternatives considered**:
  - *NestJS* — brings DI/modules/decorators; more structure than a 5-endpoint pilot service needs, and a steeper ramp for workshop participants. Rejected for v1.
  - *Fastify* — comparable fit with better raw throughput; throughput is not a pilot constraint (NFR1.3 is 50 users). Rejected; Express's ecosystem familiarity wins for this team.
  - *Framework-less (`node:http`)* — maximum control, but hand-rolls routing/validation/error mapping that Express gives for free. Rejected.

### D2: Data access — `pg` with parameterized SQL (no ORM)

- **Decision**: use `pg` (node-postgres) with parameterized queries and hand-written SQL, including the exclusion-constraint insert.
- **Why**: the unit's persistence is small (Booking, BusinessHoursConfig, Holiday, RateLimitConfig) and leans on PostgreSQL-specific features — `tsrange` exclusion constraints, `WHERE status = 'confirmed'` partial indexes — that ORMs model awkwardly. NFR2.6 requires parameterization, which `pg` provides natively; an ORM adds a mapping layer without removing the SQL this unit must control.
- **Alternatives considered**:
  - *Prisma* — nice DX, but expressing the partial exclusion constraint and range types falls back to raw SQL anyway, leaving two sources of truth for the schema. Rejected for this unit.
  - *Knex (query builder)* — a middle ground; rejected as an unnecessary layer given the small, stable query set.
- **Schema migrations**: plain SQL migration files checked into the unit (tooling chosen at code generation; no root-level config per team practice).

### D3: Config/JSON/token handling — standard libraries

- JWT verification uses the `jsonwebtoken` library (the AuthUnit owns issuance; this unit only validates via `AuthServiceV1` in-process, so no network JWT plumbing here).
- IANA timezone handling for business hours/holidays uses `Intl.DateTimeFormat` with `timeZone` (built into Node) — no extra dependency for the zone math the kernel validation needs.

### D4: In-process collaborators

- AuthUnit, RoomUnit, and AuditUnit are called as **in-process TypeScript interfaces** (Contracts 1, 2, 4) — no HTTP clients, no serialization between units (single deployable per contract-design resolution #3). The Q5 2 s timeout applies to the logical call budget; with in-process calls the timeout guards against a slow downstream DB operation, implemented as a race against the call's promise.

## Deferred (owned by later stages)

- Container/runtime/deployment tooling → infrastructure-design / deployment stages (OQ4).
- Secrets delivery (DB credentials, JWT verification material) → environment/secrets manager at deploy (security-requirements.md); wiring owned by infrastructure.
- Rate-limit enforcement mechanism → gateway/auth middleware (BR4.4), not this unit.
