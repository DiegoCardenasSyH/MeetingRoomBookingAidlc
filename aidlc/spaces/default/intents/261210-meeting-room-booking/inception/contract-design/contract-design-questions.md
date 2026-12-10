# Contract Design Questions — Meeting Room Booking System

> **Stage**: Contract Design (Inception)
> **Scope**: Define formal contracts for all inter-unit boundaries and public/external APIs
> **Inputs**: Unit definitions, dependency DAG, component catalogue, requirements

---

## Context Summary

**Units (5)**: AuthUnit (U1), RoomUnit (U2), SchedulingUnit (U3), BookingUnit (U4), AuditUnit (U5)
**Deployment**: Monolithic — all units compile to single artifact, in-process calls
**Walking Skeleton**: U4 BookingUnit (with mocked U2 RoomUnit for skeleton demo)

**Integration Points (from Unit Dependency DAG)**:

| From → To | Mechanism | Current Contract Notes |
|-----------|-----------|------------------------|
| U4 → U1 | Sync call | `validateToken(token): {user_id, role} \| Error` — every protected endpoint |
| U4 → U2 | Sync call | `getRooms(): Room[]`, `getBookings(roomId, start, end): Booking[]` |
| U4 → U3 | Build-time link | Pure functions: `checkOverlap`, `computeAvailability`, `validateBusinessHours` |
| U4 → U5 | Sync call (same TX) | `logEvent(event): void` — `AuditEvent` types defined in U5 |
| U2 → U1 | Sync call | `validateToken(token)` — admin writes only |
| U5 → U1 | Sync call | `validateToken(token)` — admin audit queries only |

**Public/External API Surface** (from Unit deliverables + Requirements FR7):
- `POST /auth/login` — employee/admin login → JWT access + refresh tokens
- `POST /auth/refresh` — token refresh
- `GET /rooms` — list all active rooms (employee)
- `GET /rooms/{id}` — room details (employee)
- `POST /rooms` — create room (admin)
- `PUT /rooms/{id}` — update room (admin)
- `DELETE /rooms/{id}` — soft-delete/deactivate room (admin)
- `GET /rooms/availability?start=...&end=...` — availability query with room details
- `POST /bookings` — create booking (idempotent via Idempotency-Key header)
- `GET /bookings` — list my bookings (employee) / all bookings (admin)
- `GET /bookings/{id}` — booking detail (owner or admin)
- `DELETE /bookings/{id}` — cancel booking (owner before start, admin anytime)
- `PUT /config/business-hours` — configure business hours (admin)
- `GET /config/rate-limit` — view rate limit config (admin)
- `GET /audit` — paginated audit log (admin only)

---

## Questions

### Q1: Integration Mechanism for Inter-Unit Boundaries

The dependency DAG shows 6 inter-unit boundaries, all currently marked as synchronous in-process calls. For each, confirm or adjust the mechanism:

**A. U4 → U1 (Auth validation on every request)**
- Current: Sync in-process call `validateToken(token): {user_id, role} \| Error`
- [Answer]: Yes

**B. U4 → U2 (Room details + existing bookings for overlap check)**
- Current: Sync in-process calls `getRooms(): Room[]`, `getBookings(roomId, start, end): Booking[]`
- [Answer]: Yes

**C. U4 → U3 (Scheduling logic — overlap, availability, business hours)**
- Current: Build-time link (pure functions, no runtime call)
- [Answer]: Yes

**D. U4 → U5 (Audit logging in same transaction)**
- Current: Sync in-process call `logEvent(event): void` within same DB transaction
- [Answer]: Yes

**E. U2 → U1 (Admin token validation for room writes)**
- Current: Sync in-process call `validateToken(token)`
- [Answer]: Yes

**F. U5 → U1 (Admin token validation for audit queries)**
- Current: Sync in-process call `validateToken(token)`
- [Answer]: Yes

---

### Q2: Contract Ownership

For each contract boundary, which unit **owns** the specification (defines the interface, validates changes)?

| Boundary | Current Owner (from DAG) | Confirm / Adjust |
|----------|--------------------------|------------------|
| U4 → U1 | U1 (AuthUnit owns token validation interface) | [Answer]: Confirm |
| U4 → U2 | U2 (RoomUnit owns room query interface) | [Answer]: Confirm |
| U4 → U3 | U3 (SchedulingUnit owns pure function signatures) | [Answer]: Confirm |
| U4 → U5 | U5 (AuditUnit owns AuditEvent types + logEvent signature) | [Answer]: Confirm |
| U2 → U1 | U1 (AuthUnit) | [Answer]: Confirm |
| U5 → U1 | U1 (AuthUnit) | [Answer]: Confirm |

---

### Q3: Versioning & Breaking-Change Policy

Since this is a monolith with in-process calls, how should we handle contract evolution?

**A. Within the monolith (inter-unit):**
- [x] **Semantic versioning per unit** — each unit publishes its interface version; consumers pin versions
- [ ] **Single version (trunk-based)** — all units evolve together; breaking changes require coordinated refactor in same PR
- [ ] **Interface segregation + compatibility layer** — add new interfaces alongside old; deprecate over 2 releases
- [Answer]: Semantic versioning per unit

**B. For public/external API (if any consumer outside this repo):**
- [x] **URL versioning** (`/v1/`, `/v2/`) — explicit, visible
- [ ] **Header-based versioning** — cleaner URLs, implicit
- [ ] **No versioning (pilot only)** — accept breaking changes until v1.0
- [Answer]: URL versioning

---

### Q4: Error, Timeout & Retry Behaviour at Boundaries

**A. Synchronous call timeouts (inter-unit):**
- [x] **No explicit timeout** — rely on framework defaults (risk: cascade hangs)
- [ ] **Per-call timeout** — e.g., 500ms for auth validation, 1s for room queries, 2s for audit write
- [ ] **Global timeout budget** — e.g., 2s total for a request chain
- [Answer]: No explicit timeout

**B. Retry policy for transient failures:**
- [x] **No retries** — fail fast, let caller handle
- [ ] **Retry with backoff** — 3 retries, exponential backoff (100ms, 200ms, 400ms) + jitter
- [ ] **Only for specific errors** — retry on timeout/5xx, not on 4xx
- [Answer]: No retries

**C. Error response format (standardized across boundaries):**
- [x] **RFC 7807 Problem Details** — `{ type, title, status, detail, instance }`
- [ ] **Simple envelope** — `{ error: { code, message, details } }`
- [ ] **Domain-specific per boundary** — each contract defines its own
- [Answer]: RFC 7807 Problem Details

---

### Q5: Public/External API Contract Format

The system exposes REST endpoints. For the public API specification:

**A. Specification format:**
- [x] **OpenAPI 3.1 (YAML)** — single file per unit or single combined file
- [ ] **OpenAPI 3.1 split by tag** — one file, organized by tags
- [ ] **Postman collection** — for team sharing
- [Answer]: OpenAPI 3.1 (YAML)

**B. Authentication scheme in spec:**
- [x] **Bearer JWT** — `Authorization: Bearer <token>`
- [ ] **Session cookie** — for web clients
- [ ] **Both documented** — JWT for API, cookie for web
- [Answer]: Bearer JWT

**C. Rate limiting headers in responses:**
- [x] **Standard headers** — `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`
- [ ] **Custom headers** — `RateLimit-Limit`, etc.
- [ ] **Not in spec** — documented separately
- [Answer]: Standard headers

---

### Q6: AuditEvent Contract (U5 → U4)

The `AuditEvent` types are defined in U5 and imported by U4. Define the structure:

**A. Event types:**
- [ ] `BookingCreated` — `{ booking_id, room_id, user_id, start_time, end_time, idempotency_key }`
- [ ] `BookingCancelled` — `{ booking_id, room_id, user_id, start_time, end_time, cancelled_by, reason? }`
- [x] Both, plus future extensibility
- [Answer]: Both, plus future extensibility

**B. Event envelope:**
- [x] **Minimal** — just the payload above
- [ ] **With metadata** — `{ event_id, timestamp, event_type, payload, correlation_id? }`
- [Answer]: Minimal

---

### Q7: Open Questions from Prior Artifacts

**A. Requirements OQ1**: Exact business hours configuration (timezone, holidays) — to be configured at deploy
- Does the contract need to expose holiday calendar, or just daily schedule?
- [Answer]: The contract should expose both

**B. Requirements OQ3**: Database technology choice — deferred to Contract Design
- Does the contract depend on DB-specific features (e.g., PostgreSQL exclusion constraints for overlap)?
- [Answer]: No — the contract must not depend on DB-specific features

**C. Requirements NFR2.3**: Rate limiting: 10 req/min/user on booking endpoints
- Is this enforced at API gateway level or in-unit? Affects whether it appears in the contract.
- [Answer]: It appears in the contract regardless of enforcement point

---

### Q8: Additional Contract Boundaries

Are there any **additional boundaries** not captured above that need formal contracts?

- [ ] **External calendar integration** (Out of scope per CON2, but confirm)
- [ ] **Notification webhook** (Out of scope per CON9, but confirm)
- [ ] **Admin dashboard API** (separate from user API?)
- [x] **None — current list is complete**
- [Answer]: None — current list is complete

---

## Instructions for Answering

**Answering the way you chose earlier**: I'll edit the file. Say if you'd rather be guided through them here or chat.

Please fill in your answers by replacing `[Answer]:` with your response. Use the format:
```
[Answer]: Your response here
```

For multiple choice questions, you can write the letter(s) or the full text. For open questions, provide your decision.

---

## Consolidated Summary Confirmation

- Looks correct
- Request changes

[Answer]: Looks correct