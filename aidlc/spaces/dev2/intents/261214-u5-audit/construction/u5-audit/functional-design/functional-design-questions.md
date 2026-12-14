# Functional Design Questions — u5-audit (AuditUnit)

> **Unit**: U5 AuditUnit (`u5-audit`) — immutable audit trail for booking create/cancel events, admin-only query
> **Source**: unit-of-work.md, components.md, contract-summary.md (Contract 4 + public `/audit`), requirements.md (FR6.x, NFR2.4), stories.md (US5.3 → AC5.3.1–AC5.3.4)
> **Mode**: I'll edit the file

---

## Q1. [Architecture] What happens when the audit write itself fails?

Context: the lead's contract (Contract 4) says the audit entry is written inside the same database transaction as the booking create/cancel, and a failed audit write rolls the booking operation back — a booking can never exist without its audit entry. That is the strongest compliance stance but couples booking availability to audit writability.

Which behaviour should u5-audit implement?

- A. Confirm the contract: audit write failure rolls back the booking create/cancel (strongest compliance; booking and audit entry always consistent)
- B. Audit write failure is tolerated: the booking still succeeds, the failure is recorded for a background repair loop that fills the gap later (availability over completeness)
- C. Audit write failure fails the booking operation, but the audit entry is retried from a queue once the failure is resolved (booking delayed, never lost)
- X. Other (please specify)

[Answer]: A. Confirm the contract: audit write failure rolls back the booking create/cancel (strongest compliance; booking and audit entry always consistent)

---

## Q2. [Data model] Which extra fields should the AuditLog carry?

Context: the lead's component catalogue lists AuditLog as: audit_id, user_id, action, room_id, start_time, end_time, timestamp. Two upstream artifacts ask for more: the audit contract persists `idempotencyKey` on BookingCreated for correlation, and the admin override cancellation story (AC5.2.3) wants the admin's user ID recorded plus an optional cancellation reason.

Which fields should AuditLog carry beyond the catalogue?

- A. All three extras: idempotency_key, cancelled_by (admin who cancelled), reason (optional)
- B. idempotency_key and cancelled_by only (no reason field)
- C. Keep only the catalogue fields; drop the extras (idempotency correlation and admin attribution are not recorded)
- X. Other (please specify)

[Answer]: A. All three extras: idempotency_key, cancelled_by (admin who cancelled), reason (optional)

---

## Q3. [Compliance] How is append-only enforced, and how long is the log kept?

Context: "Immutable, append-only" is a unit constraint, but it needs an enforcement point, and retention is not pinned anywhere (booking history is retained indefinitely per NFR4.1; the audit log says nothing).

- A. Database-level enforcement (UPDATE/DELETE revoked from the application's DB role; rows can only be INSERTed) and retained indefinitely
- B. Application-level only (no update/delete code paths; DB role still technically able) and retained indefinitely
- C. Database-level enforcement plus a defined retention window (say how long)
- X. Other (please specify)

[Answer]: A. Database-level enforcement (UPDATE/DELETE revoked from the application's DB role; rows can only be INSERTed) and retained indefinitely

---

## Q4. [Behaviour] Which booking outcomes produce audit rows?

Context: FR6.1 logs every successful booking create and cancel. Two corners are open: an idempotent replay of POST /bookings (same key, same payload) returns the existing booking without changing state — logging it would put two BookingCreated rows against one real operation; and failed/conflicting attempts (409) currently change nothing and log nothing.

- A. One audit row per real state change: idempotent replays log nothing, failed/conflicting attempts log nothing (log mirrors what happened)
- B. Also log rejected booking attempts as a distinct action (e.g. BookingRejected) for a fuller compliance trail
- C. Also log idempotent replays as a distinct action
- X. Other (please specify)

[Answer]: A. One audit row per real state change: idempotent replays log nothing, failed/conflicting attempts log nothing (log mirrors what happened)

---

## Q5. [API] How should GET /audit be ordered?

Context: the lead's public API pins the filters (action, userId, roomId, startDate, endDate) and pagination (default 50/page) but not the sort order.

- A. Newest first (timestamp descending) — typical for admin triage
- B. Oldest first (chronological reading order)
- X. Other (please specify)

[Answer]: A. Newest first (timestamp descending) — typical for admin triage

---

## Consolidated Summary Confirmation

- Q1: the audit entry is written in the same transaction as the booking create/cancel; a failed audit write rolls the booking back — no booking can exist without its audit entry
- Q2: AuditLog carries three extras beyond the lead's catalogue: idempotency_key, cancelled_by (admin who cancelled), reason (optional)
- Q3: append-only enforced at the database level (UPDATE/DELETE revoked from the application's DB role); the log is retained indefinitely
- Q4: one audit row per real state change — idempotent replays log nothing, failed/conflicting attempts log nothing
- Q5: GET /audit returns newest first (timestamp descending)

- Looks correct
- Request changes

[Answer]: Looks correct
