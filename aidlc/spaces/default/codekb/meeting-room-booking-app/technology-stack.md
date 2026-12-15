# Technology Stack — meeting-room-booking-app

> Lenguajes, frameworks y librerías con versiones, según los manifiestos (`package.json` raíz, `apps/api/package.json`, `packages/scheduling/package.json`). Escaneo del 2026-12-15.

## Lenguajes y runtime

| Elemento | Versión | Evidencia |
|---|---|---|
| TypeScript | ^5.6.0 (raíz devDependencies) | `package.json`; `tsconfig.base.json` con `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes` (en apps/api), target ES2022, módulo/resolución `NodeNext` |
| Node.js | >=20 (engines); imagen `node:20-slim` | `package.json` engines, `Dockerfile` |
| JavaScript (configs) | ESM (`"type": "module"`) | `apps/api/package.json`, `eslint.config.js`, `prettier.config.js` |
| SQL (PostgreSQL 16) | — | migraciones, `docker-compose.yaml` (`postgres:16-alpine`), testcontainers `postgres:16` |

## Frameworks y librerías de runtime (`apps/api` dependencies)

| Librería | Versión | Uso en el código |
|---|---|---|
| `fastify` | ^4.28.1 | Servidor HTTP; `trustProxy: true`; hooks `onResponse` de métricas |
| `pg` | ^8.13.1 | Pool de PostgreSQL y clientes de transacción |
| `jose` | ^5.9.6 | Firma/verificación JWT HS256 (`SignJWT`, `jwtVerify`, `decodeJwt`) |
| `@node-rs/bcrypt` | ^1.10.0 | `hash`/`compare` de contraseñas y refresh tokens (coste configurable, 12 por defecto) |
| `zod` | ^3.23.8 | Esquema de configuración de entorno y validación de cuerpo/query/cabeceras |
| `pino` | ^8.21.0 | Logging estructurado JSON con redacción de credenciales |
| `prom-client` | ^15.1.3 | Contadores/histogramas Prometheus y `GET /metrics` |
| `dotenv` | ^16.4.5 | Carga de `.env` en `main.ts` y `seedUsers.ts` |
| `@mrbooking/scheduling` | `*` (workspace) | Kernel puro de scheduling (enlace build-time, Contract 3) |

## Librerías de desarrollo

| Librería | Versión | Alcance |
|---|---|---|
| `eslint` + `@eslint/js` + `typescript-eslint` | ^9.14.0 / ^9.14.0 / ^8.13.0 | Lint flat config (regla `no-unused-vars` con `argsIgnorePattern: '^_'`, `consistent-type-imports`) |
| `prettier` | ^3.3.3 | Formato: `singleQuote`, `printWidth: 100`, `trailingComma: 'all'`, `semi: true` |
| `vitest` + `@vitest/coverage-v8` | ^2.1.0 | Framework de tests (workspace raíz + proyectos `unit`/`integration`/`audit`) y cobertura v8 (umbral 80% líneas) |
| `@testcontainers/postgresql` | ^10.28.0 | Contenedor desechable PostgreSQL 16 para tests de integración |
| `lefthook` | ^1.8.2 | Git hooks (configuración presente pero comentada/inactiva) |
| `pino-pretty` | ^10.3.1 | Transporte pretty solo en `NODE_ENV=development` |
| `@types/node`, `@types/pg` | ^22.0.0 / ^8.11.10 | Tipos |

## Infraestructura

- **Docker Compose v2** (`docker-compose.yaml`, `name: meeting-room-booking`): servicios `db` (postgres:16-alpine), `migrate` y `seed` (jobs one-shot sobre la imagen de la API), `api` (puerto 3000); red estable `meeting-room-booking-net` compartida con el stack del SPA.
- **Docker multi-stage** (`apps/api/Dockerfile`): build con `npm ci` + `tsc` (scheduling primero), prune de devDependencies, runtime `node:20-slim`, usuario `node`, `HEALTHCHECK` sobre `GET /health/live`.

## Configuración de entorno relevante (`apps/api/.env.example`)

`JWT_SECRETS` (lista separada por comas, cada secreto ≥32 chars; firma con el primero, verificación con todos), `JWT_ACCESS_TTL_SECONDS=900`, `JWT_REFRESH_TTL_SECONDS=604800`, `JWT_ISSUER`/`JWT_AUDIENCE`, `DATABASE_URL`, `DB_POOL_SIZE=10`, `DB_SSL=true` (por defecto; `false` en compose local), `PORT`/`HOST`, `BCRYPT_COST=12`, `LOCKOUT_MAX_ATTEMPTS=5`, `LOCKOUT_DURATION_MINUTES=15`, `LOG_LEVEL`, `TOKEN_VALIDATION_CACHE_TTL_SECONDS=300`, `TOKEN_VALIDATION_CACHE_MAX_ENTRIES=1000`. La tabla de auditoría se configura con `AUDIT_LOG_TABLE` (por defecto `audit_log`).

## Scripts npm

- Raíz: `build` (workspaces), `test` (`vitest run`), `lint` (`eslint .`), `typecheck` (`tsc -b`).
- `apps/api`: `build`, `typecheck`, `lint`, `format`/`format:check`, `test:unit`, `test:integration`, `test:coverage`, `migrate`, `seed`, `start`.
- `packages/scheduling`: `build`, `test`.
