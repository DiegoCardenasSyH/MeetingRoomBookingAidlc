# Análisis de Requerimientos — Preguntas

## Q1. [Producto] Pantallas de administración sin diseño: festivos y límite de tasa

### Contexto

El backend ya expone endpoints para gestionar el calendario de festivos (`POST/PUT/DELETE /config/business-hours/holidays`) y el límite de tasa (`PUT /config/rate-limit`). Sin embargo, los 9 diseños de `./uiux/` no incluyen ninguna pantalla para estas dos configuraciones: la pantalla "Horario laboral — Administración" solo cubre días, hora de apertura/cierre y zona horaria. Como `./uiux/` es la fuente de verdad visual obligatoria y las restricciones prohíben generar nuevos mockups o introducir decisiones estéticas arbitrarias, hay que decidir el alcance de la UI.

### Opciones

A. Excluir ambas de la UI: implementar únicamente las 9 pantallas diseñadas
B. Añadir pantallas nuevas para festivos y límite de tasa siguiendo el design system de `./uiux/`
C. Añadir solo la pantalla de festivos
X. Other (please specify)

### Recomendación

A

### Justificación

`./uiux/` es la fuente de verdad visual obligatoria; crear pantallas nuevas introduciría decisiones estéticas arbitrarias que las restricciones del intent prohíben. Los endpoints del backend quedan disponibles para el futuro, pero no tienen UI diseñada.

### Impacto

A mantiene el alcance de UI idéntico a los diseños (criterio de fidelidad visual intacto). B o C amplían el alcance del frontend y requieren diseño nuevo no aprobado.

[Answer]: B, para este caso implementar las pantallas faltantes, el uiux se construyo antes de que se definieran los endpoints, por lo que no se contemplaron en el diseño, pero es necesario que el usuario pueda configurar estos parámetros.

---

## Q2. [Producto] Nombre del empleado en "Todas las reservas" y "Auditoría": la API real solo devuelve el ID

### Contexto

Los diseños muestran el nombre de los empleados (p. ej. "Laura Méndez") y un filtro "Nombre o ID de empleado" en las pantallas de administración. La API real (`GET /bookings`, `GET /audit`) devuelve únicamente `userId` (el ID de empleado, p. ej. "emp-001") y no existe ningún endpoint de directorio de usuarios para resolver nombres: el nombre solo llega en la respuesta del login para el usuario autenticado. Las reglas del intent prohíben inventar endpoints y usar datos simulados como implementación definitiva.

### Opciones

A. Mostrar el ID de empleado en las tablas y filtrar por ID (el filtro "Nombre o ID" filtra por ID)
B. Mantener un mapa local de nombres para los dos usuarios del seed (admin-001/admin@demo.local, emp-001/empleado@demo.local) y usar el ID como fallback
C. Mostrar el campo de empleado vacío o con un guion
X. Other (please specify)

### Recomendación

A

### Justificación

Usar solo datos reales del backend y no inventar contratos excluye el mapa de nombres (B dependen del seed de demo y solo cubren dos usuarios) y el campo vacío (C) contradice el diseño. El texto de ejemplo del prototipo es información estática que se sustituye por datos reales conservando la distribución.

### Impacto

A muestra IDs reales ("emp-001") donde el prototipo ilustraba nombres de ejemplo; es la única opción que mantiene datos 100% reales sin tocar el backend.

[Answer]: A

---

## Q3. [Producto] Renovación de sesión: refresh silencioso frente a re-login

### Contexto

El access token expira a los 15 minutos y el refresh token a los 7 días (con rotación en `POST /auth/refresh`). La historia US1.3 del intent previo (Should Have) pide renovar el token sin re-login, y el diseño de login incluye un estado "Sesión expirada" con el botón "Volver a ingresar". Los diseños no muestran cómo ni cuándo se renueva el token.

### Opciones

A. Refresh silencioso: renovar el access token automáticamente vía `/auth/refresh` y mostrar el estado "Sesión expirada" solo cuando el refresh también falle
B. Sin refresh automático: al expirar el access token, redirigir siempre al login con el estado "Sesión expirada"
X. Other (please specify)

### Recomendación

A

### Justificación

Cumple la historia US1.3 ya aprobada y conserva el estado "Sesión expirada" del diseño como último recurso visual, sin inventar pantallas.

### Impacto

A añade lógica de renovación en el cliente (interceptor HTTP) que no altera el aspecto de ninguna pantalla; B simplifica el cliente pero degrada la experiencia respecto a US1.3 y dejaría la historia sin cubrir.

[Answer]: A

---
