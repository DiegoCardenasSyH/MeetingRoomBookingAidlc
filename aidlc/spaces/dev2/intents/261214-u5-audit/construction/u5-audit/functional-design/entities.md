# Entities — u5-audit (AuditUnit)

> **Unit**: U5 AuditUnit (`service`) — immutable audit trail of booking create/cancel events, admin-only query
> **Upstream**: `unit-of-work.md` (U5 AuditUnit definition and constraints), components.md (AuditComponent/AuditLog), contract-summary.md (Contract 4, public `/audit`), functional-design-questions.md (answered)

---

## Source of Truth

```yaml
entities:
  - name: AuditLog
    description: >
      One immutable row per successful booking state change (created or
      cancelled). Written by AuditComponent.logEvent inside the same database
      transaction as the booking operation; never updated or deleted.
    identifier: audit_id
    kind: entity
    attributes:
      - name: audit_id
        logical_type: UUID
        required: true
        unique: true
        generated: true
        description: Surrogate identifier assigned by the persistence layer at insert.
      - name: user_id
        logical_type: UUID (reference to User.employee_id)
        required: true
        unique: false
        description: >
          The acting user — the booking owner for BookingCreated, and for
          BookingCancelled the user whose cancellation action is recorded
          (owner or admin, see cancelled_by).
      - name: action
        logical_type: enum
        required: true
        unique: false
        allowed_values: [BookingCreated, BookingCancelled]
        description: Discriminates the two audited event kinds. Values are only ever added, never renamed or removed.
      - name: room_id
        logical_type: UUID (reference to Room.room_id)
        required: true
        unique: false
        description: Room the audited booking concerns.
      - name: start_time
        logical_type: timestamp (UTC)
        required: true
        unique: false
        description: Booking window start, copied from the booking being audited.
      - name: end_time
        logical_type: timestamp (UTC)
        required: true
        unique: false
        description: Booking window end, copied from the booking being audited (end-exclusive semantics).
      - name: idempotency_key
        logical_type: UUID (reference to Booking.idempotency_key)
        required: false
        unique: true
        description: >
          Present only on BookingCreated rows; correlates the audit entry with
          the idempotent booking creation. Null on BookingCancelled rows.
      - name: cancelled_by
        logical_type: UUID (reference to User.employee_id)
        required: false
        unique: false
        description: >
          Present only on BookingCancelled rows. The owner themself for a
          self-cancellation (equals user_id), or the admin user id for an
          admin override cancellation. Null on BookingCreated rows.
      - name: reason
        logical_type: text
        required: false
        unique: false
        description: >
          Optional free-text reason supplied on an admin override cancellation.
          Null on BookingCreated rows and on owner self-cancellations.
      - name: timestamp
        logical_type: timestamp (UTC)
        required: true
        unique: false
        generated: true
        description: >
          When the audited operation was committed. Assigned by the persistence
          layer inside the booking transaction; the audit envelope never carries it.
    entity_constraints:
      - Append-only: the application's database role has UPDATE and DELETE revoked on this table; rows are written only via INSERT inside the booking transaction.
      - Exactly one row per real booking state change; idempotent replays and rejected/conflicting booking attempts produce no row.
      - action = BookingCreated requires idempotency_key and forbids cancelled_by and reason.
      - action = BookingCancelled forbids idempotency_key; cancelled_by is required and reason is optional (admin override only).
      - start_time < end_time; both within the audited booking's window.
      - Retained indefinitely; no purge, archive, or retention job exists.
    relationships:
      - entity: User
        owned_by: AuthComponent
        cardinality: many-to-one
        direction: AuditLog.user_id → User.employee_id
        description: Each audit entry names the acting user.
      - entity: Room
        owned_by: RoomComponent
        cardinality: many-to-one
        direction: AuditLog.room_id → Room.room_id
        description: Each audit entry names the affected room.
      - entity: Booking
        owned_by: BookingComponent
        cardinality: logical correlation only (no stored foreign key)
        direction: AuditLog row ↔ Booking operation
        description: >
          Correlation is by room_id + start_time + end_time + user_id, plus
          idempotency_key for creations. No booking_id column exists in the
          confirmed field set; the log references the operation, not the row.
```

---

## Summary

u5-audit owns exactly one entity, **AuditLog** — the audit trail itself. It is a flat, append-only fact table: one row per successful booking creation or cancellation, carrying who acted (`user_id`, `cancelled_by`), what happened (`action`, with `reason` for admin overrides), where (`room_id`), and when (the booking's `start_time`/`end_time` window plus the commit `timestamp`). `idempotency_key` ties each `BookingCreated` row back to the booking creation that produced it. No aggregates, no child entities: the unit's behaviour lives entirely in rules and workflows, not in data structure. Everything except the three confirmed extras (`idempotency_key`, `cancelled_by`, `reason`) comes verbatim from the lead's component catalogue.
