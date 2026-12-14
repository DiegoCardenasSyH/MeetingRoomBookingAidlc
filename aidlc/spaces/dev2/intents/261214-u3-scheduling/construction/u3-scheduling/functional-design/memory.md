<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs.

## Interpretations
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->
2026-12-13T23:00:00Z — SchedulingKernel is a pure library component (kind: library) that owns no persistent entities. All data (room IDs, time ranges, existing bookings, business hours config) is passed as parameters. Persistent entities (Room, Booking, User, AuditLog) are owned by RoomComponent, BookingComponent, AuthComponent, and AuditComponent respectively.
2026-12-13T23:00:00Z — Business hours default is Mon-Fri 08:00–18:00 (R-02), configurable later. End-exclusive semantics: 17:59–18:00 valid, 18:00–18:01 invalid.

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->
2026-12-13T23:00:00Z — Application-level overlap check via SchedulingKernel with DB exclusion constraint as backstop, rather than relying solely on the DB constraint. Provides earlier conflict detection and better error messages.
2026-12-13T23:00:00Z — Suggest up to 3 nearest available alternatives for unavailable rooms (US4.5), rather than boolean-only availability. Adds UX value at minimal logic cost.

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->
2026-12-13T23:00:00Z — Multi-day/midnight booking policy not yet defined; Q11(a) leaves this as "reject or define policy" to be decided at deployment configuration time.
2026-12-13T23:00:00Z — Min/max booking duration limits not yet specified; Q11(b) leaves actual values to be configured later.
