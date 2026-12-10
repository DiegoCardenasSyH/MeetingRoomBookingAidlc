# Domain Design Questions — Meeting Room Booking System

> **Instructions**: Answer by editing the `[Answer]:` tags or discuss with the conductor.
> **Source**: Requirements (FR/NFR), User Stories (21 stories across 6 epics), Refined Mockups
> **Scope**: Logical building blocks (components) — code you write, not infrastructure

---

## 1. Component Decomposition — Core Domain

**Context**: The system has these functional areas from requirements/stories:
- Authentication & Authorization (FR1, NFR2.1, NFR2.2, Epic 1)
- Room Catalog Management (FR2, Epic 2)
- Availability Query (FR3.3, FR3.4, FR4, Epic 3)
- Booking Creation & Management (FR3, FR5, Epic 4, 5)
- Audit Logging (FR6, NFR2.4, Epic 5.3, 6)
- Configuration (Business Hours, Rate Limiting, US6.1, US6.2)

**Question A**: How should we decompose the core domain into components? Each entity must have exactly one owning component.

```
A. Single "BookingDomain" component — all entities (User, Room, Booking, AuditLog) in one component; simple for workshop scope
B. Two components: "AuthComponent" (User, Auth) + "BookingComponent" (Room, Booking, Availability, AuditLog) — separates identity from business logic
C. Four components: "AuthComponent" (User, Role, Token), "RoomComponent" (Room), "BookingComponent" (Booking, Availability), "AuditComponent" (AuditLog, Config) — high cohesion, clear boundaries
D. Five components: "AuthComponent", "RoomComponent", "AvailabilityComponent", "BookingComponent", "AuditComponent" — Availability separate from Booking for independent scaling
E. Custom — describe your decomposition
```

[Answer]: C. Four components: "AuthComponent" (User, Role, Token), "RoomComponent" (Room), "BookingComponent" (Booking, Availability), "AuditComponent" (AuditLog, Config) — high cohesion, clear boundaries

**Question B**: If you chose B, C, or D — where does the **overlap prevention logic** live? The DB exclusion constraint (FR3.5, P1) must be enforced somewhere.

```
A. In BookingComponent — owns Booking entity, enforces constraint on create
B. In AvailabilityComponent — owns the "available" calculation, checks before booking
C. In a shared "SchedulingKernel" component — both Booking and Availability depend on it
D. Database-level only (exclusion constraint) — components just call DB, no domain logic
E. Custom — describe
```

[Answer]: C. In a shared "SchedulingKernel" component — both Booking and Availability depend on it

---

## 2. Entity Ownership — Ambiguity Resolution

**Context**: Key entities from requirements: User, Room, Booking, AuditLog, BusinessHoursConfig, RateLimitConfig. Each must have exactly ONE owning component.

**Question A**: Who owns the **User** entity (employee ID, display name, role)?

```
A. AuthComponent — authentication, identity, roles
B. BookingComponent — users are "bookers", part of booking workflow
C. Shared kernel — both Auth and Booking need user reference
D. Custom — describe
```

[Answer]: A. AuthComponent — authentication, identity, roles

**Question B**: Who owns the **Room** entity (ID, name, capacity, location, status)?

```
A. RoomComponent — dedicated room catalog management
B. BookingComponent — rooms are booked, so booking owns them
C. AvailabilityComponent — availability queries need room details
D. Custom — describe
```

[Answer]: A. RoomComponent — dedicated room catalog management

**Question C**: Who owns the **Booking** entity (ID, room_id, user_id, start, end, status, idempotency_key)?

```
A. BookingComponent — core booking lifecycle (create, view, cancel)
B. AvailabilityComponent — bookings affect availability
C. Split: BookingComponent owns create/cancel, AvailabilityComponent owns "is this slot free?" queries
D. Custom — describe
```

[Answer]: A. BookingComponent — core booking lifecycle (create, view, cancel)

**Question D**: Who owns the **AuditLog** entity (ID, user_id, action, room_id, time_range, timestamp)?

```
A. AuditComponent — dedicated audit trail, separate concern
B. BookingComponent — bookings generate audit events
C. Each component logs its own events (distributed) — no central owner
D. Custom — describe
```

[Answer]: A. AuditComponent — dedicated audit trail, separate concern

---

## 3. Cross-Component Interactions

**Context**: Components will need to call each other. Define the interaction style (sync/async/event) and direction.

**Question A**: When **BookingComponent** creates a booking, it must check **availability**. How?

```
A. Sync call: BookingComponent → AvailabilityComponent.checkAvailability(roomId, start, end)
B. Sync call: BookingComponent → RoomComponent.getBookings(roomId, start, end) — does own check
C. Event: BookingComponent emits "BookingCreated", AvailabilityComponent updates read model async
D. DB constraint only: BookingComponent tries INSERT, DB exclusion constraint rejects overlap (no component call)
E. Custom — describe
```

[Answer]: B. Sync call: BookingComponent → RoomComponent.getBookings(roomId, start, end) — does own check

**Question B**: When **AvailabilityComponent** returns room availability, it needs **room details** (capacity, location). How?

```
A. Sync call: AvailabilityComponent → RoomComponent.getRooms()
B. AvailabilityComponent denormalizes room details (read model) — no sync call
C. AvailabilityComponent joins Room table directly (shared DB) — no component call
D. Custom — describe
```

[Answer]: A. Sync call: AvailabilityComponent → RoomComponent.getRooms()

**Question C**: **Audit logging** — when any component creates/cancels a booking, how is AuditLog populated?

```
A. Sync call: Component → AuditComponent.logEvent(...)
B. Event: Component emits "BookingCreated"/"BookingCancelled", AuditComponent consumes async
C. DB trigger: INSERT on Booking table triggers AuditLog insert (no component call)
D. Each component writes to AuditLog table directly (shared DB) — no component call
E. Custom — describe
```

[Answer]: A. Sync call: Component → AuditComponent.logEvent(...)

---

## 4. Configuration & Cross-Cutting Concerns

**Context**: Business hours (US6.1), rate limiting (US6.2), TLS (US6.3), parameterized queries (US6.4) are cross-cutting.

**Question A**: Where does **BusinessHoursConfig** live and who reads it?

```
A. ConfigComponent — owns config, all components read via sync call or cache
B. AvailabilityComponent — owns business hours (only it needs them for filtering)
C. BookingComponent — validates on create, so owns config
D. Each component reads from shared DB/config table directly — no component call
E. Custom — describe
```

[Answer]: A. ConfigComponent — owns config, all components read via sync call or cache

**Question B**: **Rate limiting** (NFR2.3, US6.2) — where is it enforced?

```
A. API Gateway / Middleware (infrastructure) — not a domain component
B. AuthComponent — checks rate limit on each request
C. BookingComponent — checks before processing booking requests
D. Dedicated RateLimitComponent — all components call it
E. Custom — describe
```

[Answer]: A. API Gateway / Middleware (infrastructure) — not a domain component

**Question C**: **Idempotency keys** (FR3.8, P3) — where is the check performed?

```
A. BookingComponent — owns booking creation, checks idempotency key
B. API Gateway / Middleware — deduplicates before reaching component
C. Shared IdempotencyComponent — BookingComponent calls it
D. Custom — describe
```

[Answer]: A. BookingComponent — owns booking creation, checks idempotency key

---

## 5. Data Consistency & Transactions

**Context**: Booking creation must be atomic with overlap prevention (FR3.5, FR3.8). Audit log must be consistent (FR6.1).

**Question A**: Booking creation + overlap check + audit log — single transaction or distributed?

```
A. Single DB transaction — Booking INSERT + AuditLog INSERT in same transaction (strong consistency)
B. Booking transaction + async AuditLog (eventual consistency) — Booking commits, AuditLog follows
C. Saga pattern — Booking creates, then AuditLog compensates if fails
D. Custom — describe
```

[Answer]: A. Single DB transaction — Booking INSERT + AuditLog INSERT in same transaction (strong consistency)

**Question B**: Idempotency key check + booking insert — how to prevent race conditions?

```
A. DB unique constraint on idempotency_key — INSERT fails if duplicate (simplest)
B. Application-level check: SELECT FOR UPDATE on idempotency_key, then INSERT
C. Optimistic locking: version on idempotency key
D. Custom — describe
```

[Answer]: A. DB unique constraint on idempotency_key — INSERT fails if duplicate (simplest)

---

## 6. Technology-Agnostic Decisions (Deferred to Later Stages)

**Context**: Per Domain Design scope, we do NOT decide tech stack, deployment topology, or NFR patterns here. But some decisions affect component boundaries.

**Question A**: Should components share a **database** or have **separate databases**?

```
A. Single shared database — simpler for workshop, components own tables, foreign keys across components
B. Separate databases per component — true loose coupling, but complex for workshop scope
C. Shared DB for now, document boundaries — migrate to separate DBs in future if needed
D. Custom — describe
```

[Answer]: A. Single shared database — simpler for workshop, components own tables, foreign keys across components

**Question B**: **Authentication** (JWT validation, role extraction) — where does it happen?

```
A. API Gateway / Middleware — validates JWT, extracts user_id/role, passes as headers to components
B. AuthComponent — each component calls AuthComponent.validateToken(token)
C. Each component validates JWT locally (shared secret/key) — no cross-component call
D. Custom — describe
```

[Answer]: B. AuthComponent — each component calls AuthComponent.validateToken(token)

---

## 7. Summary Confirmation

**Does this design plan look correct before I generate the component catalogue and ADRs?**

- Looks correct
- Request changes

[Answer]: A. Looks correct