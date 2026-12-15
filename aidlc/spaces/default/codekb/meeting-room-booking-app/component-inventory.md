# Component Inventory — meeting-room-booking-app

> Lista completa de componentes con responsabilidades y dependencias. Los encabezados H3 de este archivo son los nombres canónicos referenciados por el bloque `## Scope of Analysis`. Escaneo del 2026-12-15.

## Vista general

| Componente | Paquete/tipo | Propósito |
|---|---|---|
| @mrbooking/scheduling (SchedulingKernel) | `packages/scheduling` — librería | Lógica pura de scheduling (overlap, disponibilidad, horario laboral). |
| AuthUnit (u1-auth) | `apps/api` — dominio + rutas | Identidad, tokens, bloqueo de cuentas. |
| RoomUnit (u2-room) | `apps/api` — dominio + rutas | Catálogo de salas con borrado lógico. |
| BookingUnit (u4-booking) | `apps/api` — dominio + rutas | Ciclo de vida de reservas idempotente. |
| AvailabilityComponent | `apps/api` — servicio + ruta | Disponibilidad agregada por sala con fan-out acotado. |
| ConfigComponent | `apps/api` — servicio + rutas | Configuración global (horario, festivos, rate limit) con caché TTL. |
| AuditUnit (u5-audit) | `apps/api/src/audit` — módulo | Pista de auditoría inmutable de reservas. |
| HTTP adapter (Fastify) | `apps/api/src/adapters/http` + `app.ts` | Rutas, validación Zod, middleware, errores RFC 7807. |
| Persistence adapter (PostgreSQL) | `apps/api/src/adapters/db` + `pool.ts` | Repositorios pg parametrizados y transacciones. |
| Observability adapter | `apps/api/src/adapters/observability` | pino con redacción, métricas prom-client, hooks onResponse. |
| Database schema & migrations | `apps/api/migrations`, `apps/api/src/db` | Esquema PostgreSQL, runner de migraciones, seed, roles. |
| Deployment stack (Docker Compose) | `docker-compose.yaml`, `apps/api/Dockerfile` | Stack local: db + migrate + seed + api; imagen multi-stage. |

### @mrbooking/scheduling (SchedulingKernel)

- **Responsabilidad**: funciones puras `validateBusinessHours`, `checkOverlap`, `computeAvailability`, `filterBookingsForWindow` (exportadas como `SchedulingKernelV1`), tipos `Booking`/`Conflict`/`RoomAvailability`/`TimeSlot` y el envelope `Result<T, KernelError>` con razones cerradas; cero I/O, cero dependencias de runtime, nunca lanza.
- **Dependencias**: ninguna externa; consumida por BookingUnit y AvailabilityComponent vía enlace de build (`dist/` + `types`).

### AuthUnit (u1-auth)

- **Responsabilidad**: login (`login`), rotación de refresh tokens (`TokenStore.rotate`, transaccional), validación de tokens (`validateToken` con caché LRU y firma siempre verificada), hashing bcrypt y gate de bloqueo; emite métricas vía `AuthMetricsHooks`.
- **Archivos**: `domain/services/{AuthService,TokenService,TokenStore,CredentialService,LruValidationCache}.ts`; rutas `adapters/http/routes/auth.ts`; esquemas `authSchemas.ts`.
- **Dependencias**: `UserRepository`, `RefreshTokenRepository` (puertos) → `PgUserRepository`, `PgRefreshTokenRepository`; `jose`, `@node-rs/bcrypt`; consumido por todos los módulos vía `AuthServiceV1`.

### RoomUnit (u2-room)

- **Responsabilidad**: validar y persistir salas (BR2.7), unicidad de nombre activo (BR2.3/BR2.6, índice único parcial), desactivación bloqueada por reservas no terminadas (BR2.4), expone `RoomServiceV1` (`getRooms`, `getBookings`) y el catálogo paginado.
- **Archivos**: `domain/services/RoomService.ts`; rutas `routes/rooms.ts` + `schemas/rooms.ts`; métricas de conflicto en `RoomMetrics`.
- **Dependencias**: `RoomRepository` → `PgRoomRepository` (lee también la tabla compartida `bookings`); `AuthServiceV1` para el middleware.

### BookingUnit (u4-booking)

- **Responsabilidad**: creación idempotente de reservas (replay 200 / conflicto 409), validación de rango y horario laboral (con porciones in-hours para rangos que cruzan días), comprobación de solapamiento, cancelación con reglas de propietario/rol y motivo inmutable, listado y detalle con alcance por rol; escritura de reserva + auditoría en una transacción (BR4.1).
- **Archivos**: `domain/services/{BookingService,timeout,businessHoursPortion}.ts`; rutas `routes/bookings.ts` + `schemas/bookingSchemas.ts`; `middleware/{bookingAuth,bookingRateLimit}.ts`; `BookingMetrics`.
- **Dependencias**: `BookingRepository` → `PgBookingRepository`; `RoomServiceV1` (Contract 2); `SchedulingKernelV1` (Contract 3); `AuditServiceV1` (Contract 4); `ConfigService`; `AuthServiceV1`.

### AvailabilityComponent

- **Responsabilidad**: responder disponibilidad por sala activa para un rango UTC: reduce a porciones in-hours (festivos incluidos), fan-out de `getBookings` con concurrencia 10 y presupuesto agregado de 2 s (503 sin respuesta parcial), fusiona las respuestas del kernel con los detalles de la sala (BR3.1) y recorta porciones pasadas.
- **Archivos**: `domain/services/AvailabilityService.ts`; ruta `routes/availability.ts`.
- **Dependencias**: `RoomServiceV1`; `SchedulingKernelV1`; `ConfigService`; `AuthServiceV1`.

### ConfigComponent

- **Responsabilidad**: mantener los singletons de horario laboral, calendario de festivos y rate-limit; caché snapshot de 60 s con invalidación explícita en cada escritura admin; validación de zona IANA, `HH:MM` con `end > start` y límites enteros.
- **Archivos**: `domain/services/ConfigService.ts`; rutas `routes/config.ts` + `schemas/configSchemas.ts`.
- **Dependencias**: `ConfigRepository` → `PgConfigRepository`; `AuthServiceV1`. Consumido por BookingUnit (horario/festivos) y el rate limiter.

### AuditUnit (u5-audit)

- **Responsabilidad**: insertar la fila de auditoría **en la transacción del llamante** (fallo → rollback de la reserva; un solo intento, sin reintentos), mapear eventos `BookingCreated`/`BookingCancelled` a la forma que imponen los CHECK, y servir `GET /audit` solo a admins con filtros y paginación; emite las líneas `audit_write` y `audit_query` (el motivo de cancelación nunca va al log).
- **Archivos**: `src/audit/{audit.service,audit.repository,audit.routes,audit.mapper}.ts`; roles `src/db/roles/005-audit-role.sql`.
- **Dependencias**: `QueryableClient` (el cliente de transacción de booking o un cliente del pool compartido); `AuthServiceV1`; tabla `audit_log` (nombre configurable `AUDIT_LOG_TABLE`).

### HTTP adapter (Fastify)

- **Responsabilidad**: construir la app (`buildApp`), registrar el error handler compartido (RFC 7807, mapeo de Zod y errores de dominio; 404 handler), middleware de autenticación (variante con presupuesto de 5 s para booking/config), rate limiter por usuario y todas las rutas; `trustProxy: true`.
- **Archivos**: `app.ts`, `adapters/http/{errorHandler,problemDetails}.ts`, `middleware/*`, `routes/*`, `schemas/*`.
- **Dependencias**: `fastify`, `zod`; servicios de dominio y métricas inyectados desde el composition root.

### Persistence adapter (PostgreSQL)

- **Responsabilidad**: `pg.Pool` (tamaño configurable, SSL opcional), los cinco repositorios `Pg*` con SQL parametrizado, mapeo fila→entidad, whitelists de columnas en updates, transacciones `transaction(work)` y mapeo de constraints (`23P01`→overlap, `23505`→idempotencia).
- **Archivos**: `adapters/db/pool.ts`, `adapters/db/repositories/Pg{User,RefreshToken,Room,Booking,Config}Repository.ts`.
- **Dependencias**: `pg`; interfaces de `domain/repositories`.

### Observability adapter

- **Responsabilidad**: logger pino estructurado con redacción de credenciales (`password`, `token`, `authorization`…), catálogo de métricas (`auth_login_attempts_total`, `auth_lockout_total`, `auth_token_validations_total`, `auth_refresh_*`, `auth_audit_dropped_total`, `room_deactivation_conflicts_total`, `room_http_requests_total`, `room_http_request_duration_seconds`, `bookings_created_total`, `bookings_cancelled_total`, `booking_requests_failed_total`, `process_uptime_seconds`), adaptador `AuthMetricsHooks` y hooks `onResponse` que emiten `booking_request`.
- **Archivos**: `adapters/observability/{logger,metrics,metricsHooks,bookingMetrics}.ts`.
- **Dependencias**: `pino`, `pino-pretty` (dev), `prom-client`.

### Database schema & migrations

- **Responsabilidad**: runner idempotente con tabla `schema_migrations`; seis migraciones — `users`, `refresh_tokens`, `audit_logs` (auth, JSONB), `audit_log` (reservas, CHECK de forma + índice DESC), `rooms` (+ índice único parcial), `bookings` (+ exclusión gist + índice de idempotencia) y `business_hours_config`/`holidays`/`rate_limit_config` con seeds por defecto (L–V 08:00–18:00 UTC; 10/60 s); seed de usuarios demo idempotente; script de roles con INSERT+SELECT únicamente sobre `audit_log`.
- **Archivos**: `migrations/00{1..6}_*.ts`, `migrations/index.ts` (orden real: 001, 002, 003, **005**, **004**, 006), `src/db/{migrate,seedUsers}.ts`, `src/db/roles/005-audit-role.sql`.
- **Dependencias**: `pg`; configuración compartida (`DATABASE_URL`).

### Deployment stack (Docker Compose)

- **Responsabilidad**: stack local `meeting-room-booking` — servicio `db` (postgres:16-alpine con healthcheck), jobs one-shot `migrate` y `seed` (la API arranca tras migrar), servicio `api` (puerto 3000) construido desde el contexto raíz; red con nombre estable `meeting-room-booking-net` que el SPA declara externa para proxificar `/api/`; variables compartidas `DATABASE_URL`, `DB_SSL=false`, `JWT_SECRETS` con valor de desarrollo documentado.
- **Archivos**: `docker-compose.yaml`, `apps/api/Dockerfile` (multi-stage node:20-slim, usuario no root, HEALTHCHECK sobre `/health/live`), `.dockerignore` raíz y de `apps/api`.
- **Dependencias**: `Docker`; el frontend vive en otro repositorio con su propio compose (no arrancar ambos: ambos publican 5173).
