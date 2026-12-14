# Business Rules — u5-audit (AuditUnit)

> **Unit**: U5 AuditUnit (`service`)
> **Upstream**: requirements.md (FR6.1–FR6.3, FR5.4, NFR2.2, NFR2.4), stories.md (US5.3, US5.2), contract-summary.md (Contract 4), functional-design-questions.md (Q1–Q5 answered)

---

## Source of Truth

```yaml
rules:
  - id: BR1.1
    statement: Every successful booking creation produces exactly one BookingCreated audit entry.
    category: policy
    applies_to: AuditLog, booking creation flow
    trigger: BookingComponent commits a new booking
    logic: IF a booking insert commits THEN exactly one AuditLog row with action = BookingCreated is inserted in the same transaction, carrying user_id, room_id, start_time, end_time and the creation's idempotency_key.
    violation_behaviour: A committed booking without its audit entry must be impossible — the insert of either row failing rolls back the whole transaction.
    source: FR6.1, AC5.3.1

  - id: BR1.2
    statement: Every successful booking cancellation produces exactly one BookingCancelled audit entry.
    category: policy
    applies_to: AuditLog, booking cancellation flow
    trigger: BookingComponent commits a cancellation (owner or admin override)
    logic: IF a booking cancellation commits THEN exactly one AuditLog row with action = BookingCancelled is inserted in the same transaction, carrying the booking's user_id, room_id, start_time, end_time, the canceller in cancelled_by, and the optional admin reason.
    violation_behaviour: A committed cancellation without its audit entry must be impossible — same-transaction rollback.
    source: FR6.1, AC5.3.2

  - id: BR1.3
    statement: The audit write shares the booking's database transaction; an audit write failure rolls the booking operation back.
    category: constraint
    applies_to: AuditComponent.logEvent, booking create/cancel
    trigger: AuditComponent.logEvent raises any error inside the booking transaction
    logic: IF the audit insert fails THEN the entire booking transaction (booking row and audit row) is rolled back and the operation fails to the caller; a booking can never exist without its audit entry.
    violation_behaviour: Silent partial commits are forbidden; the failure surfaces as the booking operation's error.
    source: NFR2.4, Contract 4 (strong consistency); confirmed Q1=A

  - id: BR1.4
    statement: Audit rows are immutable — no UPDATE and no DELETE ever succeeds against the audit table.
    category: constraint
    applies_to: AuditLog storage
    trigger: Any attempt to modify or remove an audit row
    logic: IF an UPDATE or DELETE targets AuditLog THEN the database rejects it (the application's DB role holds no such privilege); corrections are forward-only (new rows), never rewrites.
    violation_behaviour: The attempt fails at the database; the application carries no update/delete code path for audit rows.
    source: Unit constraint "immutable, append-only"; confirmed Q3=A

  - id: BR1.5
    statement: Only admins may read the audit log.
    category: authorization
    applies_to: GET /audit
    trigger: Any audit query request
    logic: IF the caller's validated token has role = employee THEN the query is rejected with HTTP 403; only role = admin reaches the log.
    violation_behaviour: HTTP 403 Forbidden (RFC 7807 problem detail).
    source: FR6.3, AC5.3.3, NFR2.2

  - id: BR1.6
    statement: One audit row per real state change — idempotent replays and rejected or conflicting booking attempts log nothing.
    category: policy
    applies_to: booking create/cancel flows
    trigger: Idempotent replay of POST /bookings (same Idempotency-Key, same payload), or a booking attempt rejected with 409/400
    logic: IF the operation does not change booking state (replay returns the existing booking, or the attempt is rejected) THEN no AuditLog row is written; the log mirrors what happened, not what was attempted.
    violation_behaviour: None at runtime — this is a design boundary on what logEvent is called for.
    source: Confirmed Q4=A (design decision, no upstream FR)

  - id: BR1.7
    statement: A cancellation entry attributes the canceller — the owner for a self-cancellation, the admin (with optional reason) for an override.
    category: policy
    applies_to: AuditLog.cancelled_by, AuditLog.reason
    trigger: Booking cancellation commits
    logic: IF the owner cancels their own booking THEN cancelled_by = user_id and reason is null; ELSE IF an admin cancels any booking THEN cancelled_by = the admin's user id, and reason records the admin's optional free-text justification.
    violation_behaviour: A BookingCancelled row without cancelled_by is invalid and cannot commit.
    source: FR5.4, AC5.2.3 (admin override record); confirmed Q2=A

  - id: BR1.8
    statement: Audit entries are retained indefinitely.
    category: policy
    applies_to: AuditLog retention
    trigger: Time passing (no purge job exists)
    logic: IF a row exists in AuditLog THEN it stays; no retention window, archive, or deletion job is defined for this release.
    violation_behaviour: None — there is no expiry path.
    source: Confirmed Q3=A (design decision, no upstream FR)

  - id: BR2.1
    statement: GET /audit returns paginated results, newest first.
    category: constraint
    applies_to: GET /audit
    trigger: Admin audit query
    logic: IF an admin queries GET /audit THEN results are ordered by timestamp descending (newest first), page and pageSize query parameters slice the result (default page 1, default pageSize 50), and the response carries a pagination object (page, pageSize, total).
    violation_behaviour: Invalid page/pageSize values are rejected with HTTP 400.
    source: AC5.3.4, public API contract (/audit); confirmed Q5=A

  - id: BR2.2
    statement: GET /audit filters are optional and combine additively (AND).
    category: constraint
    applies_to: GET /audit
    trigger: Admin audit query with any of action, userId, roomId, startDate, endDate
    logic: IF one or more filters are supplied THEN only rows matching all supplied filters are returned (action must equal the filter value; userId/roomId must match; startDate/endDate bound the entry timestamp by date); an absent filter removes no rows.
    violation_behaviour: An invalid action value is rejected with HTTP 400.
    source: Public API contract (/audit query parameters), FR6.2
```

---

## Rules Summary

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
