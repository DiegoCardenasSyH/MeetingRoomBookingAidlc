# Resumen de Código — Frontend Meeting Room Booking (`meeting-room-booking-view`)

> Etapa: code-generation (obra sin Unidades, zero-Unit). Stack: Vite + React 18 + TypeScript. Todo el código vive en `repos/meeting-room-booking-view/`; el backend y `./uiux/` no fueron tocados. Sin commits en git (el repositorio quedó con los archivos sin confirmar, working tree del workspace intacto salvo el repo frontend).

## Archivos creados

**Scaffold y configuración (Pasos 1, 9)**
- `package.json`, `package-lock.json`, `tsconfig.json`, `vite.config.ts` (Vitest jsdom; proxy de desarrollo y preview `/api` con reescritura de prefijo), `index.html`, `.gitignore`, `.dockerignore`
- `Dockerfile` (multi-etapa node:20 → nginx:1.27) y `nginx.conf` (estáticos del SPA + proxy `/api/`)

**Design system (Paso 1)**
- `src/styles/tokens.css` — paleta, radios, espaciados y sombras exactos del tema de `./uiux/` como variables CSS
- `src/styles/base.css` — escala tipográfica, botones, campos, tablas, badges, alertas, sidebar, diálogos, paginación, responsive

**Modelo de datos (Paso 3)**
- `src/types/api.ts` — espejos de todos los esquemas del backend (User, Room, Booking, AuditEntry, BusinessHours/Holidays/RateLimit, Availability, extensiones RFC 7807)

**Cliente API (Pasos 4 y 6)**
- `src/api/client.ts` — envoltorio `fetch` con base `/api/`, `Authorization: Bearer`, `Idempotency-Key` (UUID) automática en `POST /bookings`, mapeo `problem+json` → `ApiError` tipada, un único reintento de renovación silenciosa ante 401, sin reintentos de escritura
- `src/api/errorTypes.ts`; servicios `src/api/{auth,rooms,availability,bookings,config,audit}.ts` con paginación y filtros según contrato

**Sesión y lógica de negocio (Paso 5)**
- `src/session/tokens.ts` (localStorage + decodificado de exp JWT), `src/session/refresh.ts` (rotación single-flight), `src/session/SessionContext.tsx` (estados boot/anónimo/autenticado/expirado, refresco proactivo)
- `src/lib/conflicts.ts` (409 → modelo de UI), `src/lib/tz.ts` (conversión pared↔UTC con precisión de minuto, formato es)

**UI (Pasos 7a–7c)**
- Componentes: `src/components/{Icon,Badge,Modal,PageState,Pagination,Sidebar,guards,bookingStatus}.tsx`
- Hooks: `src/hooks/{useBusinessHours,useRoomNames}.ts`
- 14 pantallas: `src/screens/login/LoginPage.tsx`, `src/screens/availability/AvailabilityPage.tsx`, `src/screens/rooms/{CatalogPage,RoomDetailPage}.tsx`, `src/screens/booking/ConfirmBookingPage.tsx`, `src/screens/my-bookings/{MyBookingsPage,BookingDetailPage}.tsx`, `src/screens/admin/rooms/RoomAdminPage.tsx`, `src/screens/admin/bookings/AllBookingsPage.tsx`, `src/screens/admin/audit/AuditPage.tsx`, `src/screens/admin/config/{BusinessHoursPage,HolidaysPage,RateLimitPage}.tsx`, `src/screens/NotFoundPage.tsx` — todas con `data-testid` y estados de carga/vacío/error/confirmación
- `src/main.tsx`, `src/App.tsx` (React Router, rutas por rol)

**Pruebas (Pasos 2 y 8)** — 10 archivos, 88 pruebas, todas en verde
- `tests/smoke.test.tsx`, `tests/setup.ts`, `tests/fixtures.ts`, `tests/helpers.tsx`
- `tests/api/{client,services}.test.ts`, `tests/session/SessionContext.test.tsx`
- `tests/screens/{LoginPage,EmployeeScreens,BookingScreens,AdminScreens,AdminConfig,ApiStates}.test.tsx`

**Validación visual (Pasos 7a y 10)**
- `scripts/mock-api.mjs` (stub en memoria fiel al contrato, solo para validación), `scripts/capture.mjs` (Playwright)
- `docs/visual-validation/` — 34 capturas PNG (17 estados de la app a 1280×1024, 2 responsive a 375×812, 9 referencias de diseño, `capture-log.txt`)

`README.md` del repo quedó intacto. Sin `source-manifest.json` (obra sin Unidades).

## Decisiones clave de implementación

- **El proxy elimina `/api`**: el backend sirve `/auth/login`, `/rooms`, … sin prefijo (CodeKB), así que nginx usa `proxy_pass http://api:3000/;` y el proxy de Vite reescribe `^/api`. Descubierto durante la validación visual; **debe confirmarse contra la API real en Build and Test**.
- **Elementos de prototipo omitidos**: la barra selectora de estado del login y los botones de atajo por rol (saltan la autenticación); los valores de ejemplo pasaron a placeholders. La navegación admin muestra los ítems de empleado más la sección admin (FR1.3 "además"), incluidas las dos pantallas nuevas de Q1.
- **Robustez ante 5xx**: `ApiError.userMessage` devuelve un mensaje genérico para estado ≥ 500, de modo que los detalles internos (p. ej. hosts de BD en problem details) nunca llegan a la UI (FR10.2); los 4xx muestran el `detail`/`errors[]` orientado al usuario de la API.
- **Variantes de conflicto**: 409 con ≤3 sugerencias de franja → cuadrícula de huecos; sin sugerencias → consulta de disponibilidad en vivo con salas alternativas (datos reales; la API no incluye lista de salas en el 409).
- **IDs según Q2**: el filtro y las columnas de empleado muestran `userId`; en auditoría "Usuario" = `cancelledBy ?? userId`; nombres de sala resueltos desde el catálogo activo con fallback a `roomId` (las salas desactivadas no tienen nombre).
- **Corrección de activación en Modal**: los diálogos salen de la capa superior vía `dialog.close()` (quitar solo el atributo bloqueaba toda la página en Chromium).

## Cobertura de pruebas

- Suite: **88 pruebas en 10 archivos, todas en verde** (`npm --prefix repos/meeting-room-booking-view run test`); `typecheck` y `npm run build` en verde; puertos limpios.
- Metodología test-after respetada: runner verificado en verde con prueba de humo antes de la primera prueba de cada capa; cada archivo cubre ruta feliz y ≥2 casos de error/límite.
- Volumen superior al estimado (~15): el suelo por archivo (≥2 casos de error/límite) sobre las pruebas en capas lo exige; la cobertura FR1–FR10 y los happy-path por componente están completos.

## Pruebas escritas y no ejecutadas

- Ninguna prueba escrita quedó sin ejecutar: las 88 se ejecutaron en verde.
- Validación E2E de los flujos principales **contra la API real** no ejecutada en esta etapa: el daemon de Docker no estaba disponible en la sesión; la validación se hizo contra el stub fiel al contrato (`scripts/mock-api.mjs`). La ejecución con la pila real (backend + imagen del SPA vía docker compose) queda para Build and Test (NFR3.2).

## Desviaciones del plan

- Volumen de pruebas: 88 frente a ~15 estimadas (motivo arriba; misma estrategia Minimal, cobertura FR completa).
- Divergencias diseño↔contrato aplicadas (manda el contrato, CON3): `GET /rooms` solo lista salas activas (la fila de sala inactiva del diseño 6 no tiene API); las "alternativas" por sala ocupada de la disponibilidad no se muestran en la pantalla 2 (el diseño solo muestra "Ocupada"); el pie del login conserva el texto estático del diseño (no existe endpoint público de configuración pre-auth).
- El `docker-compose.yaml` del backend anticipa un compose en el repo del frontend (red externa); el plan no nombra ese archivo, así que **no se creó**: el despliegue independiente necesita `docker run -p 5173:80 --network meeting-room-booking-net`.
- Paso 2 pedía "registrar el comando exacto" en `unit-test-instructions.md`: el artefacto aprobado ya contiene los comandos exactos y, según las reglas de la obra, no se modificó; el comando se verificó tal como está escrito.
