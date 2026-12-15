# Instrucciones de Prueba Unitaria — Frontend Meeting Room Booking

> Alcance: obra sin Unidades (zero-Unit). Comandos ejecutables desde la raíz del workspace tal cual.

## Configuración del framework

- **Runner**: Vitest con entorno `jsdom` + `@testing-library/react` + `@testing-library/user-event`.
- Configuración en la sección `test` de `repos/meeting-room-booking-view/vite.config.ts`; pruebas en `repos/meeting-room-booking-view/tests/` (espejando `src/`).

## Cómo ejecutar las pruebas de esta obra

- Comando completo (raíz del workspace, tal cual):

```
npm --prefix repos/meeting-room-booking-view run test
```

- Subconjunto por archivo (cuando se necesite uno solo):

```
npm --prefix repos/meeting-room-booking-view run test -- tests/api/client.test.ts
```

- Verificación de tipos de la capa de datos:

```
npm --prefix repos/meeting-room-booking-view run typecheck
```

El comando completo debe quedar en verde antes de la primera prueba de la primera capa que se prueba después de implementar (contrato test-after).

## Volumen esperado (estrategia Minimal)

- Una prueba verificable por requerimiento: FR1–FR10 (≈10) + casos de happy-path por componente y ≥2 casos de error/límite por archivo de pruebas (≈5) → ~15 pruebas en total.
- Metodología **test-after**: implementar cada capa (cliente API, sesión/conflictos, servicios por recurso, pantallas) y después escribir y ejecutar sus pruebas.

## Objetivos de cobertura

- Sin umbral de cobertura definido para esta obra (estrategia Minimal; sin suelo de alcance). Ningún comando configura ni exige un umbral de cobertura.

## Mocking y datos

- `fetch` global simulado con `vi.stubGlobal('fetch', ...)` (o envoltorio equivalente): respuestas JSON tipadas y respuestas `application/problem+json` para errores RFC 7807.
- Datos de prueba: usuarios del seed (`admin-001`/`admin@demo.local`, `emp-001`/`empleado@demo.local`), salas y reservas mínimas coherentes con el CodeKB del backend; tokens de sesión ficticios con fechas controlables para la renovación silenciosa.
- No golpear la API real en las pruebas unitarias; la integración real se valida en la etapa Build and Test y en la validación visual.

## Registros

- Cada ejecución relevante (verde/roja y motivo) queda en el resumen de la etapa Build and Test; las pruebas escritas y no ejecutadas aquí se declaran con motivo en `code-summary.md`.
