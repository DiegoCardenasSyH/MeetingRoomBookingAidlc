# Dependencies — meeting-room-booking-app

> Dependencias externas y dependencias internas entre paquetes. Detalle de versiones en `technology-stack.md` (no se repite aquí). Escaneo del 2026-12-15.

## Dependencias externas

### Runtime de `@mrbooking/api`

| Dependencia | Para qué se usa (evidencia en código) |
|---|---|
| `fastify` | Servidor HTTP y ciclo de vida (hooks `onResponse`, `setErrorHandler`, `setNotFoundHandler`) |
| `pg` | `pg.Pool` compartido, clientes de transacción (`BEGIN`/`COMMIT`/`ROLLBACK`), `SELECT 1` de probes |
| `jose` | Firma HS256 con lista de secretos y verificación con rotación (SD1.2) |
| `@node-rs/bcrypt` | Hash/compare de contraseñas (BR1.4) y de refresh tokens antes de persistir |
| `zod` | Validación de configuración y de entradas HTTP (400 con lista de issues) |
| `pino` (+ `pino-pretty` en dev) | Logging JSON con redacción (`password`, `token`, `authorization`…) |
| `prom-client` | Registro Prometheus y cuerpo de `GET /metrics` |
| `dotenv` | Carga de variables de entorno en arranque y seed |

### Runtime de `@mrbooking/scheduling`

Ninguna: la librería declara cero dependencias de runtime (TS2), coherente con su rol de kernel puro.

### Desarrollo

`eslint`/`@eslint/js`/`typescript-eslint` (lint), `prettier` (formato), `vitest`/`@vitest/coverage-v8` (tests y cobertura), `@testcontainers/postgresql` (integración con PostgreSQL real), `lefthook` (hooks, inactivo), `@types/node`/`@types/pg` (tipos).

### Servicios externos

- **PostgreSQL 16** — única dependencia de infraestructura (compose `db`, testcontainers, `DATABASE_URL`/`DB_SSL`).
- No hay llamadas salientes a APIs externas: todo el tráfico externo es el HTTP entrante de los clientes.

## Dependencias internas (cross-package)

```
apps/api ──(workspace link, build-time)──> packages/scheduling
```

- `apps/api/package.json` declara `"@mrbooking/scheduling": "*"`; el `Dockerfile` compila scheduling primero (`npm run build -w @mrbooking/scheduling`) y luego la API, que resuelve tipos y runtime desde `packages/scheduling/dist` ("Contract 3", enlace en build time).
- Consumo en código: `domain/services/BookingService.ts` y `domain/services/AvailabilityService.ts` importan `SchedulingKernelV1` y los tipos `Conflict`/`TimeSlot`/`RoomAvailability`.

## Grafo interno de módulos de `apps/api` (dependencias significativas)

- `main.ts` (composition root) → config, observability, adapters/db/repositories, domain/services, audit, `app.ts`.
- `app.ts` → `errorHandler`, `routes/index.ts`, `audit.routes.ts`, métricas.
- `routes/*` → middleware (`authMiddleware`, `bookingAuth`, `bookingRateLimit`), `schemas/*`, servicios de dominio, `problemDetails`.
- `AuthService` → `UserRepository`, `RefreshTokenRepository`, `TokenService`, `CredentialService`, `TokenStore`, `LruValidationCache`, `AuthMetricsHooks`.
- `TokenStore` → `TokenService` + `CredentialService` + `RefreshTokenRepository` (rotación transaccional).
- `BookingService` → `BookingRepository`, `ConfigService`, `RoomServiceV1`, `AuditServiceV1` (factoría `auditFor(conn)`), `SchedulingKernelV1`, `businessHoursPortion`, `timeout`.
- `AvailabilityService` → `RoomServiceV1`, `ConfigService`, `SchedulingKernelV1`.
- `ConfigService` → `ConfigRepository`.
- `RoomService` → `RoomRepository` (+ expone `RoomServiceV1`).
- `AuditService` → `audit.repository` (INSERT en el cliente del llamante) y `pino` para `audit_write`.
- Repositorios `Pg*` → `pg.Pool` / `QueryExecutor` (interfaz de `domain/repositories/RoomRepository.ts`); sin ciclos detectados (el dominio depende de interfaces, los adaptadores de interfaces; `app.ts` es el único punto que referencia el módulo audit).

## Notas de gestión de dependencias

- Lockfile único en la raíz (`package-lock.json`) generado por npm workspaces; `npm ci` en el Dockerfile.
- Rangos con caret (`^`) en todo el árbol; no se detectaron conflictos de versiones entre workspaces (vitest 2.1 fijado a nivel raíz y reutilizado por ambos paquetes).
- El `tsconfig.json` raíz solo referencia `packages/scheduling` (project references, `tsc -b`); la API compila con su propio `tsconfig.json` y tipa los tests con `tsconfig.typecheck.json` (noEmit).
