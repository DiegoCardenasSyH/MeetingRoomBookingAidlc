# Reverse Engineering Timestamp

## Run Record

- Date: 2026-12-15T11:32:43Z
- Commit: f6da903b4c53edd9a40996b18c0831590b0ff0da

## Scope of Analysis

```yaml
scope_version: 1
kind: full
intent: booking-frontend
fingerprint: 5475decfbe017c9a8cf24b073d59e6206230afad
analyzed:
  paths:
    - ./
  components:
    - '@mrbooking/scheduling (SchedulingKernel)'
    - AuthUnit (u1-auth)
    - RoomUnit (u2-room)
    - BookingUnit (u4-booking)
    - AvailabilityComponent
    - ConfigComponent
    - AuditUnit (u5-audit)
    - HTTP adapter (Fastify)
    - Persistence adapter (PostgreSQL)
    - Observability adapter
    - Database schema & migrations
    - Deployment stack (Docker Compose)
shallow:
  paths:
    - apps/api/tests/ (suites leídas a granularidad de directorio, con ficheros representativos leídos en profundidad: tests/unit/api/bookingsApi.test.ts, tests/unit/helpers/serviceStack.ts, tests/integration/helpers/db.ts, tests/fixtures/bookings.ts, test/audit/helpers.ts)
    - apps/api/test/audit/audit.*.test.ts (cuerpos de aserciones no leídos línea a línea)
    - packages/scheduling/src/scheduling/*.test.ts (inventario leído; cuerpos no leídos línea a línea)
    - package-lock.json (solo metadatos de cabecera; cuerpo no leído)
```
