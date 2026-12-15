# Resultados de Build y Test — Frontend Meeting Room Booking

> Etapa: build-and-test (obra sin Unidades). Ejecutado 2026-12-15. Todos los comandos se corrieron tal cual desde la raíz del workspace (ver `build-instructions.md`).

## Estado del build

| Comando | Resultado |
|---|---|
| `npm --prefix repos/meeting-room-booking-view run build` (tsc --noEmit + vite build) | **Éxito** (exit 0): 71 módulos, `dist/index.html` 0.83 kB, CSS 17.81 kB, JS 253.61 kB (gzip 74.09 kB) |
| `npm --prefix repos/meeting-room-booking-view run typecheck` | Cubierto por el build (`tsc --noEmit` en el script `build`); sin errores |

## Resultados de pruebas

- **Unitarias/integración (Vitest + jsdom)**: `npm --prefix repos/meeting-room-booking-view run test` → **10 archivos, 88 pruebas, todas en verde** (0 fallos, 0 omitidas). Duración ≈ 11 s. Evidencia: salida del comando (10 passed / 88 passed).
  - Nota de entorno: estas pruebas corren en jsdom (emulador de DOM en Node). Son evidencia unitaria/de integración, **no** de navegador: el comportamiento de navegador se validó aparte en un motor real (ver matriz).
- **E2E pila real (Chromium real vía Playwright)**: pila levantada con `docker compose --project-directory repos/meeting-room-booking-app up -d --build` (Postgres 16 + migraciones + seed + API :3000 + SPA nginx :5173, red `meeting-room-booking-net`).
  - `GET http://localhost:3000/health` → 200; `GET http://localhost:5173/` → 200; **`GET http://localhost:5173/api/health` → 200** con JSON real `{"status":"ok","checks":{"process":"ok","database":"ok"}}` → el proxy elimina el prefijo `/api` correctamente (suposición del build confirmada contra la API real).
  - Flujo principal contra la API real desde el navegador (origen único :5173): login empleado (`empleado@demo.local`) → búsqueda de disponibilidad mié 2026-12-16 10:00–11:00 (resultados reales) → reserva `POST /api/bookings` → **201** con `Idempotency-Key` → mis reservas → cancelación con confirmación → toast. Después: logout, login admin (`admin@demo.local`) → enrutado a `/admin/rooms` (acceso por rol).
  - Evidencia: `evidence/e2e-real-log.txt` + 8 capturas PNG (`evidence/e2e-01…e2e-08`) en un motor de navegador real (Chromium/Playwright).
  - Pila parada al terminar (`docker compose down`); el volumen `db-data` se conservó (contiene datos demo de talleres anteriores: salas "Sala Test", "Sala vip pro max 5g plus", "TRe").
- **Cobertura**: sin umbral de cobertura definido para esta obra (Testing Contract, estrategia Minimal); ningún comando de cobertura configurado. Nada que medir.
- **Errores**: ninguno. No hubo fallos de comando ni reintentos; no corresponde `## Loop-Back Log` (no se disparó la escalera de fallos).

## Matriz de verificación de objetivos (final)

| Target ID | Fuente | Esperado | Actual | Evidencia | Etapa propietaria | Veredicto |
|---|---|---|---|---|---|---|
| TC-VOLUME | `code-generation-plan.md` § Testing Contract · obligations.strategy_volume | 1 prueba verificable por requisito FR1–FR10 + suelo happy-path por componente | Suite cubre FR1–FR10 (los nombres de prueba los citan) + happy-path por componente; 88 pruebas en 10 archivos | Salida del run: 10 files / 88 tests passed; `tests/screens/*.test.tsx` | build-and-test | **Met** |
| TC-ORDERING | `code-generation-plan.md` § Testing Contract · plan_profile.methodology | test-after: implementar capa → escribir y ejecutar sus pruebas | Verificado: humo del runner en verde antes de la primera prueba; pruebas por capa tras su implementación | `code-generation/code-summary.md`; `code-generation/unit-test-instructions.md` | build-and-test | **Met** |
| TC-FLOOR | `code-generation-plan.md` § Testing Contract · obligations.scope_floor | La suite existente permanece en verde | 88/88 en verde (única suite del repo; no existía suite previa) | Salida del run | build-and-test | **Met** |
| NFR3.1 | `requirements.md` | El proyecto compila y sus pruebas son satisfactorias | Build exit 0 (tsc + vite) y 88/88 en verde | Salidas de build y test de esta etapa | build-and-test | **Met** |
| NFR3.2 | `requirements.md` | Flujos principales validados E2E contra la API real + comportamiento responsive | Flujo completo login→disponibilidad→reserva(201)→cancelación + rol admin, en Chromium real contra la pila real :5173; responsive 375×812 capturado en Chromium real | `evidence/e2e-real-log.txt`; `evidence/e2e-*.png`; `repos/meeting-room-booking-view/docs/visual-validation/app-12a/12b` | build-and-test | **Met** |
| NFR2.1 | `requirements.md` | HTTP JSON bajo `/api/*` mismo-origen (proxy nginx) | Proxy confirmado contra la API real (`/api/health` → 200 con JSON real; login/rooms/bookings/cancel todo por `:5173/api/*`) | `evidence/e2e-real-log.txt`; `repos/meeting-room-booking-view/nginx.conf` | build-and-test | **Met** |
| NFR2.2 | `requirements.md` | Todo el código del frontend vive solo en `meeting-room-booking-view` | Solo ese repo cambió; backend y `./uiux/` intactos | `git -C repos/meeting-room-booking-view status` (solo archivos nuevos del SPA); sin cambios en backend/uiux | build-and-test | **Met** |
| NFR1.1 | `requirements.md` | Fidelidad visual pantalla a pantalla con `./uiux/` | 17 estados capturados a 1280×1024 en Chromium real y comparados iterativamente contra las 9 referencias de diseño; discrepancias corregidas durante la generación | `repos/meeting-room-booking-view/docs/visual-validation/` (34 PNG + `capture-log.txt`) | build-and-test | **Met** |
| NFR1.2 | `requirements.md` | Estados hover/focus/active/disabled y responsive según diseños; tokens centralizados | Tokens en `src/styles/tokens.css`; estados y responsive en `src/styles/base.css`; capturas responsive reales | `src/styles/tokens.css`; `src/styles/base.css`; `docs/visual-validation/app-12*.png` | build-and-test | **Met** |
| NFR1.3 | `requirements.md` | Fidelidad verificada comparando capturas con Playwright/navegador | Arnés `scripts/capture.mjs` (Chromium real) generó las capturas y el log de comparación | `scripts/capture.mjs`; `docs/visual-validation/capture-log.txt` | build-and-test | **Met** |
| TC-CI | `aidlc-state.md` (Stages to Skip: ci-pipeline) | Ejecución de pruebas en CI antes de merge | El plan no ejecuta CI Pipeline y el Testing Contract no contiene obligación de CI | `aidlc-state.md` § Scope Configuration | — | **N/A** — el plan no ejecuta CI Pipeline (etapa ci-pipeline en SKIP; el contrato no la exige) |

Dónde corrió cada comprobación de navegador: **todas** las comprobaciones de comportamiento de navegador (flujo E2E, capturas de fidelidad, responsive) corrieron en un motor de navegador real (Chromium, controlado por Playwright). Ningún objetivo de navegador se declaró cubierto solo con Node o jsdom.

## Limitaciones conocidas

- La comparación visual es evidencia de captura (Chromium real) revisada durante la generación; no hay diff automático de píxeles.
- Sin etapa de CI en este plan: las pruebas se ejecutan localmente (ver TC-CI, N/A).
- La pila compose se paró tras la validación; para relanzarla: `docker compose --project-directory repos/meeting-room-booking-app up -d --build` (el volumen con datos demo se conservó).
