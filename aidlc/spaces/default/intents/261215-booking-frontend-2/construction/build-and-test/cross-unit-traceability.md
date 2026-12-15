# Trazabilidad entre unidades — Build and Test

> Fuente: `aidlc engine sensor-traceability --stage build-and-test` (2026-12-15). Obra sin Unidades: la cobertura la porta la etapa code-generation (stage-level).

## Veredicto

**PASS** — `pass: true`, **0 elementos sin cubrir** (`uncovered: []`). Los 30 IDs upstream (23 FR + 7 NFR) están construidos y cada uno apunta a un archivo existente del workspace.

## Cobertura por ID

| ID | Construido por | Archivo objetivo |
|---|---|---|
| FR1.1 | code-generation | `repos/meeting-room-booking-view/src/screens/login/LoginPage.tsx` |
| FR1.2 | code-generation | `repos/meeting-room-booking-view/src/session/refresh.ts` |
| FR1.3 | code-generation | `repos/meeting-room-booking-view/src/components/guards.tsx` |
| FR2.1 | code-generation | `repos/meeting-room-booking-view/src/screens/rooms/CatalogPage.tsx` |
| FR2.2 | code-generation | `repos/meeting-room-booking-view/src/screens/rooms/RoomDetailPage.tsx` |
| FR3.1 | code-generation | `repos/meeting-room-booking-view/src/screens/availability/AvailabilityPage.tsx` |
| FR3.2 | code-generation | `repos/meeting-room-booking-view/src/screens/availability/AvailabilityPage.tsx` |
| FR4.1 | code-generation | `repos/meeting-room-booking-view/src/screens/booking/ConfirmBookingPage.tsx` |
| FR4.2 | code-generation | `repos/meeting-room-booking-view/src/lib/conflicts.ts` |
| FR4.3 | code-generation | `repos/meeting-room-booking-view/src/screens/booking/ConfirmBookingPage.tsx` |
| FR5.1 | code-generation | `repos/meeting-room-booking-view/src/screens/my-bookings/MyBookingsPage.tsx` |
| FR5.2 | code-generation | `repos/meeting-room-booking-view/src/screens/my-bookings/MyBookingsPage.tsx` |
| FR6.1 | code-generation | `repos/meeting-room-booking-view/src/screens/admin/rooms/RoomAdminPage.tsx` |
| FR6.2 | code-generation | `repos/meeting-room-booking-view/src/screens/admin/rooms/RoomAdminPage.tsx` |
| FR7.1 | code-generation | `repos/meeting-room-booking-view/src/screens/admin/bookings/AllBookingsPage.tsx` |
| FR7.2 | code-generation | `repos/meeting-room-booking-view/src/screens/admin/bookings/AllBookingsPage.tsx` |
| FR7.3 | code-generation | `repos/meeting-room-booking-view/src/screens/admin/bookings/AllBookingsPage.tsx` |
| FR8.1 | code-generation | `repos/meeting-room-booking-view/src/screens/admin/audit/AuditPage.tsx` |
| FR9.1 | code-generation | `repos/meeting-room-booking-view/src/screens/admin/config/BusinessHoursPage.tsx` |
| FR9.2 | code-generation | `repos/meeting-room-booking-view/src/screens/admin/config/HolidaysPage.tsx` |
| FR9.3 | code-generation | `repos/meeting-room-booking-view/src/screens/admin/config/RateLimitPage.tsx` |
| FR10.1 | code-generation | `repos/meeting-room-booking-view/src/api/client.ts` |
| FR10.2 | code-generation | `repos/meeting-room-booking-view/src/components/PageState.tsx` |
| NFR1.1 | code-generation | `repos/meeting-room-booking-view/src/styles/tokens.css` |
| NFR1.2 | code-generation | `repos/meeting-room-booking-view/src/styles/base.css` |
| NFR1.3 | code-generation | `repos/meeting-room-booking-view/scripts/capture.mjs` |
| NFR2.1 | code-generation | `repos/meeting-room-booking-view/nginx.conf` |
| NFR2.2 | code-generation | `repos/meeting-room-booking-view/package.json` |
| NFR3.1 | code-generation | `repos/meeting-room-booking-view/tests/smoke.test.tsx` |
| NFR3.2 | code-generation | `repos/meeting-room-booking-view/scripts/capture.mjs` |

## Elementos sin cubrir

Ninguno. No hay criterios marcados `N/A` traspasados entre unidades sin dueño (no hay unidades en esta obra).
