# Code Quality Assessment — meeting-room-booking-app

> Calidad de código: tests, cobertura, linting, CI/CD, documentación y deuda técnica. Escaneo del 2026-12-15.

## Test Coverage

- **Framework**: Vitest ^2.1.0 con workspace raíz (`vitest.workspace.ts`) y tres proyectos nombrados en `apps/api/vitest.projects.ts`: `unit` (`tests/unit/**/*.test.ts`), `integration` (`tests/integration/**/*.test.ts`) y `audit` (`test/audit/**/*.test.ts`).
- **Inventario**: 5 suites de API (`authApi`, `availabilityApi`, `bookingsApi`, `configApi`, `roomsApi`), 6 de dominio (`authService`, `availabilityService`, `bookingService`, `configService`, `roomService`, `tokenService`), 4 helpers/fakes in-memory, 6 suites de integración (`migrations`, `repositories`, `roomsDataModel`, `roomsRepository`, `bookingDataModel`, `bookingRepository`) y 3 de auditoría (`audit.service`, `audit.repository`, `audit.routes`); más 4 suites del kernel (`checkOverlap`, `computeAvailability`, `validateBusinessHours`, `types`).
- **Estrategia observable**: API tests con `fastify.inject` (sin red) y auth stubeado en la frontera `AuthServiceV1`; dominio con fakes in-memory de repositorios y reloj inyectable; integración con contenedor PostgreSQL 16 real (testcontainers, un contenedor por fichero, `truncateAll` entre tests); auditoría contra un PostgreSQL externo vía `DATABASE_URL` (falla si no está configurada — nunca stub).
- **Coverage**: `@vitest/coverage-v8` con umbral `lines: 80` configurado en `apps/api/vitest.config.ts` (`include: src/**, migrations/**`) — el comentario lo declara regla de equipo medida por Build and Test, "never lowered". `packages/scheduling/vitest.config.ts` activa coverage v8 sin umbral propio.
- **Comando**: `npm test` en raíz; `test:unit` / `test:integration` / `test:coverage` por paquete. Los tests de integración y audit requieren Docker/BD (documentado en `lefthook.yml` y `test/audit/helpers.ts`).

## Linting & Formatting

- **ESLint 9 flat config** (`eslint.config.js`) + `typescript-eslint` recommended; reglas añadidas: `no-unused-vars` (error, ignora `_`), `consistent-type-imports` (error). Ignora `dist/`, `node_modules/`, `coverage/`.
- **Prettier** (`prettier.config.js`): `singleQuote`, `printWidth: 100`, `trailingComma: 'all'`, `semi: true`; scripts `format`/`format:check` en `apps/api`.
- **Lefthook** (`lefthook.yml`): pre-commit (lint + format + typecheck) y pre-push (unit tests) definidos pero **íntegramente comentados** — los hooks no se ejecutan.

## CI/CD

- **No hay pipelines en el repositorio**: sin `.github/`, sin `circleci`, sin `jenkins`, sin `azure-pipelines` (verificado con búsqueda). La única automatización documentada es el compose local y el comentario de lefthook que menciona "CI/Build-and-Test" como destino de los tests de integración.

## Documentation Quality

- **README.md** (español): estructura del monorepo y comandos — breve pero útil.
- **JSDoc denso y de alta calidad**: prácticamente cada archivo y método documenta intención, regla de negocio de origen (BR1.x, SR4.1, NFR2.x, SD1.x, TS1.x, WF2.x, ACx.x.z) y decisiones de diseño. Los comentarios registran desviaciones (p. ej. BR4.4 aplicado en el app-edge en vez del gateway) y razones de decisiones (Q1=A, Q6=A).
- **`.env.example`** documentado campo a campo con sus reglas. `docker-compose.yaml` con encabezado operativo extenso (uso, usuarios demo, advertencias).
- **Deuda documental menor**: `apps/api/package.json` conserva `"description": "AuthUnit …"` aunque el paquete ya contiene todos los módulos (auth, rooms, booking, audit).

## Code Quality Indicators (rápido)

| Indicador | Valoración | Evidencia |
|---|---|---|
| Claridad de nombres | Buena | Entidades/servicios/métodos autodescriptivos (`recordFailedLogin`, `findUnendedBookings`, `inHoursPortions`) |
| Tamaño de funciones | Buena | Servicios descompuestos; los ficheros mayores son `kernel.ts` (522 líneas, un solo módulo por decisión Q1) y `BookingService.ts` (398) |
| Manejo de errores | Buena | Taxonomías tipadas por Unit, mapeo RFC 7807, pool con `on('error')` logueado, sin excepciones tragadas detectadas |
| Presencia de tests | Buena | Happy path y errores cubiertos por proyecto `unit`; persistencia cubierta por `integration` |
| Duplicación | Aceptable | `wallParts`/`localToEpochMs`/`parseHHMM` duplicados entre `packages/scheduling/src/scheduling/kernel.ts` y `apps/api/src/domain/services/businessHoursPortion.ts` (el docstring lo justifica: "same approach as the scheduling kernel"); lógica `requireAdmin` repetida en `routes/rooms.ts` y `routes/config.ts` |
| Código muerto | Parcial | Tabla `audit_logs` (migración 003) sin escritor en código; contador `auth_audit_dropped_total` referencia un buffer inexistente |

## Technical Debt Signals

1. **Sin CI/CD en el repo** — lint/typecheck/tests dependen de ejecución manual o de infraestructura externa no versionada aquí.
2. **Git hooks inactivos** — `lefthook.yml` comentado; el comentario explica que los tests de integración "stay in CI/Build-and-Test", pero esa pieza no está en el repo.
3. **`audit_logs` (auth) sin implementación** — la migración 003 crea la tabla y la métrica `auth_audit_dropped_total` menciona un "degraded-mode ring buffer" (SD3.3) que no existe en el código; los eventos de auth (UserLogin, TokenRefresh…) no se persisten hoy.
4. **Rate limiter por réplica** — Map en memoria (`bookingRateLimit.ts`), coherente con despliegue de una instancia pero no distribuido (desviación BR4.4 ya documentada).
5. **`GET /metrics` sin autenticación** — registrado en `routes/index.ts`; el compose indica atarlo a una interfaz interna en despliegue.
6. **Credenciales de demo en el compose** — `Admin1234!`/`Empleado1234!` y `JWT_SECRETS` con valor por defecto de desarrollo; documentado como "dev credentials only", con sobrescritura por entorno no desechable.
7. **Descripción de paquete obsoleta** en `apps/api/package.json` (solo menciona AuthUnit).
8. **Duplicación de lógica de zona horaria** entre kernel y `businessHoursPortion.ts` (mantenimiento dual de la conversión DST).
9. **Sin OpenAPI/spec de contrato** — el contrato HTTP solo vive en el código (relevante para el frontend).
10. **Orden de migraciones no secuencial por nombre** — `migrations/index.ts` aplica 001, 002, 003, **005**, **004**, 006 (correcto para dependencias, pero sorprendente frente al nombre de fichero).

## Observaciones positivas relevantes

- Seguridad cuidada: SQL parametrizado en todo el módulo, identificador de tabla validado, redacción de logs, mensajes de error genéricos no enumerables, privilegios mínimos del rol de app sobre `audit_log`, secretos solo por entorno.
- Concurrencia real resuelta en la BD (constraint de exclusión) y no solo en lógica de aplicación.
- Idempotencia de extremo a extremo (creación y cancelación) con semántica HTTP bien definida.
