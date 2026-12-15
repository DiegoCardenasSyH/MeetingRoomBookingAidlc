# Instrucciones de Build — Frontend Meeting Room Booking (`meeting-room-booking-view`)

> Etapa: build-and-test (obra sin Unidades, zero-Unit). Todos los comandos se ejecutan tal cual desde la raíz del workspace.

## Prerrequisitos

- Node.js ≥ 20 y npm ≥ 10 (verificado en esta máquina: node v24.12.0, npm 11.6.2).
- Docker Engine con compose (para la validación de pila real; verificado: server 29.1.3).
- No se requieren variables de entorno para el build del frontend. Para la pila real, el `docker-compose.yaml` del backend trae valores de desarrollo por defecto (JWT_SECRETS local, credenciales del seed en su cabecera).

## Instalación de dependencias

```
npm --prefix repos/meeting-room-booking-view ci
```

(El árbol ya tiene `node_modules/` instalado por Code Generation; `ci` es idempotente y usa el `package-lock.json` consolidado.)

## Comandos de build

| Verificación | Comando |
|---|---|
| Compilación de producción (typecheck + bundle Vite) | `npm --prefix repos/meeting-room-booking-view run build` |
| Verificación de tipos sola | `npm --prefix repos/meeting-room-booking-view run typecheck` |
| Suite de pruebas unitarias (Vitest + jsdom) | `npm --prefix repos/meeting-room-booking-view run test` |
| Prueba concreta (opcional) | `npm --prefix repos/meeting-room-booking-view run test -- tests/api/client.test.ts` |

Salidas: bundle estático en `repos/meeting-room-booking-view/dist/`.

## Build de la imagen y pila real (validación de integración, NFR3.2)

El `docker-compose.yaml` del backend (`repos/meeting-room-booking-app/`) ya incluye el servicio `view`, que construye este repo y sirve el SPA por nginx con proxy `/api/` hacia la API, todo en la red `meeting-room-booking-net` con origen único `http://localhost:5173`:

```
docker compose --project-directory repos/meeting-room-booking-app up -d --build
```

- El job `migrate` aplica las migraciones y `seed` crea los usuarios demo antes de que la API acepte tráfico (`depends_on` con condiciones).
- Usuarios demo: `admin@demo.local` / `Admin1234!` y `empleado@demo.local` / `Empleado1234!`.
- Comprobación de salud: `GET http://localhost:5173/api/health` (proxy) y `GET http://localhost:3000/health` (API directa).
- Parar y limpiar al terminar: `docker compose --project-directory repos/meeting-room-booking-app down -v`.

## Verificación del build

1. `npm run build` termina con código 0 y genera `dist/index.html` + assets fingerprintados.
2. La suite Vitest queda en verde.
3. `GET http://localhost:5173/` devuelve el `index.html` del SPA y `GET http://localhost:5173/api/health` responde desde la API real (el proxy elimina el prefijo `/api`).

## Problemas comunes

- **Puerto 5173 o 3000 ocupado**: liberar el proceso que lo ocupa o cambiar el mapeo en `docker-compose.yaml`; el proxy de Vite de desarrollo usa los mismos orígenes.
- **`npm ci` falla por lockfile desactualizado**: regenerar con `npm --prefix repos/meeting-room-booking-view install` y revisar el diff del `package-lock.json` antes de confirmar.
- **El proxy `/api` responde 404**: la API expone las rutas sin prefijo (`/auth/login`, `/rooms`…); revisar que `nginx.conf` use `proxy_pass http://api:3000/;` con la barra final (elimina el prefijo) y que el contenedor `view` esté en la red `meeting-room-booking-net`.
- **Playwright sin navegadores instalados**: ejecutar `npx playwright install chromium` dentro de `repos/meeting-room-booking-view` (el repo ya lo usa para la validación visual).
- **Migraciones/seed fallan**: ver `docker compose logs migrate` / `logs seed`; el esquema requiere Postgres 16 sano (healthcheck de `db`).
