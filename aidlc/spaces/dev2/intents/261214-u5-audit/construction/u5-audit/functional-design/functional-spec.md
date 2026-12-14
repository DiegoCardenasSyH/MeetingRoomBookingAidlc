# Functional Specification — u5-audit (AuditUnit)

> **Unit**: U5 AuditUnit (`service`) — immutable audit trail of booking create/cancel events, admin-only query
> **Stories implemented**: US5.3 (Cancellation Audit Logging) — AC5.3.1, AC5.3.2, AC5.3.3, AC5.3.4. The audit side of US5.2 (admin override record, AC5.2.3) is delivered here as data (cancelled_by, reason); that story's endpoint belongs to U4.
> **Source of truth for**: workflows and state machines. `entities.md` is the source of truth for data shape (its YAML block); `rules.md` for decision logic (its YAML block). The ER diagram and rules table below are derived views.

---

## Workflows

### WF1 — Record a booking creation (called by U4 BookingComponent, same transaction)

1. BookingComponent validates the request and decides to insert the booking (overlap, idempotency, and business-hours checks are U4's; this unit is not consulted).
2. BookingComponent calls `AuditComponent.logEvent({ eventType: 'BookingCreated', bookingId, roomId, userId, startTime, endTime, idempotencyKey })` while the booking transaction is open.
3. AuditComponent inserts one AuditLog row: `action = BookingCreated`, `user_id = userId`, `room_id`, `start_time`, `end_time`, `idempotency_key` set, `cancelled_by` and `reason` null, `timestamp` and `audit_id` assigned by the persistence layer.
4. The transaction commits: booking row and audit row commit together or not at all (BR1.1, BR1.3).
5. If the audit insert fails, the whole transaction rolls back and the booking operation fails to its caller — no booking exists without its audit entry (BR1.3).
6. An idempotent replay (same key, same payload) never reaches step 2 — U4 returns the existing booking without a state change, so no second audit row appears (BR1.6).

Unhappy paths: audit insert failure → transaction rollback (step 5). Rejected booking attempts (400/409) produce no call and no row (BR1.6).

### WF2 — Record a booking cancellation (called by U4 BookingComponent, same transaction)

1. BookingComponent authorizes the cancellation (owner before start, or admin anytime — U4's rules) and marks the booking cancelled in the open transaction.
2. BookingComponent calls `AuditComponent.logEvent({ eventType: 'BookingCancelled', bookingId, roomId, userId, startTime, endTime, cancelledBy, reason? })`.
3. AuditComponent inserts one AuditLog row: `action = BookingCancelled`, `user_id = the booking owner`, `cancelled_by = cancelledBy` (the owner themself for a self-cancellation, the admin's id for an override), `reason` set only when an admin supplied one, `idempotency_key` null (BR1.2, BR1.7).
4. The transaction commits; a failure in the audit insert rolls the cancellation back (BR1.3).

Unhappy paths: as WF1 step 5. A cancelled-already-started booking by an employee is rejected by U4 before any audit call; no row is written.

### WF3 — Admin queries the audit log (GET /audit, owned by u5-audit)

1. The request arrives with `Authorization: Bearer <JWT>`; the token is validated through the shared AuthUnit contract (Contract 6). Invalid/expired → 401 problem detail.
2. Role check: `role = admin` required. An employee token → 403 Forbidden problem detail (BR1.5, AC5.3.3).
3. Query parameters are read: optional `action` (BookingCreated | BookingCancelled), `userId`, `roomId`, `startDate`, `endDate`; `page` (default 1) and `pageSize` (default 50). Invalid `action` or non-numeric paging → 400 problem detail.
4. Filters combine additively (AND): every supplied filter must match; an absent filter removes no rows (BR2.2).
5. The query returns rows ordered by `timestamp` descending — newest first (BR2.1, Q5) — sliced to the requested page, with a pagination object (`page`, `pageSize`, `total`).
6. Each entry is returned as an AuditLogEntry: `auditId`, `userId`, `action`, `roomId`, `startTime`, `endTime`, `timestamp` — plus `cancelledBy` and `reason` when present, and `idempotencyKey` on creation entries.
7. An empty result (no matching rows) is a 200 with an empty `entries` array, not an error.

Unhappy paths: 401 (bad token), 403 (employee), 400 (invalid action value or paging parameters).

### WF4 — Integration test scenario (unit's Definition of Done)

1. Create a booking through the booking flow → exactly one BookingCreated audit row exists with matching room, user, time range and idempotency key.
2. Cancel it (owner) → exactly one BookingCancelled row with `cancelled_by` = the owner.
3. Create another booking; have an admin cancel it with a reason → the BookingCancelled row shows the admin's id in `cancelled_by` and the reason text.
4. Query GET /audit as admin → all three entries, newest first, paginated.
5. Query GET /audit as an employee → 403.

---

## State Machines

### AuditLog lifecycle

```
                insert (inside booking transaction)
  [no row] ──────────────────────────────────────► [committed row] ──── (terminal: never changes)
                     │                                              │
                     └── audit insert fails ──► [transaction rolled back: no row ever existed]
```

<!-- Text fallback: An audit row is created exactly once, at the moment its booking operation commits, and then never changes state again. A failed insert leaves no row behind because the booking transaction rolls back. There is no update, cancel, or delete transition — the row's only transition is from nothing to committed. -->

A committed audit row is terminal by design (BR1.4): there is no lifecycle after insertion. The entity's states are therefore only "not yet written" (inside the open transaction) and "committed".

### Booking↔audit pairing invariant

For every committed booking that has been created or cancelled, exactly one audit row exists per real state change, and both rows of one operation share the transaction boundary (BR1.1, BR1.2, BR1.3).

---

## Derived View — Entity Relationships

```mermaid
erDiagram
    AUDITLOG }o--|| USER : "user_id / cancelled_by"
    AUDITLOG }o--|| ROOM : "room_id"
    AUDITLOG ..o|| BOOKING : "logical correlation (room + time range + idempotency_key)"

    AUDITLOG {
        uuid audit_id PK
        uuid user_id FK
        enum action "BookingCreated | BookingCancelled"
        uuid room_id FK
        timestamp start_time
        timestamp end_time
        uuid idempotency_key "BookingCreated only"
        uuid cancelled_by "BookingCancelled only"
        text reason "optional, admin override only"
        timestamp timestamp
    }
```

<!-- Text fallback: AuditLog references User (user_id for the acting user, cancelled_by for the canceller) and Room (room_id). It correlates logically to Booking by room, time range and idempotency_key; no booking_id column is stored. All timestamps are UTC. -->

---

## Derived View — Rules Summary

| ID | Rule (short) | Category | Source |
|----|--------------|----------|--------|
| BR1.1 | One BookingCreated entry per successful creation, same transaction | policy | FR6.1, AC5.3.1 |
| BR1.2 | One BookingCancelled entry per successful cancellation, same transaction | policy | FR6.1, AC5.3.2 |
| BR1.3 | Audit write failure rolls the booking back | constraint | NFR2.4, Contract 4 |
| BR1.4 | Audit rows immutable (no UPDATE/DELETE, DB-level) | constraint | unit constraint, Q3 |
| BR1.5 | Admin-only audit read | authorization | FR6.3, AC5.3.3 |
| BR1.6 | Only real state changes log; replays and rejections log nothing | policy | Q4 |
| BR1.7 | Cancellations attribute the canceller; admin override may add reason | policy | FR5.4, AC5.2.3 |
| BR1.8 | Indefinite retention | policy | Q3 |
| BR2.1 | GET /audit: newest first, paginated (default 50) | constraint | AC5.3.4 |
| BR2.2 | GET /audit filters optional, AND-combined | constraint | public API contract, FR6.2 |

Full statements, triggers and violation behaviour: `rules.md`.

---

## Integration Points

- **Consumed from U1 (AuthUnit)**: `AuthServiceV1.validateToken` on GET /audit (Contract 6) — admin role required.
- **Consumed by U4 (BookingUnit)**: `AuditServiceV1.logEvent` (Contract 4) — called synchronously inside the booking transaction for both event types; failure rolls the booking back (BR1.3).
- **Public API**: `GET /audit` (page, pageSize, action, userId, roomId, startDate, endDate) per Contract 7 — RFC 7807 problem details, admin-only.
- **Storage**: PostgreSQL, same database as the rest of the monolith; the app's DB role holds INSERT-only privilege on the audit table (BR1.4).
