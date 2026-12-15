# Requerimientos — Meeting Room Booking · Frontend (`meeting-room-booking-view`)

> **Fuente**: descripción del proyecto (`project-description.json`), respuestas de la entrevista (`requirements-analysis-questions.md`), CodeKB de `meeting-room-booking-app` y `meeting-room-booking-view`, y artefactos aprobados del intent anterior `261211-workshop-facilitar-la-re` (requerimientos, historias de usuario, reglas de negocio, contratos).
> **Trazabilidad**: los IDs de este documento están listados en `traceability.json`.

---

## Análisis de la intención

**Objetivo**: implementar el frontend SPA del sistema de reserva de salas en el repositorio `meeting-room-booking-view`, integrado con el backend ya existente, reproduciendo fielmente los diseños de `./uiux/` (fuente de verdad visual obligatoria) y usando exclusivamente datos reales de la API.

**Propuesta de valor**: una interfaz web que permite al empleado consultar salas y disponibilidad y gestionar sus reservas, y al administrador gestionar salas, todas las reservas, la auditoría y la configuración global, sin coordinación manual por chat.

**Criterios de éxito** (de la descripción del proyecto):

1. Todas las pantallas definidas implementadas, con correspondencia visual con `./uiux/`.
2. Las funcionalidades cumplen las historias de usuario y la integración con el backend es funcional.
3. La aplicación compila, las pruebas son satisfactorias y existen evidencias de la validación visual (capturas comparadas con los diseños).

**Trazabilidad con el intent anterior**: los grupos funcionales cubren las historias `US1`–`US6` del intent `261211-workshop-facilitar-la-re` (autenticación `US1.1`–`US1.3`, salas `US2.1`–`US2.5`, disponibilidad `US3.1`/`US3.2`, reservas `US4.1`–`US4.5` y `US5.1`–`US5.3`, configuración `US6.1`/`US6.2`) y las tres decisiones registradas en la entrevista: Q1 → FR9.2/FR9.3 (pantallas nuevas de festivos y límite de tasa), Q2 → FR7.2 (mostrar IDs de empleado), Q3 → FR1.2 (renovación silenciosa de sesión).

---

## Requerimientos funcionales

### FR1: Autenticación y sesión

- **FR1.1**: La aplicación permitirá iniciar sesión con ID de empleado o email y contraseña (`POST /auth/login`; upstream `US1.1`/`US1.2`), y mostrará el estado "Sesión expirada" con el botón "Volver a ingresar" del diseño cuando la sesión no sea utilizable.
- **FR1.2**: La aplicación renovará silenciosamente el access token mediante `POST /auth/refresh` (tokens con rotación); el estado "Sesión expirada" de la pantalla de login se mostrará solo cuando la renovación también falle (decisión Q3; upstream `US1.3`).
- **FR1.3**: La aplicación diferenciará el acceso por rol devuelto por la API: el empleado accede a sus pantallas (inicio de sesión, disponibilidad, catálogo, reserva, mis reservas) y el administrador además a las de administración (gestión de salas, todas las reservas, auditoría y configuración).

### FR2: Catálogo y detalle de salas

- **FR2.1**: La pantalla de catálogo listará las salas activas con su información (nombre, capacidad, ubicación) desde `GET /rooms` (upstream `US2.1`); las salas desactivadas no aparecerán.
- **FR2.2**: La pantalla de detalle de sala mostrará la información completa de una sala desde `GET /rooms/{id}` (upstream `US2.2`).

### FR3: Búsqueda de disponibilidad

- **FR3.1**: La pantalla de búsqueda de disponibilidad permitirá consultar la disponibilidad de las salas para una fecha y franja horaria, mostrando las franjas que devuelve la API (upstream `US3.1`/`US3.2`).
- **FR3.2**: Ante un rango íntegramente no laborable (la API responde 400), la aplicación mostrará el mensaje de error correspondiente sin romper la pantalla.

### FR4: Creación de reserva

- **FR4.1**: La pantalla de confirmación de reserva creará la reserva mediante `POST /bookings` enviando una cabecera `Idempotency-Key` única por intento (upstream `US4.1`).
- **FR4.2**: Ante conflicto de solapamiento (409 con la reserva en conflicto y hasta 3 huecos sugeridos), la aplicación presentará el conflicto y las alternativas que devuelve la API (upstream `US4.5`).
- **FR4.3**: La aplicación respetará la validación de horario laboral y festivos del backend, mostrando el error correspondiente si la franja solicitada no es válida.

### FR5: Mis reservas y cancelación

- **FR5.1**: La pantalla de mis reservas listará las reservas del empleado autenticado y permitirá ver su detalle (upstream `US4.2`/`US4.3`).
- **FR5.2**: El empleado podrá cancelar sus reservas antes del inicio, con confirmación previa (upstream `US5.1`); una cancelación repetida se trata como no-op sin error (la API responde 200).

### FR6: Gestión de salas (administración)

- **FR6.1**: La pantalla de gestión de salas permitirá crear y actualizar salas (upstream `US2.3`/`US2.4`), validando la unicidad del nombre entre salas activas.
- **FR6.2**: Permitirá desactivar salas, mostrando el error 409 cuando existan reservas que aún no han terminado (upstream `US2.5`).

### FR7: Todas las reservas (administración)

- **FR7.1**: La pantalla de todas las reservas listará las reservas de todos los usuarios con paginación y permitirá filtrar por empleado (upstream `US4.4`).
- **FR7.2**: Las tablas y el filtro de empleado mostrarán el ID de empleado (p. ej. `emp-001`), dado que la API no expone nombres de otros usuarios; el filtro "Nombre o ID" filtra por ID (decisión Q2).
- **FR7.3**: El administrador podrá cancelar cualquier reserva (upstream `US5.2`).

### FR8: Auditoría (administración)

- **FR8.1**: La pantalla de auditoría mostrará la pista de auditoría de reservas (eventos `BookingCreated`/`BookingCancelled`) paginada y filtrable desde `GET /audit` (upstream `US5.3`), con el ID de empleado según `FR7.2`.

### FR9: Configuración global (administración)

- **FR9.1**: La pantalla de horario laboral permitirá ver y editar el horario laboral global (días, hora de apertura y cierre, zona horaria) (upstream `US6.1`).
- **FR9.2**: Pantalla nueva de festivos: gestión del calendario de festivos (`POST/PUT/DELETE /config/business-hours/holidays`) siguiendo el design system de `./uiux/` (decisión Q1; los endpoints existen en el backend pero no tenían pantalla diseñada).
- **FR9.3**: Pantalla nueva de límite de tasa: configuración del límite de tasa por usuario (`PUT /config/rate-limit`) siguiendo el design system de `./uiux/` (decisión Q1; upstream `US6.2`).

### FR10: Datos reales y estados de interfaz

- **FR10.1**: Toda la aplicación usará datos reales del backend vía `/api/` (proxy mismo-origen del despliegue local); ningún dato simulado como implementación definitiva; el texto estático de ejemplo de los diseños se sustituye por datos dinámicos conservando su apariencia y distribución.
- **FR10.2**: Las pantallas incluirán estados de carga, estados vacíos, confirmaciones y los mensajes de error de la API (problemas RFC 7807) sin exponer detalles internos.

---

## Requerimientos no funcionales

### NFR1: Fidelidad visual

- **NFR1.1**: Cada pantalla reproducirá fielmente su diseño de `./uiux/`: layout y distribución, paleta de colores exacta, tipografías (tamaños, pesos, interlineado), espaciados, dimensiones y proporciones, sidebar/navbar y navegación, botones e iconografía, tarjetas/tablas/formularios, calendarios y selectores de fecha, modales y notificaciones, bordes/sombras/radios y jerarquía visual, sin reinterpretar ni modernizar los diseños.
- **NFR1.2**: Los estados hover, focus, active y disabled y el comportamiento responsive seguirán los diseños; los tokens del Design System se extraerán y centralizarán.
- **NFR1.3**: La fidelidad se verificará comparando capturas de cada pantalla implementada (dimensiones de referencia) con su diseño original usando Playwright o el navegador, corrigiendo las discrepancias de forma iterativa.

### NFR2: Integración y límites del repositorio

- **NFR2.1**: El frontend se comunicará con el backend por HTTP JSON bajo `/api/*` en el modelo mismo-origen del despliegue local (el nginx del SPA hace proxy hacia la API).
- **NFR2.2**: Todo el código del frontend (fuente, configuración, dependencias, pruebas y build) vivirá exclusivamente en `meeting-room-booking-view`; el backend se usa solo como referencia de consulta.

### NFR3: Calidad de construcción

- **NFR3.1**: El proyecto compilará correctamente y sus pruebas serán satisfactorias (estrategia Minimal: al menos una prueba verificable por requerimiento, con suelo de happy-path por componente).
- **NFR3.2**: Los flujos funcionales principales (inicio de sesión → disponibilidad → reserva → cancelación) se validarán de extremo a extremo contra la API real, y se comprobará el comportamiento responsive.

---

## Restricciones

- **CON1**: Stack tecnológico previamente definido para el repositorio: SPA npm/TypeScript servida por nginx con proxy `/api/` (modelo de despliegue documentado en el backend).
- **CON2**: `./uiux/` es la fuente de verdad visual obligatoria: no modificar sus archivos originales, no generar mockups nuevos ni introducir decisiones estéticas arbitrarias. Excepción acordada (Q1): las dos pantallas de configuración nuevas (`FR9.2`, `FR9.3`) siguen el design system existente.
- **CON3**: No modificar el repositorio del backend ni inventar endpoints o contratos inexistentes.
- **CON4**: Conservar intacto el intent anterior `261211-workshop-facilitar-la-re` y no repetir decisiones previamente aprobadas.

## Suposiciones

- **ASM1**: El despliegue local sigue el `docker-compose.yaml` del backend, con el SPA en `http://localhost:5173` y el proxy `/api/` hacia la API.
- **ASM2**: Los usuarios del seed del backend (`admin-001`/`admin@demo.local` y `emp-001`/`empleado@demo.local`) son los datos de prueba disponibles.

## Fuera de alcance

- Registro de nuevos usuarios y recuperación de contraseña (no existen endpoints).
- Notificaciones (email, in-app, webhook), integración con calendarios externos, reuniones recurrentes.
- Aplicaciones móviles o nativas.
- Nombres de otros usuarios en la interfaz (la API no los expone; se muestran IDs según `FR7.2`).
- Pantallas para los eventos de auditoría de autenticación (la tabla `audit_logs` de auth no tiene escritor en el backend actual).

## Preguntas abiertas

Ninguna: las contradicciones entre diseño y API detectadas al inicio (festivos/límite de tasa sin pantalla, nombres de empleados, renovación de sesión) se resolvieron en la entrevista (Q1–Q3).
