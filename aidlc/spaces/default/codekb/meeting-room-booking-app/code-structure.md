# Code Structure — meeting-room-booking-app

> Organización de paquetes/módulos, clasificación de archivos y patrones. Escaneo del 2026-12-15.

## Package/Module Organization

Monorepo **npm workspaces** (`package.json` raíz: `workspaces: ["apps/*", "packages/*"]`, lockfile único):

```
meeting-room-booking-app/
├── apps/api/                     # @mrbooking/api — aplicación Fastify (ESM, "type": "module")
│   ├── src/
│   │   ├── main.ts               # composition root + arranque/apagado
│   │   ├── app.ts                # buildApp: Fastify + error handler + rutas
│   │   ├── config/               # index.ts (loadConfig) + schema.ts (zod)
│   │   ├── domain/
│   │   │   ├── entities/         # User, RefreshToken, Room, Booking, Config
│   │   │   ├── errors/           # AuthErrors, RoomErrors, BookingErrors
│   │   │   ├── contracts/        # AuthServiceV1, RoomServiceV1
│   │   │   ├── repositories/     # 5 interfaces + row mappers
│   │   │   └── services/         # 11 servicios de dominio
│   │   ├── adapters/
│   │   │   ├── db/               # pool.ts + repositories/Pg*.ts (5)
│   │   │   ├── http/             # errorHandler, problemDetails, middleware/ (3), routes/ (7), schemas/ (4)
│   │   │   └── observability/    # logger, metrics, metricsHooks, bookingMetrics
│   │   ├── audit/                # AuditUnit: service, repository, routes, mapper
│   │   └── db/                   # migrate.ts, seedUsers.ts, roles/005-audit-role.sql
│   ├── migrations/               # 001–006 + index.ts (orden de aplicación)
│   ├── scripts/                  # generate-jwt-secret.ts
│   ├── tests/unit/               # api/ (5) + domain/ (6) + helpers/ (4)
│   ├── tests/integration/        # 6 suites + helpers/db.ts (testcontainers)
│   ├── tests/fixtures/           # bookings.ts, rooms.ts, users.ts
│   ├── test/audit/               # 3 suites + helpers.ts (PostgreSQL externo por DATABASE_URL)
│   ├── Dockerfile, .dockerignore, .env.example
│   └── tsconfig.json, tsconfig.typecheck.json, vitest.config.ts, vitest.projects.ts
├── packages/scheduling/          # @mrbooking/scheduling — kernel puro (u3-scheduling)
│   ├── src/index.ts              # exporta SchedulingKernelV1 + tipos
│   ├── src/scheduling/           # kernel.ts, types.ts + 4 *.test.ts
│   └── package.json, tsconfig.json, vitest.config.ts
├── docker-compose.yaml           # stack local: db + migrate + seed + api (+ red compartida con el SPA)
├── eslint.config.js, prettier.config.js, lefthook.yml (comentado)
├── tsconfig.json / tsconfig.base.json / vitest.workspace.ts
└── package.json, package-lock.json, README.md
```

## File Classification

Clasificación según las categorías de la guía de análisis (conteo de archivos fuente de la mano del hombre):

| Categoría | Archivos | Ubicación |
|---|---|---|
| Model/Entity | 4 (`User.ts` incluye `RefreshToken`, `Room.ts`, `Booking.ts`, `Config.ts`) + tipos del kernel (`types.ts`) | `apps/api/src/domain/entities`, `packages/scheduling/src/scheduling` |
| Controller/Handler | 7 rutas (`auth`, `health`, `rooms`, `bookings`, `availability`, `config`, `index`) + `audit.routes.ts` | `apps/api/src/adapters/http/routes`, `apps/api/src/audit` |
| Service/UseCase | 11 servicios + `audit.service.ts` + kernel (`kernel.ts`, `types.ts`) | `domain/services`, `audit`, `packages/scheduling` |
| Repository/DAO | 5 interfaces + 5 implementaciones `Pg*` + `audit.repository.ts` | `domain/repositories`, `adapters/db/repositories`, `audit` |
| Utility/Helper | `timeout.ts`, `businessHoursPortion.ts`, `problemDetails.ts`, `audit.mapper.ts`, `generate-jwt-secret.ts`, mappers de fila | varios |
| Configuration | `config/index.ts`, `config/schema.ts`, `pool.ts`, tsconfig/vitest/eslint/prettier/lefthook/Dockerfile/compose | raíz y `apps/api` |
| Middleware | `authMiddleware.ts`, `bookingAuth.ts`, `bookingRateLimit.ts`, hooks de métricas (`metricsHooks.ts`, `bookingMetrics.ts`) | `adapters/http/middleware`, `adapters/observability` |
| Test | 24 archivos de test (5 API + 6 dominio + 4 helpers/fakes + 6 integración + 3 audit + helpers + 4 kernel) + 3 fixtures | `tests/`, `test/`, `packages/scheduling/src/scheduling/*.test.ts` |
| Migration | 6 migraciones + `index.ts` + runner `db/migrate.ts` + `seedUsers.ts` + SQL de roles | `apps/api/migrations`, `apps/api/src/db` |
| Static/Asset | Ninguno (no hay plantillas ni assets estáticos) | — |

## Code Patterns

- **Hexagonal / ports & adapters**: dominio sin dependencias de framework; adaptadores inyectados en el composition root; `QueryExecutor` como puerto mínimo de ejecución SQL compartido por los repositorios.
- **Contratos versionados en código**: `AuthServiceV1`, `RoomServiceV1`, `AuditServiceV1`, `SchedulingKernelV1` documentan reglas de consumo (presupuestos de tiempo, sin reintentos).
- **Result envelope en el kernel puro**: `Result<T, KernelError>` con conjunto cerrado de razones (`MALFORMED_INPUT`, `INVALID_RANGE`, `OUTSIDE_HOURS`, `PAST_START`, `DURATION_OUT_OF_BOUNDS`); el kernel nunca lanza.
- **Errores de dominio tipados con statusCode/problemType**: cada error declara su mapeo HTTP; el error handler compartido los traduce a RFC 7807 con mensajes genéricos en auth (no enumerables).
- **Repositorios con transacción opcional**: los métodos de escritura aceptan un `QueryExecutor?` para participar en la transacción del llamante; `transaction(work)` envuelve BEGIN/COMMIT/ROLLBACK.
- **Mapeo de constraints SQL → errores de dominio** (`23P01`, `23505`) en `PgBookingRepository`.
- **Inyección de reloj** (`now?: () => Date`) en servicios para ventanas de bloqueo, cancelación y TTLs testeables.
- **Zod en la frontera**: esquemas por recurso (`authSchemas`, `bookingSchemas`, `configSchemas`, `rooms`) con rechazo de campos desconocidos por forma explícita; los límites de paginación se fijan (clamp) aquí y también en el repositorio.
- **Observabilidad por hooks**: `onResponse` instrumenta rutas de salas y de booking (contadores + línea `booking_request`); el dominio reporta a través de la interfaz `AuthMetricsHooks` (sin depender de prom-client).
- **Feature-first dentro de cada Unit**: rutas, esquemas, servicios y repositorios agrupados por recurso; el módulo audit vive aparte con su propio service/repository/routes/mapper.
- **SQL parametrizado en todas partes**; la única excepción (nombre de tabla de auditoría) se valida con `assertSafeIdentifier` antes de interpolar.
