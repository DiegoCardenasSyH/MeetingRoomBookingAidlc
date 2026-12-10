**Collaborator:** aidlc-developer-agent
## Contribution
### Naming Conventions for Booking Domain
The draft rules (P1–P8) correctly identify core domain entities but lack explicit naming conventions. For a workshop-scoped greenfield project, I recommend establishing these conventions early:

- **Entities**: `Room`, `Booking`, `TimeSlot` (PascalCase, singular) — aligns with TypeScript/Go/Java conventions and ORM mappings
- **Value Objects**: `RoomId`, `BookingId`, `UserId` (opaque ID types, not raw strings/UUIDs) — supports P6 (opaque references)
- **DTOs/Contracts**: `RoomAvailabilityQuery`, `CreateBookingRequest`, `BookingResponse` (suffix by purpose)
- **Repository/DAO**: `RoomRepository`, `BookingRepository` (interface in domain, implementation in persistence)
- **Services**: `AvailabilityService`, `BookingService` (domain services, not "Manager" or "Handler")
- **Error Types**: `BookingConflictError`, `RoomNotFoundError`, `InvalidTimeRangeError` (suffix `Error`, domain-specific)

### Layer Boundaries
The project-specific rules imply but don't explicitly define layer boundaries. For a workshop scope, a three-layer architecture is appropriate:

```
api/           → HTTP handlers, request/response mapping, validation (P2)
domain/        → Entities, value objects, domain services, repository interfaces, domain errors
persistence/   → Repository implementations, DB schema, migrations, transaction management (P1)
```

**Key boundaries**:
- API layer imports domain only (never persistence)
- Domain layer has zero external dependencies
- Persistence layer implements domain repository interfaces
- Dependency rule: inner layers know nothing of outer layers

### Error Handling for Overlap Conflicts
P1 mandates DB-level overlap prevention. The error handling strategy should be:

1. **Domain layer**: Define `BookingConflictError` with fields `{ requestedRoomId, requestedStart, requestedEnd, conflictingBookingId }`
2. **Persistence layer**: Catch unique constraint violation (PostgreSQL `23P01` / SQL `23505`), map to `BookingConflictError`
3. **API layer**: Map `BookingConflictError` → HTTP 409 with structured body `{ error: "BOOKING_CONFLICT", details: {...} }`
4. **Idempotency (P3)**: Client provides `Idempotency-Key` header; API layer checks before domain call; return 200 with existing booking on replay

Recoverable vs fatal distinction (M3, M4):
- **Recoverable**: `BookingConflictError` (client can retry with different time), transient DB errors (retry with backoff)
- **Fatal**: `RoomNotFoundError`, `InvalidTimeRangeError`, schema migration failures (fail fast, alert)

### File Organization for Workshop Scope
Given the workshop scope (minimal viable booking flow), structure the codebase for discoverability and low ceremony:

```
src/
├── api/
│   ├── routes/
│   │   ├── rooms.ts          # GET /rooms, GET /rooms/:id/availability
│   │   └── bookings.ts       # POST /bookings, DELETE /bookings/:id
│   ├── middleware/
│   │   ├── validation.ts     # Zod schemas for P2
│   │   ├── idempotency.ts    # P3 implementation
│   │   └── error-handler.ts  # Maps domain errors → HTTP responses
│   └── server.ts             # App bootstrap
├── domain/
│   ├── entities/
│   │   ├── Room.ts
│   │   ├── Booking.ts
│   │   └── TimeSlot.ts
│   ├── value-objects/
│   │   ├── RoomId.ts
│   │   ├── BookingId.ts
│   │   └── UserId.ts
│   ├── services/
│   │   ├── AvailabilityService.ts
│   │   └── BookingService.ts
│   ├── repositories/
│   │   ├── RoomRepository.ts     # interface
│   │   └── BookingRepository.ts  # interface
│   └── errors/
│       ├── BookingConflictError.ts
│       ├── RoomNotFoundError.ts
│       └── InvalidTimeRangeError.ts
├── persistence/
│   ├── repositories/
│   │   ├── PgRoomRepository.ts
│   │   └── PgBookingRepository.ts
│   ├── schema/
│   │   ├── rooms.sql
│   │   ├── bookings.sql          # Unique constraint for P1
│   │   └── audit_log.sql         # P4
│   ├── migrations/
│   └── db.ts                     # Connection pool, transaction helper
├── config/
│   └── index.ts                  # Env validation (M1)
└── main.ts                       # Entry point
```

**Workshop-specific guidance**:
- Keep it flat; no `modules/` or `features/` until the domain grows
- Co-locate tests with source (`*.test.ts` alongside `*.ts`) for workshop velocity
- Single `package.json` at root; no monorepo tooling yet

### Code Style Conventions (Deferred Until Stack Decision)
Evidence.md §59 correctly notes formatter/linter choice is deferred. When the stack is decided (likely TypeScript/Node.js for workshop velocity), adopt:

- **Formatter**: Prettier (single quotes, trailing commas, 100 char line width)
- **Linter**: ESLint with `typescript-eslint`, `eslint-plugin-import` (enforce layer boundaries via `no-restricted-imports`)
- **Type Safety**: `strict: true` in `tsconfig.json`; no `any` in domain layer
- **Imports**: Absolute from `src/` root (`@/domain/...`, `@/api/...`)

### Additional Developer Concerns for the Gate

| Concern | Recommendation |
|---------|----------------|
| **Time handling** | Use `date-fns` or `luxon` (not raw `Date`); store UTC in DB; P2 validation uses business hours in local TZ |
| **Pagination (P7)** | Cursor-based pagination for availability; default page size 20, max 100 |
| **Audit log (P4)** | Separate `audit_log` table; async write via outbox pattern or fire-and-forget with retry |
| **Soft delete (P8)** | `deleted_at` timestamp on `rooms`; unique constraint on `(room_id, start_time, end_time) WHERE deleted_at IS NULL` |
| **Test strategy** | Workshop scope → org default `poc`/`workshop` floor (existing suite green). Add contract tests for API layer, unit tests for domain services. |

## Positions
**AGREE:**
- M1–M8, M17–M27 (Org Construction/Operation guardrails) — solid baseline
- P1 (DB-level overlap prevention) — correct; application-level checks race
- P2 (Time range validation at API boundary) — aligns with M2
- P3 (Idempotent booking creation) — essential for retry safety
- P4 (Audit log create/cancel/modify) — compliance requirement for shared resource
- P5 (No overlap via modify) — cancel+rebook keeps single validation path
- P6 (Opaque room references) — prevents enumeration
- P7 (Paginate availability) — DoS protection
- P8 (Soft-delete rooms) — referential integrity

**OBJECT / MODIFY:**
- **Testing Posture (team-practices.md §37–46)**: The org default suggests test-after for `workshop` scope with no coverage floor. For a booking system where overlap prevention is the core invariant, I **object** to zero new-test floor. **Propose**: Add a project-specific rule — "Core domain invariants (overlap prevention, time validation, idempotency) MUST have unit tests with ≥3 cases each (happy, conflict, edge)" — even under `workshop` scope. This is a targeted floor, not a full 80%.
- **Walking Skeleton (team-practices.md §22–33)**: Accept scope-dependent, but **propose** the first Unit for this project explicitly exercises: `GET /rooms → GET /rooms/:id/availability → POST /bookings → DELETE /bookings/:id` as the minimal integrated slice.
- **Code Style (team-practices.md §74–88)**: Accept deferral, but **propose** that once stack is chosen in Contract Design, the team immediately adds a `lint` and `format` script to `package.json` and enables them in CI before any code lands.

**NEUTRAL / DEFER:**
- Way of Working (trunk-based) — fine for workshop
- Deployment (staging on merge) — fine for v1
- Observability stack, CD platform, secrets management — resolve in later stages (Infrastructure Design, Deployment Pipeline)