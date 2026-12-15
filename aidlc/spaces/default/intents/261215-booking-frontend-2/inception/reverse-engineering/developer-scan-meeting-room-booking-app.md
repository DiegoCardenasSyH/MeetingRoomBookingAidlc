# Developer Code Scan — repos/meeting-room-booking-app

> Handoff del escaneo de ingeniería inversa hacia la síntesis CodeKB. Escaneo FULL del snapshot `./` a profundidad Minimal. Fecha 2026-12-15, commit `f6da903b4c53edd9a40996b18c0831590b0ff0da`. Los nueve artefactos candidatos están en `aidlc/spaces/default/intents/261215-booking-frontend-2/.aidlc-engine/codekb-stage-meeting-room-booking-app/`.

## Developer Code Scan Results

### Scan Coverage

- **Analyzed deeply** (leídos y comprendidos fichero a fichero):
  - `./` raíz: `package.json`, `README.md`, `tsconfig.json`, `tsconfig.base.json`, `vitest.workspace.ts`, `eslint.config.js`, `prettier.config.js`, `lefthook.yml`, `docker-compose.yaml`, `.dockerignore`, `.gitignore`
  - `apps/api/` (completo): `package.json`, `.env.example`, `Dockerfile`, `.dockerignore`, `tsconfig.json`, `tsconfig.typecheck.json`, `vitest.config.ts`, `vitest.projects.ts`
  - `apps/api/src/` completo (37 ficheros fuente): `main.ts`, `app.ts`, `config/` (2), `domain/entities` (4), `domain/errors` (3), `domain/contracts` (2), `domain/repositories` (5), `domain/services` (11), `adapters/db` (pool + 5 repositorios), `adapters/http` (errorHandler, problemDetails, middleware 3, routes 7, schemas 4), `adapters/observability` (4), `audit/` (4), `db/` (migrate, seedUsers, roles/005-audit-role.sql)
  - `apps/api/migrations/` completo: `001`–`006` + `index.ts`
  - `apps/api/scripts/generate-jwt-secret.ts`
  - `packages/scheduling/` completo: `package.json`, `tsconfig.json`, `vitest.config.ts`, `src/index.ts`, `src/scheduling/{kernel,types}.ts`
  - Tests leídos en profundidad (representativos): `tests/unit/api/bookingsApi.test.ts` (primeras 80 líneas, patrón de stub de auth), `tests/unit/helpers/serviceStack.ts`, `tests/integration/helpers/db.ts`, `tests/fixtures/bookings.ts`, `test/audit/helpers.ts`
- **Skimmed only** (inventariados, no leídos línea a línea):
  - Resto de suites de test: `tests/unit/{api,domain}/*.test.ts` (9 ficheros restantes), `tests/integration/*.test.ts` (6), `test/audit/audit.*.test.ts` (3), `tests/fixtures/{rooms,users}.ts`, `packages/scheduling/src/scheduling/*.test.ts` (4)
  - `package-lock.json` (solo cabecera; cuerpo excluido por regla de escaneo)
- **Left out** (no abiertos, por "What to Skip" / .gitignore):
  - `node_modules/` (raíz y workspaces)
  - `apps/api/dist/`, `packages/scheduling/dist/` (build output)
  - `packages/scheduling/tsconfig.tsbuildinfo`, `*.log`, `.env*` (patrones ignorados)
  - `.git/` (directorio de control de versiones)

### Packages Found

- `@mrbooking/api` — application (Fastify HTTP API) — TypeScript ESM — backend completo: auth, rooms, bookings, availability, config, audit, health, metrics.
- `@mrbooking/scheduling` — library (kernel puro) — TypeScript ESM — lógica de scheduling sin dependencias de runtime, consumida en build time (Contract 3).

### Build System

- **Type**: npm workspaces monorepo (Node >=20, lockfile único en raíz, `"type": "module"`).
- **Config Files**: `package.json` (raíz + 2 paquetes), `tsconfig.json`/`tsconfig.base.json` (raíz; project references a scheduling, `tsc -b`), `tsconfig.json`+`tsconfig.typecheck.json` (api), `vitest.workspace.ts` (raíz) + `vitest.config.ts`/`vitest.projects.ts` (api) + `vitest.config.ts` (scheduling), `eslint.config.js`, `prettier.config.js`, `lefthook.yml` (comentado), `docker-compose.yaml`, `apps/api/Dockerfile`, `.dockerignore` (raíz y api), `apps/api/.env.example`.
- **Build Dependencies**: `apps/api` → `@mrbooking/scheduling` (workspace `*`, enlazado en build time; Dockerfile compila scheduling primero). Scripts raíz: `build` (workspaces), `test` (vitest run), `lint`, `typecheck`.

### APIs Discovered

- **HTTP externa (Fastify)** — `apps/api/src/adapters/http/routes/` — 20 rutas en 7 ficheros: auth 2 (login, refresh), health 3 + metrics 1, rooms 5 (+1 availability), bookings 4, config 7, audit 1. Detalle completo de métodos, auth, payloads y códigos de estado en el artefacto `api-documentation.md`.
- **Contratos internos en proceso** — `src/domain/contracts/` + `src/audit/` + `packages/scheduling/src/index.ts`: `AuthServiceV1.validateToken` (Contract 1, presupuesto 5 s), `RoomServiceV1.{getRooms,getBookings}` (Contract 2), `SchedulingKernelV1` (Contract 3, Result envelope), `AuditServiceV1.logEvent` (Contract 4, misma transacción).
- **Errores**: RFC 7807 `application/problem+json` con extensiones `errors[]`, `blockingBookings[]`, `conflictingBooking`, `suggestions[]`.

### Frameworks & Libraries

- `fastify` ^4.28.1 — servidor HTTP (trustProxy, hooks onResponse).
- `pg` ^8.13.1 — PostgreSQL 16 (pool + transacciones).
- `jose` ^5.9.6 — JWT HS256 con lista de secretos (rotación SD1.2).
- `@node-rs/bcrypt` ^1.10.0 — hash de contraseñas y refresh tokens (coste 12).
- `zod` ^3.23.8 — validación de env y frontera HTTP.
- `pino` ^8.21.0 (+`pino-pretty` dev) — logging JSON con redacción.
- `prom-client` ^15.1.3 — métricas Prometheus (`GET /metrics`).
- `dotenv` ^16.4.5 — carga de entorno.
- Dev: `typescript` ^5.6 (strict, NodeNext, ES2022), `vitest` ^2.1 + `@vitest/coverage-v8` (umbral 80% líneas), `@testcontainers/postgresql` ^10.28, `eslint` ^9 + `typescript-eslint` ^8.13, `prettier` ^3.3, `lefthook` ^1.8 (inactivo), `@types/node` ^22, `@types/pg` ^8.11.

### Test Coverage

- **Test Directories**: `apps/api/tests/unit/{api,domain,helpers}`, `apps/api/tests/integration/{…,helpers}`, `apps/api/tests/fixtures`, `apps/api/test/audit`, `packages/scheduling/src/scheduling/*.test.ts`.
- **Test Frameworks**: Vitest 2.1 (proyectos `unit`, `integration`, `audit`; workspace raíz).
- **Coverage Config**: presente — `@vitest/coverage-v8`, umbral `lines: 80` en `apps/api/vitest.config.ts` (regla de equipo, "never lowered"); provider v8 también en scheduling.
- Estrategia: API tests con `fastify.inject` + stub de auth; dominio con fakes y reloj inyectable; integración con PostgreSQL 16 real vía testcontainers; audit contra `DATABASE_URL` externo (falla si falta).

### Code Quality Indicators

- **Linting**: ESLint 9 flat + typescript-eslint recommended (`no-unused-vars` con `argsIgnorePattern '^_'`, `consistent-type-imports`); Prettier (singleQuote, printWidth 100, trailingComma all, semi); scripts `lint`/`format:check`.
- **CI/CD**: ninguno en el repositorio (sin `.github/` ni pipelines); lefthook definido pero comentado.
- **Documentation**: README breve (español); JSDoc denso y con referencias a reglas (BR/SR/NFR/SD/TS/WF/AC); `.env.example` y `docker-compose.yaml` bien documentados; sin OpenAPI.

### Technical Debt Signals

- Sin CI/CD versionado; hooks de git inactivos (`lefthook.yml` comentado).
- Tabla `audit_logs` (migración 003, eventos de auth) sin escritor en código; contador `auth_audit_dropped_total` referencia un buffer de modo degradado inexistente.
- Rate limiter y caché de validación in-process por réplica (desviación BR4.4 documentada).
- `GET /metrics` sin autenticación (el compose indica atarlo a interfaz interna).
- Duplicación de lógica de zona horaria entre `packages/scheduling/src/scheduling/kernel.ts` y `apps/api/src/domain/services/businessHoursPortion.ts`.
- `apps/api/package.json` con `description` obsoleta ("AuthUnit…").
- Sin OpenAPI/spec de contrato HTTP en el repositorio.
- Credenciales y `JWT_SECRETS` de demo en `docker-compose.yaml` (documentadas como solo desarrollo).
- Orden de migraciones no secuencial por nombre (`index.ts` aplica 001, 002, 003, 005, 004, 006).
- Sin TODO/FIXME/HACK ni `eslint-disable` en el árbol fuente (verificado por búsqueda).

## Handoff Summary

- **Intent-relevant finding**: el intent `booking-frontend` implementará el frontend contra este backend como referencia de solo lectura. La superficie exacta que necesita está documentada en `api-documentation.md`: 20 endpoints (2 auth públicos, 6 de salas incluida disponibilidad, 4 de reservas, 8 de configuración/auditoría, 4 de salud/métricas), autenticación Bearer JWT HS256 (access 15 min / refresh 7 días con rotación), errores RFC 7807 en `application/problem+json` con extensiones (`errors`, `blockingBookings`, `conflictingBooking`, `suggestions`), cabecera `Idempotency-Key` obligatoria en `POST /bookings` (UUID; replay → 200, payload distinto → 409), timestamps de reserva en formato minuto `YYYY-MM-DDTHH:MM:00(.mmm)Z`, rate limit por usuario con cabeceras `X-RateLimit-*` (por defecto 10/60 s) y paginación `page`/`pageSize` (tope 100). Dos condiciones de despliegue que condicionan el frontend: **no hay CORS** en la API (el modelo previsto es el proxy nginx `/api/` mismo-origen del compose del SPA, red compartida `meeting-room-booking-net`) y **no hay endpoint de registro** (usuarios sembrados: `admin-001/admin@demo.local/Admin1234!`, `emp-001/empleado@demo.local/Empleado1234!`). Los roles son `employee`/`admin` y llegan en `user.role` de login/refresh y en las respuestas que exponen identidad.
- **Risks / follow-up**:
  - `GET /metrics` está expuesto sin auth y sin CORS el navegador no lo necesitará, pero el frontend no debe asumir rutas no documentadas aquí: todo lo registrado en Fastify está en `api-documentation.md` (incluye 404 problem+json para rutas desconocidas).
  - El orden `created_at DESC, booking_id` del listado de reservas y la paginación clamped son parte del contrato observable del frontend.
  - La cancelación es idempotente (segundo DELETE → 200) y el motivo es inmutable: la UI no debe permitir editarlo tras la primera cancelación.
  - Los 401 siempre usan el cuerpo genérico `Authentication failed`: el frontend no puede distinguir credenciales inválidas de cuenta bloqueada por la respuesta (diferenciarlo requeriría cambios en el backend).
  - La tabla `audit_logs` de eventos de auth no tiene escritor hoy: cualquier funcionalidad futura de "actividad de usuario" no debe apoyarse en ella sin verificar.
  - La sintaxis de `suggestions`/`conflictingBooking` del 409 de solapamiento ya trae horas alternativas listas para la UI de reagendado.
