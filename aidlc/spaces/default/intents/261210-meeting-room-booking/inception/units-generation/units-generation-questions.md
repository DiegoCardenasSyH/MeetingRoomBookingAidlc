# Units Generation Questions — Meeting Room Booking System

> **Instructions**: Answer by editing the `[Answer]:` tags or discuss with the conductor.
> **Source**: Domain Design (7 components), User Stories (21 stories), Refined Mockups (14 screens), Requirements
> **Scope**: Group components into implementable Units of Work (UoW) with dependency DAG

---

## Context: Component Catalogue (from Domain Design)

| Component | Kind | Entities Owned | Key Responsibilities |
|-----------|------|----------------|---------------------|
| AuthComponent | service | User | Authentication, token validation, role extraction |
| RoomComponent | service | Room | Room catalog CRUD (admin), room queries (employee) |
| SchedulingKernel | library | — | Pure scheduling logic: overlap detection, availability calc, business hours |
| BookingComponent | service | Booking | Booking lifecycle: create, view, cancel, list |
| AvailabilityComponent | service | — | Read-optimized availability queries with room detail enrichment |
| AuditComponent | service | AuditLog | Immutable audit trail for booking events |
| ConfigComponent | service | BusinessHoursConfig, RateLimitConfig | Global configuration (admin writes, domain reads) |

---

## 1. Unit Boundary Strategy

**Question A**: How should we group the 7 components into Units of Work?

```
A. Single Unit "BookingSystem" — all components together (monolith); simplest for workshop scope
B. Two Units: "AuthUnit" (AuthComponent) + "BookingUnit" (Room, SchedulingKernel, Booking, Availability, Audit, Config) — separates auth from business logic
C. Three Units: "AuthUnit" (AuthComponent), "CoreBookingUnit" (Room, SchedulingKernel, Booking, Availability, Config), "AuditUnit" (AuditComponent) — audit separated for compliance
D. Four Units: "AuthUnit" (Auth), "RoomUnit" (Room), "BookingUnit" (SchedulingKernel, Booking, Availability, Config), "AuditUnit" (Audit) — each major domain separate
E. Five Units: "AuthUnit" (Auth), "RoomUnit" (Room), "SchedulingUnit" (SchedulingKernel), "BookingUnit" (Booking, Availability, Config), "AuditUnit" (Audit) — SchedulingKernel as shared library unit
F. Custom — describe your decomposition
```

[Answer]: E. Five Units: "AuthUnit" (Auth), "RoomUnit" (Room), "SchedulingUnit" (SchedulingKernel), "BookingUnit" (Booking, Availability, Config), "AuditUnit" (Audit) — SchedulingKernel as shared library unit

**Question B**: If you chose C, D, or E — should SchedulingKernel be a separate **library** unit or embedded in BookingUnit?

```
A. Separate "SchedulingUnit" (library kind) — both BookingUnit and AvailabilityUnit depend on it
B. Embedded in BookingUnit — BookingUnit and AvailabilityUnit both include SchedulingKernel code (duplicate or shared at build time)
C. Embedded in AvailabilityUnit — similar to B
D. Custom — describe
```

[Answer]: A. Separate "SchedulingUnit" (library kind) — both BookingUnit and AvailabilityUnit depend on it

---

## 2. Unit Granularity & Deployment Model

**Question A**: What is the target deployment model for this workshop scope?

```
A. Monolithic deployment — single deployable artifact (single Unit or all units deployed together)
B. Independent deployment — each Unit can be deployed separately (requires separate Units)
C. Hybrid — Auth and CoreBooking deployed together, Audit separate (for compliance isolation)
D. Custom — describe
```

[Answer]: A. Monolithic deployment — single deployable artifact (single Unit or all units deployed together)

**Question B**: For the walking skeleton (room availability → create booking → cancel booking), which components must be in the **first Unit**?

```
A. All of: SchedulingKernel, BookingComponent, AvailabilityComponent, RoomComponent (minimum for end-to-end)
B. Just BookingComponent + SchedulingKernel (mock Room/Availability)
C. BookingComponent + AvailabilityComponent + RoomComponent + SchedulingKernel (Auth separate, Config separate)
D. Custom — describe
```

[Answer]: B. Just BookingComponent + SchedulingKernel (mock Room/Availability)

---

## 3. Unit Kinds (Drives Construction Artifacts)

**Question**: Assign a `kind` to each proposed Unit. Options: `service` (deployed executable), `spec` (contract/schema), `ui` (frontend), `packaging` (build/dist), `library` (reusable code, no runtime).

```
Unit definitions will be filled after Question 1 is answered. For each Unit, specify:
- U1 (name): kind = [service|spec|ui|packaging|library]
- U2 (name): kind = [service|spec|ui|packaging|library]
...
```

[Answer]: U1 (Core Booking Flow): kind = service

---

## 4. Dependency DAG & Integration Points

**Question A**: What are the integration contracts between Units? (APIs, shared data, events)

```
A. REST APIs between service Units; shared DB for library Units; library Units consumed at build time
B. Async events for Audit (BookingUnit → AuditUnit); REST for others; shared DB for Config
C. All sync REST; shared DB for cross-Unit queries; no events
D. Custom — describe
```

[Answer]: A. REST APIs between service Units; shared DB for library Units; library Units consumed at build time

**Question B**: Parallel development — which Units can be built simultaneously (no dependency between them)?

```
A. AuthUnit and RoomUnit independent; BookingUnit depends on both; AuditUnit depends on BookingUnit
B. All Units independent except dependencies shown in DAG
C. Custom — describe
```

[Answer]: B. All Units independent except dependencies shown in DAG

---

## 5. Story-to-Unit Mapping (from User Stories)

**Context**: 21 stories across 6 epics. Each story must map to at least one Unit. Stories with only `library`, `spec`, or `packaging` Units need a `Reached through` answer.

| Epic | Stories | Likely Unit(s) |
|------|---------|----------------|
| 1. Auth | US1.1, US1.2, US1.3 | AuthUnit |
| 2. Rooms | US2.1–US2.5 | RoomUnit |
| 3. Availability | US3.1, US3.2 | AvailabilityUnit (+ RoomUnit) |
| 4. Booking | US4.1–US4.5 | BookingUnit (+ SchedulingKernel) |
| 5. Cancellation | US5.1–US5.3 | BookingUnit (+ AuditUnit for US5.3) |
| 6. Admin/Audit | US6.1–US6.4 | ConfigUnit (US6.1), AuditUnit (US6.3), AuthUnit (US6.2, US6.4) |

**Question**: Does this mapping look correct? Any story should map to a different Unit?

[Answer]: Yes

---

## 6. Summary Confirmation

**Does this decomposition plan look correct before I generate the Unit artifacts?**

- Looks correct
- Request changes

[Answer]: A. Looks correct