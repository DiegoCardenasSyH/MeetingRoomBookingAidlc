# Team Allocation — Meeting Room Booking System

> **Stage**: Delivery Planning (Inception)
> **Scope**: Workshop (22 stages, splits into Units)
> **Team Formation**: SKIP — planning `aidlc-developer-agent` (AI) for all Bolts

---

## Program Board (Bolt → Mob Assignment)

Since team-formation was SKIPped for the workshop scope, all Bolts are planned for the `aidlc-developer-agent` (AI solo). The AI agent fills all three mob roles (driver, navigator, researcher) for each Bolt.

| Bolt | Primary Unit | Mob Assignment (AI) | Roles |
|------|--------------|---------------------|-------|
| **Bolt 1** | U4 BookingUnit (walking skeleton, mocked U2) | `aidlc-developer-agent` | Driver: `aidlc-developer-agent`<br>Navigator: `aidlc-developer-agent`<br>Researcher: `aidlc-developer-agent` |
| **Bolt 2** | U1 AuthUnit | `aidlc-developer-agent` | Driver: `aidlc-developer-agent`<br>Navigator: `aidlc-developer-agent`<br>Researcher: `aidlc-developer-agent` |
| **Bolt 3** | U2 RoomUnit | `aidlc-developer-agent` | Driver: `aidlc-developer-agent`<br>Navigator: `aidlc-developer-agent`<br>Researcher: `aidlc-developer-agent` |
| **Bolt 4** | U3 SchedulingUnit (library) | `aidlc-developer-agent` | Driver: `aidlc-developer-agent`<br>Navigator: `aidlc-developer-agent`<br>Researcher: `aidlc-developer-agent` |
| **Bolt 5** | U5 AuditUnit | `aidlc-developer-agent` | Driver: `aidlc-developer-agent`<br>Navigator: `aidlc-developer-agent`<br>Researcher: `aidlc-developer-agent` |

---

## Mob Composition Detail

### Bolt 1: Walking Skeleton — U4 BookingUnit
**Objective**: Deliver end-to-end booking flow with mocked room data

| Role | Agent | Focus |
|------|-------|-------|
| **Driver** | `aidlc-developer-agent` | Implements booking endpoints, integrates U3 SchedulingKernel, U5 AuditUnit, U1 AuthUnit; writes mocked RoomUnit calls |
| **Navigator** | `aidlc-developer-agent` | Reviews overlap prevention logic, idempotency implementation, transaction boundaries; ensures DB constraints align with U3 logic |
| **Researcher** | `aidlc-developer-agent` | Investigates DB exclusion constraint syntax (PostgreSQL tsrange), JWT validation patterns, idempotency key best practices |

**Key Deliverables**: Availability query, booking create/cancel, config endpoints, mocked room integration

---

### Bolt 2: U1 AuthUnit
**Objective**: Solid authentication foundation

| Role | Agent | Focus |
|------|-------|-------|
| **Driver** | `aidlc-developer-agent` | Implements login, token issuance, validation middleware, refresh rotation |
| **Navigator** | `aidlc-developer-agent` | Reviews JWT claims, expiry handling, role extraction, security headers |
| **Researcher** | `aidlc-developer-agent` | Investigates JWT library options, signing algorithms, refresh token rotation patterns, rate limiting integration |

**Key Deliverables**: Login endpoint, token validation middleware, refresh endpoint, admin role enforcement

---

### Bolt 3: U2 RoomUnit
**Objective**: Room catalog management

| Role | Agent | Focus |
|------|-------|-------|
| **Driver** | `aidlc-developer-agent` | Implements room CRUD (admin), queries (employee), seed script, soft-delete logic |
| **Navigator** | `aidlc-developer-agent` | Reviews booking conflict check on deactivate, seed data idempotency, API contracts |
| **Researcher** | `aidlc-developer-agent` | Investigates PostgreSQL soft-delete patterns, seed script best practices |

**Key Deliverables**: Admin CRUD endpoints, employee query endpoints, seed script, RoomComponent sync calls for U4

---

### Bolt 4: U3 SchedulingUnit (Library)
**Objective**: Pure scheduling logic with 100% test coverage

| Role | Agent | Focus |
|------|-------|-------|
| **Driver** | `aidlc-developer-agent` | Implements business hours validation, overlap detection, availability computation (TDD) |
| **Navigator** | `aidlc-developer-agent` | Reviews edge cases: timezone handling, adjacent bookings, holiday calendar, DST transitions |
| **Researcher** | `aidlc-developer-agent` | Investigates PostgreSQL tsrange operators, timezone libraries, holiday calendar algorithms |

**Key Deliverables**: `SchedulingKernelV1` library with pure functions, 100% unit test coverage

---

### Bolt 5: U5 AuditUnit
**Objective**: Immutable audit trail with transactional consistency

| Role | Agent | Focus |
|------|-------|-------|
| **Driver** | `aidlc-developer-agent` | Implements AuditLog entity, `logEvent` sync call, admin query endpoint with filters |
| **Navigator** | `aidlc-developer-agent` | Reviews transaction boundary (same TX as booking), append-only enforcement, pagination |
| **Researcher** | `aidlc-developer-agent` | Investigates audit log immutability patterns, correlation IDs, compliance requirements |

**Key Deliverables**: AuditLog entity, `logEvent` (same TX), admin paginated query with filters

---

## AI Agent Capability Notes

The `aidlc-developer-agent` is a senior developer agent responsible for:
- Code generation (reverse engineering, data modeling)
- Test writing (TDD for domain layer, test-after for adapters)
- Integration work (database, HTTP, external services)

**Limitations**: 
- Cannot delegate (no `Task` tool)
- No nested subagent invocations
- All three mob roles filled by same agent instance

**Strengths**:
- Consistent context across all Bolts
- Full knowledge of all prior decisions (components, contracts, units)
- No handoff overhead between Bolts

---

## If Team Formation Runs Later

If the team decides to run Team Formation (stage 1.5) for a future increment or to add human mob members, the Program Board would be updated with:

| Team Type | Composition | Interaction Mode |
|-----------|-------------|------------------|
| **Stream-Aligned** | 5-9 people (dev, test, ops, UX) | Owns full lifecycle |
| **Enabling** | Coaches for TDD, security, observability | Time-boxed engagement |
| **Platform** | Provides DB, auth, CI/CD as services | X-as-a-Service |

Until then, `aidlc-developer-agent` (AI) delivers all 5 Bolts serially.