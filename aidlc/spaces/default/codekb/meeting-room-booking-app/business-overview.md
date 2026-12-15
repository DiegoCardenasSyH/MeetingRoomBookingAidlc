# Business Overview — meeting-room-booking-app

> CodeKB · repositorio `meeting-room-booking-app` · backend del sistema de reserva de salas de reuniones.
> Escaneo del 2026-12-15 (commit `f6da903b4c53edd9a40996b18c0831590b0ff0da`), intent `booking-frontend`.

## Dominio de negocio

Sistema de **reserva de salas de reuniones** para una organización con empleados y administradores. El dominio se organiza en unidades de negocio identificadas en el propio código como Units:

- **AuthUnit (u1-auth)** — identidad y sesión: login con ID de empleado o email, tokens JWT (HS256) con rotación de refresh tokens, bloqueo de cuentas por intentos fallidos.
- **RoomUnit (u2-room)** — catálogo de salas: creación, actualización, desactivación (borrado lógico) y consulta del catálogo.
- **SchedulingUnit (u3-scheduling)** — lógica pura de programación: validación de horario laboral, detección de solapamientos y cálculo de disponibilidad con sugerencias de alternativas.
- **BookingUnit (u4-booking)** — ciclo de vida de reservas: creación idempotente, cancelación, listado/detalle, consultas de disponibilidad y configuración global (horario laboral, festivos, rate limit).
- **AuditUnit (u5-audit)** — pista de auditoría inmutable de los cambios de estado de las reservas, consultable solo por administradores.

## Propósito

Permitir que un empleado reserve una sala para una franja horaria concreta (UTC, precisión de minuto, intervalo medio-abierto `[inicio, fin)`), evitando dobles reservas, respetando el horario laboral y el calendario de festivos configurados, y dejando constancia auditable de cada creación y cancelación. Los administradores gestionan el catálogo de salas y la configuración global.

## Funcionalidad clave (vista de negocio)

| Función | Comportamiento observado en el código |
|---|---|
| Iniciar sesión | Login por `employeeId` o `email` + contraseña (bcrypt, coste 12); 5 intentos fallidos bloquean la cuenta 15 minutos; emite par access/refresh token. No existe endpoint de registro: los usuarios los crea el seed (`admin-001`, `emp-001`). |
| Mantener sesión | Refresh token de 7 días con rotación transaccional (el token usado se consume y se inserta su sucesor); access token de 15 minutos; sin lista de revocación. |
| Consultar catálogo | Catálogo de salas activas paginado; detalle de sala; las desactivadas desaparecen de las vistas. |
| Gestionar salas (admin) | Crear, actualizar (incluida reactivación) y desactivar salas. La desactivación se bloquea (409) mientras existan reservas que aún no han terminado; el nombre es único entre salas activas, sin distinguir mayúsculas y tras recortar espacios. |
| Consultar disponibilidad | Disponibilidad por sala para un rango UTC; las franjas fuera de horario o en festivo se reducen a su porción laboral; un rango íntegramente no laborable es un 400. Cada sala no disponible incluye la reserva en conflicto y hasta 3 huecos alternativos. |
| Reservar | Creación idempotente mediante cabecera `Idempotency-Key` (UUID): misma clave + mismo payload repite la reserva original (HTTP 200); misma clave + payload distinto es 409. Solapamiento con reserva confirmada → 409 con la reserva en conflicto y hasta 3 sugerencias. La reserva y su evento de auditoría se escriben en la misma transacción. |
| Cancelar | El propietario puede cancelar antes del inicio; un administrador en cualquier momento; cancelar dos veces es un no-op idempotente (200); el motivo opcional (≤500 chars) queda registrado de forma inmutable. |
| Listar reservas | Empleados ven solo las suyas; administradores ven todas y pueden filtrar por usuario; paginación con tope de 100 por página. |
| Configurar (admin) | Horario laboral global (días, ventana `HH:MM`, zona horaria IANA), calendario de festivos (`YYYY-MM-DD` + nombre) y límite de tasa por usuario (peticiones/ventana). Cada escritura invalida la caché de configuración (TTL 60 s). |
| Auditar (admin) | Consulta paginada y filtrable de la pista de auditoría de reservas (`BookingCreated`/`BookingCancelled`). |

## Usuarios y roles

- **Empleado** (`role: 'employee'`): consulta catálogo y disponibilidad, crea y cancela sus reservas, lista las suyas.
- **Administrador** (`role: 'admin'`): además gestiona salas, escribe la configuración global, consulta cualquier reserva y la auditoría.

## Reglas de negocio prominentes (referencias usadas en el código)

- BR1.2 access token 15 min · BR1.3 rotación de refresh tokens · BR1.4 bcrypt/hash · BR1.5 idempotencia sin purga · SR4.1 bloqueo de cuenta.
- BR2.1/BR2.2 propiedad y roles · BR2.3 unicidad de nombre de sala activa · BR2.4 desactivación bloqueada por reservas no terminadas; motivo de cancelación inmutable · BR2.5 salas desactivadas ocultas.
- BR1.2/BR3.2 horario laboral y festivos en reservas y disponibilidad · BR3.3 solapamiento (respaldado por constraint de exclusión en PostgreSQL) · BR3.3 sugerencias de huecos.
- BR4.2–BR4.4 configuración global (horario, festivos, rate limit) · BR4.1 auditoría en la misma transacción que la reserva.
- BR5.1/BR5.2 listado y detalle de reservas con alcance por propietario/rol.
