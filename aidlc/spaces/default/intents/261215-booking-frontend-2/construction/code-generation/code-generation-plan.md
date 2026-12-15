# Plan de Generación de Código — Frontend Meeting Room Booking (`meeting-room-booking-view`)

## Summary

- Builds: SPA React + Vite + TypeScript en `repos/meeting-room-booking-view` con las 9 pantallas de `./uiux/` más las 2 pantallas de configuración nuevas (festivos y límite de tasa), cliente API real sobre `/api/`, sesión con renovación silenciosa y acceso por rol
- Touches: solo `repos/meeting-room-booking-view/` (fuente, pruebas, `package.json`, `vite.config.ts`, `Dockerfile`, `nginx.conf`); no se toca el backend ni `./uiux/`
- Tests: ~15 pruebas unitarias (Vitest + Testing Library), una por requerimiento FR1–FR10 más casos de error/límite, más validación visual con Playwright contra los diseños

## Contrato de pruebas (Testing Contract)

- Metodología: **test-after** (implementar cada capa, luego escribir y ejecutar sus pruebas); estrategia **Minimal** (una prueba verificable por requerimiento, suelo de happy-path por componente); la suite existente debe permanecer verde. Sin umbral de cobertura definido para esta obra.
- Rendido por `aidlc engine testing-posture render` (contrato `sha256:86d6b7c7…d5bc`); es autoridad para la construcción.

## Stack y decisiones

- **Stack**: Vite + React 18 + TypeScript. Sin librería de UI: los estilos se portan del HTML/CSS de `./uiux/` con los tokens centralizados en variables CSS. Router: React Router. Cliente HTTP: `fetch` con envoltorio propio.
- **Pantallas** (11): las 9 de `./uiux/stitch_sistema_de_reserva_de_salas/` + Festivos (nueva) + Límite de tasa (nueva), estas dos siguiendo el design system existente (decisión Q1).
- **Diferencias diseño↔API ya resueltas en la entrevista**: Q1 → pantallas nuevas de festivos y límite de tasa; Q2 → se muestran IDs de empleado (la API no expone nombres); Q3 → renovación silenciosa del token con estado "Sesión expirada" solo si el refresh falla.
- **Pendiente conocido**: rutas y payloads exactos se toman del CodeKB del backend (`aidlc/spaces/default/codekb/meeting-room-booking-app/`); si el contrato real difiere de esta tabla, manda el contrato (no se inventan endpoints).

### Pantalla ↔ archivo ↔ endpoint

| # | Pantalla | Diseño de referencia | Implementación | Endpoints |
|---|---|---|---|---|
| 1 | Iniciar sesión | `uiux/.../1._iniciar_sesi_n/code.html` | `src/screens/login/LoginPage.tsx` | `POST /auth/login`, `POST /auth/refresh` |
| 2 | Buscar disponibilidad | `uiux/.../2._buscar_disponibilidad_empleado/code.html` | `src/screens/availability/AvailabilityPage.tsx` | consulta de disponibilidad por rango |
| 3 | Catálogo y detalle de sala | `uiux/.../3._cat_logo_y_detalle_de_sala/code.html` | `src/screens/rooms/CatalogPage.tsx`, `RoomDetailPage.tsx` | `GET /rooms`, `GET /rooms/{id}` |
| 4 | Confirmar reserva | `uiux/.../4._confirmar_reserva/code.html` | `src/screens/booking/ConfirmBookingPage.tsx` | `POST /bookings` (cabecera `Idempotency-Key`) |
| 5 | Mis reservas y detalle | `uiux/.../5._mis_reservas_y_detalle/code.html` | `src/screens/my-bookings/MyBookingsPage.tsx`, `BookingDetailPage.tsx` | `GET /bookings`, `GET /bookings/{id}`, cancelación |
| 6 | Gestión de salas (admin) | `uiux/.../6._gesti_n_de_salas_admin/code.html` | `src/screens/admin/rooms/RoomAdminPage.tsx` | crear/actualizar/desactivar salas |
| 7 | Todas las reservas (admin) | `uiux/.../7._todas_las_reservas_admin/code.html` | `src/screens/admin/bookings/AllBookingsPage.tsx` | `GET /bookings` (filtro por empleado), cancelación admin |
| 8 | Auditoría (admin) | `uiux/.../8._auditor_a_admin/code.html` | `src/screens/admin/audit/AuditPage.tsx` | `GET /audit` |
| 9 | Horario laboral (admin) | `uiux/.../9._horario_laboral_admin/code.html` | `src/screens/admin/config/BusinessHoursPage.tsx` | `GET/PUT /config/business-hours` |
| 10 | Festivos (admin, nueva) | design system de `./uiux/` | `src/screens/admin/config/HolidaysPage.tsx` | `GET/POST/PUT/DELETE /config/business-hours/holidays` |
| 11 | Límite de tasa (admin, nueva) | design system de `./uiux/` | `src/screens/admin/config/RateLimitPage.tsx` | `GET/PUT /config/rate-limit` |

## Assumptions

- El stack previamente definido no especifica framework en disco (escaneo del workspace: npm/TypeScript; el despliegue del backend documenta nginx sirviendo el SPA con proxy `/api/`); se usa Vite + React 18 + TypeScript para cumplir CON1. Este paso lo decide la persona al aprobar el plan.

## Pasos

### Step 1 — Estructura del proyecto y configuración de producción (esqueleto) — CON1, NFR1.2

- [x] Scaffold Vite + React + TypeScript en `repos/meeting-room-booking-view`: `package.json`, `vite.config.ts`, `tsconfig.json`, `index.html`, `.gitignore`, `src/main.tsx`, `App.tsx` con React Router y rutas base
- [x] Tokens del Design System centralizados: `src/styles/tokens.css` (colores, tipografía, espaciados, radios, sombras) + `base.css` extraídos de los `code.html` de `./uiux/`
- [x] README del repo: sin cambios (es del proyecto)

### Step 2 — Runner de pruebas y comando exacto — contrato de pruebas

- [x] Configurar Vitest + `@testing-library/react` + `jsdom` (sección `test` de `vite.config.ts`) y dejar en verde una prueba de humo; registrar el comando exacto en `unit-test-instructions.md` y verificarlo antes de la primera prueba

### Step 3 — Modelo de datos del cliente (tipos) — FR2–FR9

- [x] Tipos TypeScript espejo de los esquemas del backend: `User`, `Room`, `Booking`, `AuditEntry`, payloads de configuración (horario laboral, festivos, límite de tasa) y de disponibilidad, con estados y campos según el CodeKB
- [x] Verificación de la capa: `tsc --noEmit` en verde

### Step 4 — Acceso a datos: cliente API — FR10.1, NFR2.1

- [x] `src/api/client.ts`: envoltorio `fetch` con base `/api/`, cabecera `Authorization: Bearer`, `Idempotency-Key` en `POST /bookings`, mapeo de errores RFC 7807 (`problem+json`) a errores tipados, sin reintentos automáticos de escritura
- [x] Pruebas después de implementar: ruta feliz + 401 + error `problem+json` (≥2 casos de error por archivo)

### Step 5 — Lógica de negocio del cliente — FR1.2, FR1.3, FR4.2, FR7.2

- [x] Contexto de sesión: login/logout, roles (`employee`/`admin`) desde la respuesta de login, almacenamiento de tokens, renovación silenciosa vía `POST /auth/refresh` con rotación, estado "Sesión expirada" solo si el refresh falla (Q3)
- [x] Lógica de presentación de conflictos: 409 con reserva en conflicto y hasta 3 sugerencias → modelo para la UI (US4.5)
- [x] Pruebas después de implementar: refresh exitoso, refresh fallido → sesión expirada, bloqueo de rol

### Step 6 — Servicios por recurso (capa de endpoint del cliente) — FR2–FR9

- [x] `src/api/`: `authApi`, `roomsApi`, `availabilityApi`, `bookingsApi`, `configApi` (horario laboral, festivos, límite de tasa), `auditApi`, con parámetros de paginación y filtros según el contrato del backend
- [x] Pruebas después de implementar: contrato feliz por recurso (rooms/bookings/config/audit) con `fetch` simulado

### Step 7a — Layout principal + pantalla representativa + validación visual temprana — NFR1.1, NFR1.3, FR1.1

- [x] Layout principal (sidebar/navbar y navegación por rol) y pantalla de inicio de sesión con sus estados (incluido "Sesión expirada" con botón "Volver a ingresar")
- [x] `data-testid` en elementos interactivos
- [x] Captura Playwright de la pantalla a dimensiones de referencia y comparación con `1._iniciar_sesi_n/code.html`; corregir discrepancias antes de extender

### Step 7b — Pantallas de empleado — FR2, FR3, FR4, FR5

- [x] Buscar disponibilidad (franjas laborales devueltas por la API; 400 de rango no laborable → mensaje de error) — FR3
- [x] Catálogo y detalle de sala — FR2
- [x] Confirmar reserva (creación con `Idempotency-Key`; 409 muestra conflicto y sugerencias; validación de horario laboral/festivos) — FR4
- [x] Mis reservas y detalle; cancelación propia con confirmación previa (no-op repetido sin error) — FR5
- [x] Estados de carga, vacío, error y confirmaciones en todas (FR10.2); `data-testid`

### Step 7c — Pantallas de administración — FR6, FR7, FR8, FR9, FR10.2

- [x] Gestión de salas: crear/actualizar/desactivar (409 con reservas no terminadas → mensaje) — FR6
- [x] Todas las reservas: listado paginado, filtro por empleado (muestra y filtra por ID según Q2), cancelación admin — FR7
- [x] Auditoría: pista paginada y filtrable (`BookingCreated`/`BookingCancelled`) — FR8
- [x] Horario laboral: días, hora de apertura/cierre, zona horaria — FR9.1
- [x] Festivos (pantalla nueva, design system `./uiux/`): alta/edición/baja de festivos — FR9.2
- [x] Límite de tasa (pantalla nueva, design system `./uiux/`): configuración por usuario — FR9.3
- [x] Estados de carga, vacío, error y confirmaciones; `data-testid`

### Step 8 — Pruebas de requerimiento (suite Minimal completa) — FR1–FR10, NFR3.1

- [x] Suite final: una prueba verificable por requerimiento FR1–FR10 + happy-path por componente (~15 en total), cada archivo con ruta feliz y ≥2 casos de error/límite
- [x] `npm --prefix repos/meeting-room-booking-view run test` en verde

### Step 9 — Configuración de build y entorno — CON1, NFR2.1, NFR2.2

- [x] `Dockerfile` + `nginx.conf` del SPA (assets estáticos + proxy `/api/` hacia la API, origen `http://localhost:5173`) en `repos/meeting-room-booking-view`
- [x] `npm run build` de producción en verde

### Step 10 — Validación visual completa — NFR1.1, NFR1.3, NFR3.2

- [x] Capturas Playwright de cada pantalla implementada (dimensiones de referencia) y comparación con su diseño de `./uiux/`; corregir discrepancias de forma iterativa
- [x] Verificación de los flujos principales (login → disponibilidad → reserva → cancelación) y comportamiento responsive

### Step 11 — Resumen y trazabilidad (registro del workflow)

- [ ] `code-summary.md` (archivos, decisiones, pruebas no ejecutadas con motivo) y `traceability.json` — los escribe el workflow tras la construcción

## Notas

- Los archivos previos del repo frontend (README) quedan intactos; este trabajo crea todo lo demás dentro de `repos/meeting-room-booking-view/`.
- Nada se escribe fuera de `repos/meeting-room-booking-view/` salvo los artefactos de registro del workflow.

## Testing Contract

```json
{
  "version": 1,
  "methodology": "test-after",
  "source": "team",
  "ordering": "implement → test",
  "scope": "express",
  "test_strategy": "minimal",
  "project_type": "brownfield",
  "applicable_notes": [
    {
      "layer": "org",
      "text": "We treat tests as a first-class deliverable in every Bolt. The specific\nmethodology (TDD, BDD, ATDD, or classic test-after) is affirmed at\npractices-discovery and recorded in `team.md` under this heading with explicit\n`Methodology` and `Ordering` fields; Code Generation resolves those fields\nindependently from coverage, tooling, and scope notes.\n\nWhen no posture has been affirmed, our default per scope is:\n- **Methodology**: test-after\n- **Ordering**: implement each applicable testable layer, then write and run\n  that layer's tests.\n- `mvp`, `enterprise`, `feature`, `infra` add an 80% line-coverage\n  floor and CI execution before merge.\n- `bugfix`, `security-patch` add a targeted regression for the specific\n  bug/vulnerability and require the existing suite to remain green.\n- `express` uses the Minimal strategy: requirement-driven unit tests (one per\n  requirement, with a happy-path floor per component); existing tests remain\n  green.\n- `poc`, `refactor`, `workshop`, `classic` add no extra new-test floor and require the\n  existing suite to remain green.\n\nThe active `Test Strategy` still applies in every scope and determines test\nvolume/types. Scope floors are additive; they never reduce or replace the\nselected strategy.\n\nBuild and Test verifies defined coverage floors and affirmed quality targets;\nthey may not be weakened to make a step pass.\n\nAffirm a stricter posture in `team.md` if the team commits to one."
    },
    {
      "layer": "team",
      "text": "**Org default for `workshop` scope**:\n- **Methodology**: test-after\n- **Methodology evidence**: implement each applicable testable layer, then write and run that layer's tests\n- **Ordering**: implement → test\n- **Scope floors**: `poc`, `refactor`, `workshop`, `classic` add no extra new-test floor; existing suite must remain green\n\n**Team's previously affirmed practice** (team.md):\n- **Methodology**: TDD for domain layer, test-after for adapters/infrastructure\n- **Coverage**: 80% line coverage floor project-wide (additive to selected Test Strategy)\n- **Mutation testing**: Not required for workshop scope\n\n**Affirmed for this project** — **TDD for domain layer, test-after for adapters; 80% line coverage project-wide**:\n\n- **Methodology**: TDD (test-first) for domain layer (booking logic, overlap prevention, cancellation rules); test-after for adapters (database, HTTP, external services)\n- **Methodology evidence**: Write failing test for domain rule → implement minimal code to pass → refactor; for adapters, implement integration then write contract/integration tests\n- **Ordering**: For domain layer: test → implement → refactor. For adapters: implement → test.\n- **Coverage**: 80% line coverage minimum project-wide (additive to selected Test Strategy). Existing test suite must remain green on every merge.\n- **Mutation testing**: Not required for workshop scope.\n\n**Rationale**: The team affirmed this hybrid posture. The domain layer (overlap prevention, cancellation rules) benefits from TDD for correctness; adapters are integration-heavy and suit test-after. 80% coverage floor ensures quality even for workshop scope.\n\n---"
    }
  ],
  "obligations": {
    "strategy": "minimal",
    "strategy_volume": [
      "One verifiable test per requirement at the narrowest effective level.",
      "At least one happy-path unit test per component.",
      "Unit tests are the default; a bugfix/security scope floor may require an integration or E2E regression when that is the narrowest level that reproduces the defect."
    ],
    "scope_floor": [
      "Keep the existing test suite green.",
      "This scope adds no extra new-test floor beyond the selected test strategy."
    ],
    "combination_rule": "Apply every selected-strategy obligation and every scope-floor obligation; neither replaces the other, and a targeted scope regression may add the narrowest necessary test type beyond the strategy default."
  },
  "plan_profile": {
    "methodology": "test-after",
    "runner_step": "Verify the existing test runner/configuration and record the exact unit-scoped command.",
    "runner_ready_before_first_test": true,
    "testable_layers": [
      "Data model / database behavior",
      "Repository / data access",
      "Business logic",
      "API / endpoint",
      "Frontend behavior"
    ],
    "steps": [
      "Project structure and production configuration skeleton.",
      "Verify the existing test runner/configuration and record the exact unit-scoped command.",
      "Data model / database behavior - implement.",
      "Data model / database behavior - write and run its tests after implementation.",
      "Repository / data access - implement.",
      "Repository / data access - write and run its tests after implementation.",
      "Business logic - implement.",
      "Business logic - write and run its tests after implementation.",
      "API / endpoint - implement.",
      "API / endpoint - write and run its tests after implementation.",
      "Frontend behavior - implement.",
      "Frontend behavior - write and run its tests after implementation.",
      "Environment/build configuration.",
      "Documentation and traceability."
    ]
  },
  "input_sha256": "sha256:2b864bfb61b217093d752b1bf7ee0bbfc7ceb3a95a3f07c8e99e224b236aa102",
  "contract_sha256": "sha256:86d6b7c7fd651752c3ea3201002016145b3c13d98097f9f3d1eff14d6d05d5bc"
}
```
