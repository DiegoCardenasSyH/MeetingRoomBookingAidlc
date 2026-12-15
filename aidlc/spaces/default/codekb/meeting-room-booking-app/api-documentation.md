# API Documentation — meeting-room-booking-app (@mrbooking/api)

> Superficie HTTP real, tal y como está registrada en el código (Fastify, `apps/api/src/adapters/http/routes/*`). Sin OpenAPI en el repositorio: este documento es la referencia del contrato. Escaneo del 2026-12-15.

## Convenciones transversales

- **Base URL local**: `http://localhost:3000` (compose publica el puerto 3000 del servicio `api`; el SPA del repo hermano lo consume vía proxy nginx `/api/` sobre `http://localhost:5173` — mismo origen, **no hay CORS configurado** en Fastify).
- **Content-Type de errores**: `application/problem+json` (RFC 7807). Envelope:

  ```json
  {
    "type": "https://meeting-room-booking.example.com/errors/<title-kebab>",
    "title": "Unauthorized",
    "status": 401,
    "detail": "Authentication failed",
    "instance": "<request.url>",
    "errors": ["campo: mensaje"],
    "blockingBookings": [{ "bookingId": "…", "startTime": "…", "endTime": "…" }],
    "conflictingBooking": { "bookingId": "…", "roomId": "…", "startTime": "…", "endTime": "…" },
    "suggestions": [{ "start": "…", "end": "…" }]
  }
  ```

  `errors` aparece en 400 de validación (Zod o dominio), `blockingBookings` en el 409 de desactivación de sala, `conflictingBooking`/`suggestions` en el 409 de solapamiento de reserva. Los fallos de autenticación devuelven siempre el mismo `detail` genérico (`Authentication failed`) sin revelar la causa.
- **Autenticación**: `Authorization: Bearer <accessToken>` (JWT HS256). Emisor `meeting-room-booking`, audiencia `meeting-room-booking-api`, access TTL 15 min, refresh TTL 7 días. 401 con cuerpo genérico si falta o falla.
- **Timestamps de reserva/disponibilidad**: cadenas UTC de precisión de minuto: `YYYY-MM-DDTHH:MM:00(.mmm)Z` (regex del esquema: `^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:00(\.\d{3})?Z$`). Intervalos medio-abiertos `[start, end)`.
- **IDs**: UUID v4 (salas, reservas); `userId` es el `employee_id` del usuario (texto tipo `admin-001`/`emp-001` en el seed, `UUID` en las tablas de booking/auditoría).
- **Roles**: `employee` | `admin`.
- **Rate limit de booking**: los endpoints de booking/config llevan un limitador por usuario (valores de `GET /config/rate-limit`, por defecto 10 peticiones / 60 s) encadenado tras la autenticación. Cabeceras de respuesta `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` (epoch segundos); exceso → 429.

## Endpoints

### Autenticación (públicos)

| Método y ruta | Auth | Descripción |
|---|---|---|
| `POST /auth/login` | — | Login por ID de empleado o email. |
| `POST /auth/refresh` | — | Rotación de refresh token. |

- `POST /auth/login` — cuerpo `{ "employeeId"?: string, "email"?: string, "password": string }` (uno de los dos identificadores es obligatorio). **200**: `{ "accessToken", "refreshToken", "user": { "employeeId", "displayName", "role" } }`. **401** problem+json genérico (credenciales inválidas, cuenta bloqueada o usuario inexistente — mismo cuerpo). **400** si el cuerpo no pasa Zod.
- `POST /auth/refresh` — cuerpo `{ "refreshToken": string }`. **200**: misma forma que login con el par renovado. **401** si el token está malformado, expirado, consumido o es desconocido.
- No existe endpoint de registro ni de logout: los usuarios los crea el seed (`admin-001` / `admin@demo.local`, `emp-001` / `empleado@demo.local`; credenciales de demo en `docker-compose.yaml`).

### Salud y métricas (públicos)

| Método y ruta | Auth | Descripción |
|---|---|---|
| `GET /health` | — | Probe combinada: `{ "status": "ok" \| "degraded", "checks": { "process", "database" } }`; 503 si la BD no responde (timeout 1 s). |
| `GET /health/live` | — | Liveness: siempre `{ "status": "ok" }`. |
| `GET /health/ready` | — | Readiness: `SELECT 1` con 1 s; **200** `{ "status": "ok" }` o **503** problem+json `Database is not reachable`. |
| `GET /metrics` | — | Exposición Prometheus (prom-client). El compose lo deja interno; no exponer sin protección. |

### Salas (auth; escrituras admin)

| Método y ruta | Auth | Descripción |
|---|---|---|
| `GET /rooms` | Bearer | Catálogo de salas activas, ordenado por nombre. |
| `GET /rooms/:roomId` | Bearer | Detalle de sala activa; desactivada → 404. |
| `POST /rooms` | Bearer + admin | Crear sala → **201**. |
| `PUT /rooms/:roomId` | Bearer + admin | Actualización parcial (incluida reactivación). |
| `DELETE /rooms/:roomId` | Bearer + admin | Desactivación lógica (soft delete) → **200** `{ "roomId", "status": "deactivated" }`. |

- `GET /rooms` — query `page` (≥1, defecto 1), `pageSize` (tope 100, defecto 20). **200**: `{ "rooms": [Room], "page", "pageSize", "total" }` con `Room = { "roomId", "name", "capacity", "location", "status": "active" }`.
- `GET /rooms/:roomId` — **200** `Room`; **404** si no existe o está desactivada.
- `POST /rooms` — cuerpo `{ "name": string(≤100 tras trim), "capacity": int 1–1000, "location": string(≤200 tras trim) }`. **201** `Room`; **400** con `errors[]` si falla BR2.7; **409** `RoomNameConflictError` (nombre duplicado entre activas, insensible a mayúsculas).
- `PUT /rooms/:roomId` — cuerpo parcial `{ "name"?, "capacity"?, "location"?, "status"?: "active"|"deactivated" }` (al menos un campo). **200** `Room`; **400** validación; **409** nombre duplicado (también al reactivar) o `RoomDeactivationBlockedError` con `blockingBookings[]` si hay reservas sin terminar; **404** sala desconocida.
- `DELETE /rooms/:roomId` — **200**; **409** con `blockingBookings[]` si hay reservas con `end_time > now`; **404** sala no activa.

### Disponibilidad (auth)

| Método y ruta | Auth | Descripción |
|---|---|---|
| `GET /rooms/availability` | Bearer | Disponibilidad por sala para un rango UTC. |

- Query obligatoria `start` y `end` (timestamp de minuto). **200**: array `[{ "roomId", "available": boolean, "room": Room, "conflictingBooking"?: {bookingId, roomId, startTime, endTime}, "alternatives"?: [{start, end}] }]` — una entrada por sala activa; `alternatives` solo cuando `available=false`, hasta 3 huecos más cercanos.
- **400** `Outside Hours` si el rango es íntegramente no laborable/festivo; **400** `Bad Request` para rangos inválidos; **503** si el fan-out (concurrencia 10) supera el presupuesto agregado de 2 s. Sin rate limiter propio.

### Reservas (auth + rate limit)

| Método y ruta | Auth | Descripción |
|---|---|---|
| `POST /bookings` | Bearer + rate limit | Crear reserva (idempotente). |
| `GET /bookings` | Bearer + rate limit | Listar reservas (empleado: propias; admin: todas/filtradas). |
| `GET /bookings/:bookingId` | Bearer + rate limit | Detalle (propietario o admin). |
| `DELETE /bookings/:bookingId` | Bearer + rate limit | Cancelar (propietario antes del inicio; admin siempre). |

- `POST /bookings` — cabecera obligatoria `Idempotency-Key: <UUID>`; cuerpo `{ "roomId": UUID, "startTime": ts-minuto, "endTime": ts-minuto }`. **201** `Booking` creada / **200** `Booking` replay (misma clave y payload). `Booking = { "bookingId", "roomId", "userId", "startTime", "endTime", "status": "confirmed"|"cancelled", "idempotencyKey", "cancellationReason": null, "createdAt" }`. Errores: **400** `Outside Hours` (rango íntegramente fuera de horario/festivo) o `Bad Request` (rango inválido, pasado, precisión); **404** sala inexistente/inactiva; **409** `Booking Overlap` con `conflictingBooking` + `suggestions` (≤3), o `Conflict` por reuso de la clave con payload distinto; **503** timeout del colaborador.
- `GET /bookings` — query `userId` (solo admin filtra; un employee que filtre por otro usuario → 403), `page`, `pageSize`. **200**: `{ "bookings": [Booking], "pagination": { "page", "pageSize", "total" } }`, ordenado por `created_at DESC`.
- `GET /bookings/:bookingId` — **200** `Booking`; **403** si no es propietario ni admin; **404** desconocida.
- `DELETE /bookings/:bookingId` — cuerpo opcional `{ "reason": string(≤500) }`. **200** `Booking` cancelada (o ya cancelada: no-op idempotente); **409** `Cannot Cancel` si el propietario la cancela tras el inicio; **403**/**404**. El motivo queda inmutable (una re-cancelación no lo reescribe).

### Configuración (lecturas auth; escrituras admin)

| Método y ruta | Auth | Descripción |
|---|---|---|
| `GET /config/business-hours` | Bearer | Horario laboral singleton. |
| `PUT /config/business-hours` | Bearer + admin | Actualizar horario laboral. |
| `GET /config/business-hours/holidays` | Bearer | `{ "holidays": [{ "date": "YYYY-MM-DD", "name" }] }`. |
| `POST /config/business-hours/holidays` | Bearer + admin | Crear/actualizar festivo → **201**. |
| `PUT /config/business-hours/holidays?date=YYYY-MM-DD` | Bearer + admin | Renombrar festivo. |
| `DELETE /config/business-hours/holidays?date=YYYY-MM-DD` | Bearer + admin | Eliminar festivo → **204**. |
| `GET /config/rate-limit` | Bearer | `{ "requestsPerMinute", "windowSeconds" }`. |
| `PUT /config/rate-limit` | Bearer + admin | Actualizar rate limit. |

- `PUT /config/business-hours` — cuerpo `{ "days": ["monday"…], "startTime": "HH:MM", "endTime": "HH:MM" (> start), "timezone": IANA }`. **200** config almacenada; **400** validación (Zod o `ConfigValidationError`).
- `POST /config/.../holidays` — cuerpo `{ "date": "YYYY-MM-DD", "name": string(≤200) }` (upsert por fecha); `PUT` solo `name`; fecha desconocida → **404**.
- `PUT /config/rate-limit` — cuerpo `{ "requestsPerMinute": int ≥1, "windowSeconds": int ≥1 }`.
- Toda escritura admin invalida la caché de configuración (TTL 60 s) y aplica de inmediato al rate limiter.
- Los 403 de estas rutas usan el cuerpo genérico `Forbidden — Insufficient permissions`.

### Auditoría (solo admin)

| Método y ruta | Auth | Descripción |
|---|---|---|
| `GET /audit` | Bearer + admin | Consulta paginada de la pista de auditoría de reservas. |

- Query opcional: `action` (`BookingCreated`|`BookingCancelled`), `userId`, `roomId`, `startDate`/`endDate` (`YYYY-MM-DD`, inclusive el día final), `page` (defecto 1), `pageSize` (defecto 50). **200**: `{ "entries": [AuditLogEntry], "pagination": { "page", "pageSize", "total" } }` con `AuditLogEntry = { "auditId", "userId", "action", "roomId", "startTime", "endTime", "timestamp", "cancelledBy"?, "reason"?, "idempotencyKey"? }` (timestamps ISO-8601 UTC; `cancelledBy`/`reason` solo en cancelaciones, `idempotencyKey` solo en creaciones). **403** para empleados (antes de validar la query); **400** parámetros inválidos; resultado vacío → 200 con `entries: []`.

## APIs internas (contratos entre módulos, en proceso)

- **Contract 1 / `AuthServiceV1.validateToken(token)`** — usado por RoomUnit, BookingUnit, Availability, Config y Audit: devuelve `{success:true, userId, role}` o `{success:false, error: 'INVALID_TOKEN'|'EXPIRED_TOKEN'|'REVOKED_TOKEN'|'MALFORMED_TOKEN'}`. Regla: presupuesto de 5 s y sin reintentos; `REVOKED_TOKEN` nunca se produce pero los consumidores deben tratarlo.
- **Contract 2 / `RoomServiceV1`** — `getRooms()` (solo activas; catálogo vacío = `[]`, nunca error) y `getBookings(roomId, start, end)` (confirmadas que solapan `[start,end)` end-exclusive; desconocido/vacío = `[]`; errores de BD se propagan). Consumido por BookingUnit; presupuesto 2 s.
- **Contract 3 / `SchedulingKernelV1`** (librería `@mrbooking/scheduling`, build-time): `validateBusinessHours`, `checkOverlap`, `computeAvailability`, `filterBookingsForWindow`; envelope `Result<T, KernelError>` sin excepciones.
- **Contract 4 / `AuditServiceV1.logEvent(event)`** — llamado **dentro** de la transacción de booking; un fallo hace rollback de la reserva; eventos solo tras la decisión (replays y rechazos no auditan).

## Formato de persistencia relevante para consumidores

Tablas: `users`, `refresh_tokens`, `audit_logs` (eventos de auth; sin escritor actual), `audit_log` (auditoría de reservas, inmutable), `rooms`, `bookings` (constraint de exclusión anti-solapamiento + índice único de `idempotency_key`), `business_hours_config`, `holidays`, `rate_limit_config`. Detalle de columnas en `component-inventory.md` y las migraciones `apps/api/migrations/`.
