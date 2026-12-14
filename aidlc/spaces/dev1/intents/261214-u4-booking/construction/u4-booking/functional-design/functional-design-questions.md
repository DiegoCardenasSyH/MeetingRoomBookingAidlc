# Functional Design Questions — u4-booking (BookingUnit)

> **Unit**: u4-booking (U4 BookingUnit, `service`) — core booking flow: availability queries, booking create/cancel/list, business-hours & rate-limit configuration.
> **Mode**: I'll edit the file
> **Depth**: Standard · **Test strategy**: Minimal

## What your documents already answer

These are settled by the approved upstream artifacts; no need to re-answer:

- **Endpoints & shapes** — full OpenAPI 3.1 spec in `contract-summary.md` (Contract 7): availability query, booking create/list/detail/cancel, config endpoints, RFC 7807 errors, `Idempotency-Key` header.
- **Overlap prevention** — two lines of defense: `SchedulingKernel.checkOverlap` before insert (pure, data passed in) + PostgreSQL exclusion constraint on `(room_id, tsrange)` as backstop (FR3.5, FR3.6 end-exclusive adjacency).
- **Idempotency** — unique constraint on `idempotency_key`; same key + same payload returns the original booking (200), same key + different payload → 409 (AC4.1.3, AC4.1.4).
- **Audit** — `AuditServiceV1.logEvent` called in the same DB transaction as create/cancel; failure rolls the booking back (Contract 4).
- **Authorization** — owner or admin to view/cancel; admin sees all bookings; employees only their own (FR4, FR5, NFR2.2).
- **Cancellations** — owner may cancel until the meeting starts; admin anytime, including in-progress (AC5.1.2, AC5.2.2); cancelled slots immediately available (FR5.3).
- **Business hours** — default Mon–Fri 08:00–18:00, global config (not per-room), admin updates via `PUT /config/business-hours` (US6.1); SchedulingKernel validates with config passed as a parameter.
- **Walking skeleton sequencing** — Phase 1 mocks RoomUnit (in-memory room data, stub availability); Phase 2 replaces mocks with real RoomUnit calls (unit-of-work.md U4 implementation order).
- **Alternative suggestions** — on 409, response includes up to 3 nearest available slots for the same room, and may include other rooms at the same time (AC4.5.1, AC4.5.2).
- **Rate limiting** — ConfigComponent (this unit) stores/serves rate-limit config; enforcement happens at the API gateway / auth middleware, not here (US6.2).

## Questions

### Q1: Booking status lifecycle — does a past booking need its own status?

A booking is `confirmed` or `cancelled`. When a confirmed booking's end time passes, does anything change?

- A. Keep two statuses (`confirmed`, `cancelled`) — a past booking is just a confirmed booking whose end time is in the past; no background job. (Simplest; queries filter by time.)
- B. Add a `completed` status set lazily — computed on read when end time has passed, never written by a job.
- C. Add a scheduled job that transitions past bookings to `completed` in the DB.

[Answer]: A. Keep two statuses (`confirmed`, `cancelled`) — a past booking is just a confirmed booking whose end time is in the past; no background job. (Simplest; queries filter by time.)

### Q2: Availability query when the requested range crosses the business-hours edge

AC3.1.2 says a range outside business hours gets HTTP 400; AC3.1.3 says a range spanning the edge (17:30–18:30) gets results "for the in-hours portion". These point in different directions — which governs?

- A. HTTP 400 only when the range is entirely outside business hours (or on a non-business day); a range partially overlapping business hours is computed for the in-hours portion and marked accordingly. (Follows AC3.1.3.)
- B. HTTP 400 whenever any part of the range falls outside business hours. (Strict reading of AC3.1.2.)
- C. Never 400 for hours — silently clamp the range to business hours and return results.

[Answer]: A. HTTP 400 only when the range is entirely outside business hours (or on a non-business day); a range partially overlapping business hours is computed for the in-hours portion and marked accordingly. (Follows AC3.1.3.)

### Q3: What exactly goes in the 409 `suggestions` for alternative slots?

AC4.5.1 gives up to 3 nearest same-room slots; AC4.5.2 says other rooms at the same time "may" be included. What should `POST /bookings` return on 409?

- A. Same room only — up to 3 nearest free slots for the requested room. (Smallest scope.)
- B. Up to 3 same-room slots plus up to 3 other rooms available at the original time, in one `suggestions` list.
- C. Same-room slots first; other rooms only when the same room has no free slot that day.

[Answer]: A. Same room only — up to 3 nearest free slots for the requested room. (Smallest scope.)

### Q4: Cancellation reason — accept one on DELETE?

The audit event for admin cancellation carries an optional `reason` (AC5.2.3, Contract 4). Should the cancel endpoint accept one?

- A. No reason field — `DELETE /bookings/{id}` takes no body; the audit event logs who cancelled, without a reason.
- B. Optional `reason` in the DELETE body for anyone cancelling; stored and forwarded to the audit event.
- C. Optional `reason` for admins only; employees cancel without one.

[Answer]: B. Optional `reason` in the DELETE body for anyone cancelling; stored and forwarded to the audit event.

### Q5: Pagination parameter naming — `pageSize` or `limit`?

The OpenAPI contract uses `page` + `pageSize`; story AC4.3.3 says `?page=2&limit=10`. Which does the API accept?

- A. `page` + `pageSize` (follows the approved OpenAPI contract; the story's `limit` wording is updated in this design).
- B. `page` + `limit` (follows the story; the contract is corrected here).
- C. Accept both, `pageSize` wins when both are sent.

[Answer]: A. `page` + `pageSize` (follows the approved OpenAPI contract; the story's `limit` wording is updated in this design).

### Q6: Holiday calendar — in or out for this unit?

The contract summary defines `/config/business-hours/holidays` endpoints (admin CRUD + read), but the requirements never mention holidays and left configuration details open (OQ1). Should u4-booking include the holiday calendar?

- A. Yes — include holiday calendar endpoints and respect holidays in business-hours validation, as the contract specifies.
- B. No — v1 validates business hours by day-of-week and time only; holidays are deferred (the contract's holiday endpoints are dropped for this release).

[Answer]: A. Yes — include holiday calendar endpoints and respect holidays in business-hours validation, as the contract specifies.

### Q7: Idempotency key retention — how long is a key unique?

The unique constraint on `idempotency_key` makes creation idempotent. How long must a replayed key still return the original booking?

- A. Forever — keys are unique for the life of the system; a replayed key always returns the original booking (or 409 if the payload differs).
- B. Keys kept for 24 hours; a job clears older keys, after which a replay creates a new booking.
- C. Keys kept for 7 days; same cleanup approach as B, longer window.

[Answer]: A. Forever — keys are unique for the life of the system; a replayed key always returns the original booking (or 409 if the payload differs).

## Consolidated Summary Confirmation

- Looks correct
- Request changes

[Answer]: Looks correct
