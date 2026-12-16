# Deployment Pipeline — Preguntas

## Q1. [Operaciones] Entornos que gestiona el pipeline de despliegue

### Contexto

Hoy el sistema completo corre en la pila local de Docker Compose del backend (`repos/meeting-room-booking-app/docker-compose.yaml`: PostgreSQL + migraciones + API + SPA de `repos/meeting-room-booking-view`, origen único http://localhost:5173). La práctica afirmada del equipo dice "staging se despliega al hacer merge a `main`, producción requiere aprobación manual", pero en el workspace no hay evidencia de un entorno staging o de producción real (no hay cuenta de nube, servidor ni manifiestos para uno). El pipeline de CD que documentemos debe apuntar a entornos que existan de verdad.

### Opciones

A. Solo la pila local de Docker Compose: el pipeline documenta y automatiza el despliegue local (imagen del SPA + `docker compose up`), sin staging ni producción
B. Local + staging compartido: añadir un entorno staging real (servidor o nube) al que llega cada merge a `main`
C. Local + staging + producción: los dos entornos compartidos, con aprobación manual para producción
X. Other (please specify)

### Recomendación

A

### Justificación

No hay evidencia de infraestructura staging/producción en el workspace ni en los repos; diseñar contra un entorno que no existe sería inventar infraestructura. La práctica de staging/producción del equipo queda registrada como la evolución prevista cuando exista el entorno.

### Impacto

A mantiene el pipeline verificable de punta a punta en local. B o C requieren provisionar el entorno (fuera del alcance actual) antes de que el pipeline tenga a dónde desplegar.

[Answer]:

---

## Q2. [Operaciones] Estrategia de despliegue del contenedor del SPA

### Contexto

El SPA se sirve como un único contenedor nginx (imagen multi-etapa de `repos/meeting-room-booking-view/Dockerfile`) que hace proxy de `/api/` hacia el servicio `api` de la red `meeting-room-booking-net`. Al actualizar la imagen hay que decidir cómo se sustituye el contenedor en servicio.

### Opciones

A. Recreate: parar el contenedor anterior y arrancar el nuevo (breve ventana sin servicio, operación más simple y predecible)
B. Rolling: arrancar el nuevo contenedor con healthcheck de Compose y retirar el viejo cuando el nuevo responde
C. Blue/green: mantener dos contenedores nginx y conmutar el tráfico entre ellos
X. Other (please specify)

### Recomendación

A

### Justificación

Para un SPA estático con un solo contenedor por origen, recreate es la estrategia que la pila Compose ejecuta de forma natural y su ventana de indisponibilidad (segundos) es aceptable en el modelo local; blue/green duplica coste y el rolling añade complejidad de healthchecks sin beneficio real aquí.

### Impacto

A simplifica el runbook y el rollback (volver a arrancar la imagen anterior). B o C añaden piezas de configuración que habría que mantener y verificar en cada despliegue.

[Answer]:

---

## Q3. [Operaciones] Procedimiento de rollback del despliegue

### Contexto

Toda estrategia de despliegue necesita un camino de vuelta probado. Con imágenes etiquetadas por commit (`view:<sha>`) y la pila Compose, el rollback consiste en volver a desplegar el tag anterior; la pregunta es si eso se deja como procedimiento manual documentado o se automatiza con verificación de salud.

### Opciones

A. Runbook manual: documento con los comandos exactos (tag anterior + `docker compose up -d`) y quién lo ejecuta
B. Rollback automático: script que detecta el fallo del healthcheck tras el despliegue y redepliega el tag anterior sin intervención
C. Ambos: script automático de verificación + rollback, y runbook manual como respaldo
X. Other (please specify)

### Recomendación

C

### Justificación

El guardrail de la fase pide procedimientos de despliegue con pasos de rollback documentados; el script automático cubre el fallo evidente (healthcheck) en segundos y el runbook manual cubre los escenarios que la automatización no detecta. Ninguna pieza depende de infraestructura que no exista.

### Impacto

C añade un script pequeño al flujo de despliegue y el runbook como artefacto; A solo documenta. B sin respaldo manual deja escenarios de fallo sin camino de vuelta.

[Answer]:

---

## Q4. [Operaciones] Feature flags para entrega progresiva

### Contexto

El pipeline de CD puede apoyarse en feature flags para fusionar trabajo incompleto a `main` sin exponerlo. El SPA actual no tiene infraestructura de flags ni funcionalidad a medias pendiente; los servicios de flags del ecosistema AWS (AppConfig, CloudWatch Evidently) no aplican a la pila local.

### Opciones

A. Sin feature flags: no hay funcionalidad incompleta que ocultar; se introduce cuando haga falta
B. Flags de build: variables de entorno de Vite (`VITE_*`) para habilitar/deshabilitar funciones en el build
C. Servicio de flags externo (AppConfig/Evidently): requiere infraestructura de nube que no existe hoy
X. Other (please specify)

### Recomendación

A

### Justificación

No hay funcionalidad a medias ni infraestructura de flags; añadir un mecanismo sin uso real sería deuda de mantenimiento. Si más adelante se fusiona trabajo incompleto a `main`, las flags de build (B) son el primer escalón natural en esta pila.

### Impacto

A mantiene el pipeline y el cliente sin piezas nuevas. B o C introducen configuración y dependencias que hoy no tienen caso de uso.

[Answer]:

---
