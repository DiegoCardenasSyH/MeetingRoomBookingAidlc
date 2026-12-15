# Architecture — meeting-room-booking-app

> Escaneo del 2026-12-15 · commit `f6da903b4c53edd9a40996b18c0831590b0ff0da` · prose en español, sintaxis Mermaid restringida a `flowchart` y `sequenceDiagram`.

## Architecture Analysis

### System Overview

Backend HTTP de reserva de salas de reuniones: una única aplicación **Fastify** (`@mrbooking/api`) sobre **PostgreSQL 16**, acompañada de una librería de lógica pura (`@mrbooking/scheduling`) consumida en build time. El frontend SPA vive en otro repositorio (`../meeting-room-booking-view`) y se comunica por HTTP JSON; el `docker-compose.yaml` documenta el despliegue local donde el nginx del SPA hace proxy de `/api/` hacia este servicio, todo por un único origen (`http://localhost:5173`).

### Architectural Style

**Monolito modular con arquitectura hexagonal (ports & adapters)**, evidencia:

- `src/domain/` — entidades, errores, contratos (interfaces versionadas `*V1`) y servicios de dominio sin dependencias de framework; los servicios declaran sus dependencias por inyección en el constructor.
- `src/adapters/` — adaptadores concretos: `db/` (repositorios PostgreSQL sobre `pg.Pool`), `http/` (rutas, esquemas Zod, middleware, error handler RFC 7807) y `observability/` (pino, prom-client).
- `src/audit/` — módulo AuditUnit autocontenido (service/repository/routes/mapper) con un único punto de contacto con archivos compartidos (`app.ts`).
- `src/main.ts` — composition root: construye el pool, los repositorios, los servicios y la app Fastify; apagado elegante con SIGINT/SIGTERM.
- El kernel de scheduling es una librería separada consumida **en build time** (`@mrbooking/scheduling` enlazado por workspaces, "Contract 3"), con cero dependencias de runtime.

### Component Relationships

```mermaid
flowchart LR
    SPA["Frontend SPA (otro repo)"] -->|"HTTP JSON /api/*"| HTTP["HTTP adapter (Fastify)"]
    HTTP --> MW["Middleware auth + rate limit"]
    MW --> AUTH["AuthUnit (u1-auth)"]
    MW --> ROOM["RoomUnit (u2-room)"]
    MW --> BOOK["BookingUnit (u4-booking)"]
    MW --> AUD["AuditUnit (u5-audit)"]
    BOOK -->|"RoomServiceV1"| ROOM
    BOOK -->|"SchedulingKernelV1 (build-time)"| SK["@mrbooking/scheduling"]
    BOOK -->|"AuditServiceV1 (misma transaccion)"| AUD
    AUTH --> PG[("PostgreSQL 16")]
    ROOM --> PG
    BOOK --> PG
    AUD --> PG
    HTTP --> OBS["Observability adapter (pino + prom-client)"]
```

Texto alternativo: el SPA llama a la API por `/api/*` (proxy nginx, mismo origen); el adaptador HTTP autentica cada petición (Bearer JWT) y la enruta a los servicios de dominio AuthUnit, RoomUnit, BookingUnit y AuditUnit; BookingUnit consume RoomUnit por `RoomServiceV1`, el kernel puro por `SchedulingKernelV1` y escribe auditoría por `AuditServiceV1` dentro de su transacción; todos los dominios persisten en la misma base PostgreSQL a través de los repositorios pg.

### Data Flow

1. **Entrada**: Fastify recibe la petición; el middleware de autenticación valida el Bearer token vía `AuthServiceV1.validateToken` (los endpoints de booking/config añaden el rate limiter por usuario y un presupuesto de 5 s).
2. **Validación de frontera**: los esquemas Zod (`adapters/http/schemas/*`) validan cuerpo, query y cabeceras; los errores de validación se responden 400 con la lista de issues.
3. **Dominio**: los servicios (`AuthService`, `RoomService`, `BookingService`, `AvailabilityService`, `ConfigService`) aplican las reglas de negocio y usan el kernel puro para overlap/availability/business-hours.
4. **Persistencia**: los repositorios `Pg*Repository` ejecutan SQL parametrizado sobre el pool compartido; las escrituras de reserva+auditoría comparten una transacción (`transaction(work)` con BEGIN/COMMIT/ROLLBACK).
5. **Salida**: errores de dominio → RFC 7807 `application/problem+json` por el error handler compartido o los helpers de las rutas de booking; éxito → JSON tipado. Cada petición de booking emite la línea estructurada `booking_request` y los contadores prom-client se exponen en `GET /metrics`.

### Key Design Decisions

- **Contratos versionados en código** (`AuthServiceV1`, `RoomServiceV1`, `AuditServiceV1`, `SchedulingKernelV1`): el cambio disruptivo introduce `*V2` y deprecación en dos releases; `REVOKED_TOKEN` existe en el contrato pero nunca se produce (no hay lista de revocación, BR1.5).
- **Concurrencia de reservas blindada en la base de datos**: constraint de exclusión `EXCLUDE USING gist (room_id WITH =, tstzrange(...) WITH &&) WHERE (status='confirmed')` + índice único de `idempotency_key`; el repositorio mapea `23P01`→`BookingOverlapError` y `23505`→`IdempotencyKeyConflictError`.
- **Auditoría misma-transacción**: `AuditService` se construye sobre el cliente de la transacción de booking; un fallo del INSERT de auditoría hace rollback de la reserva (BR4.1).
- **Idempotencia de escritura**: replay con HTTP 200 para misma clave+payload; 409 si el payload difiere.
- **Tiempos**: UTC, precisión de minuto, extremos medio-abiertos; el horario laboral se valida por día de calendario local en la zona IANA configurada, con conversión iterativa para DST (kernel y `businessHoursPortion.ts` duplican este enfoque).
- **Presupuestos de tiempo**: validación de token 5 s; llamada a `RoomServiceV1.getBookings` 2 s; fan-out de disponibilidad 2 s con concurrencia 10; un exceso responde 503, nunca una respuesta parcial.
- **Cachés in-process**: LRU de validación de tokens (TTL 5 min, 1000 entradas; la firma JWT se verifica siempre) y snapshot de configuración (TTL 60 s con invalidación explícita en escrituras admin).
- **Soft delete de salas** con índice único parcial `lower(btrim(name)) WHERE status='active'`.

### Improvement Opportunities

- No hay especificación OpenAPI en el repositorio; el contrato HTTP vive solo en el código (relevante para el frontend que se va a construir).
- Sin CORS configurado en Fastify: el modelo de despliegue asumido es el proxy mismo-origen del compose; un frontend en otro origen necesitaría CORS o el proxy.
- El rate limiter y la caché de validación son por réplica (in-process), coherente con el despliegue actual de una instancia.
- La tabla `audit_logs` (eventos de auth, migración 003) no tiene escritor en el código actual; el contador `auth_audit_dropped_total` referencia un buffer de modo degradado que no existe — señal de funcionalidad pendiente.
- `lefthook.yml` está completamente comentado: los hooks de git están definidos pero inactivos.

## Interaction Diagrams

### Transacción de negocio: crear una reserva (POST /bookings)

```mermaid
sequenceDiagram
    participant C as Cliente (SPA)
    participant H as HTTP routes/bookings
    participant A as bookingAuth + rateLimit
    participant B as BookingService
    participant R as RoomServiceV1
    participant K as SchedulingKernelV1
    participant DB as PgBookingRepository
    participant AU as AuditService
    participant P as PostgreSQL

    C->>H: POST /bookings (Idempotency-Key, body)
    H->>A: Bearer token + cabeceras rate limit
    A->>A: validateToken (presupuesto 5 s)
    H->>B: createBooking(input)
    B->>R: getRooms()
    R-->>B: salas activas
    B->>DB: findByIdempotencyKey(key)
    DB-->>B: replay -> 200 | conflicto -> 409
    B->>R: getBookings(roomId, start, end) [presupuesto 2 s]
    R-->>B: reservas confirmadas
    B->>K: validateBusinessHours + checkOverlap
    K-->>B: ok(null) | Conflict | error
    B->>DB: transaction: insertBooking + logEvent
    DB->>P: BEGIN / INSERT bookings / INSERT audit_log / COMMIT
    DB-->>B: booking creada
    B-->>H: created (201) o replayed (200)
    H-->>C: 201/200 JSON + booking_request log
```

Texto alternativo: el cliente envía POST con cabecera Idempotency-Key; tras autenticar y aplicar el rate limit, BookingService comprueba la sala activa, la idempotencia (replay 200 / conflicto 409), valida el horario laboral con el kernel, obtiene las reservas de la sala con presupuesto de 2 s y comprueba el solapamiento; si no hay conflicto, inserta la reserva y el evento de auditoría en una sola transacción PostgreSQL y responde 201 (o 200 si fue replay); un solapamiento responde 409 con la reserva en conflicto y hasta 3 huecos sugeridos.

### Transacción de negocio: login y validación de token

```mermaid
sequenceDiagram
    participant C as Cliente
    participant H as routes/auth
    participant S as AuthService
    participant U as PgUserRepository
    participant T as TokenService/TokenStore
    participant P as PostgreSQL

    C->>H: POST /auth/login {employeeId|email, password}
    H->>S: login(identifier, password)
    S->>U: findByEmployeeIdOrEmail
    U->>P: SELECT users
    S->>S: verificacion bcrypt + gate de bloqueo
    S->>U: resetLockout / recordFailedLogin
    S->>T: signAccessToken + signRefreshToken
    S->>U: INSERT refresh_tokens (hash bcrypt)
    S-->>H: accessToken + refreshToken + user
    H-->>C: 200 JSON
    Note over C,H: Peticiones siguientes: Authorization: Bearer <accessToken>
    C->>H: endpoint protegido
    H->>S: validateToken (firma+exp+iss/aud, cache LRU)
    S-->>H: {success, userId, role} -> request.user
```

Texto alternativo: el login busca al usuario por ID o email, verifica la contraseña con bcrypt y el estado de bloqueo, emite un par de tokens (access 15 min, refresh 7 días) y persiste el hash bcrypt del refresh token; cada petición protegida valida el Bearer token verificando siempre firma, expiración, emisor y audiencia (con caché LRU opcional que solo evita la re-consulta del usuario en base de datos) y adjunta la identidad a la petición.
