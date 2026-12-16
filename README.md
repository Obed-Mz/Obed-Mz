# Obed Mares Zaleta — Portafolio QA

**QA Engineer Junior | Pruebas manuales, de API y móviles**
Nuevo Laredo, México (remoto) · [LinkedIn](https://www.linkedin.com/in/obed-abisai-mares-zaleta-13a579346) · obedzaleta@outlook.com

Pruebo aplicaciones web, APIs y apps Android: diseño casos de prueba a partir de los requisitos, documento los defectos en Jira y automatizo pruebas con Python, Pytest y Selenium. Proyectos del bootcamp QA Engineer de TripleTen (2025–2026).

**Herramientas:** Jira · Postman · Android Studio · DevTools · Python · Pytest · Requests · Selenium WebDriver · SQL (PostgreSQL) · Git/GitHub

---

## Proyectos destacados

| Proyecto | Qué demuestra | Evidencia |
|---|---|---|
| [Urban Routes](#1-urban-routes--automatización-de-pruebas-de-ui-web) | Automatización de UI con Selenium y POM | [Repositorio](https://github.com/Obed-Mz/qa-project-Urban-Routes-es) |
| [Urban Grocers](#2-urban-grocers--automatización-de-pruebas-de-api) | Automatización de API con Pytest y Requests | [Repositorio](https://github.com/Obed-Mz/qa-project-Urban-Grocers-app-es) |
| [Urban Scooter](#3-urban-scooter--pruebas-web-móviles-y-de-api) | Pruebas manuales web, móviles y de API, con bug reports | Checklists y bugs (ver abajo) |

---

### 1. Urban Routes — Automatización de pruebas de UI web

**Contexto:** Urban Routes es una aplicación web para pedir taxis. El objetivo era automatizar el flujo completo de un pedido para poder repetirlo en cada versión.

**Mi contribución:** escribí la suite de 9 pruebas y la estructura del proyecto.

**Cómo lo abordé:**
- Usé el patrón **Page Object Model**: los localizadores y las acciones están en una clase de página y las pruebas en otra, así es más fácil mantenerlas.
- Hice cada prueba **independiente**: prepara sus propias precondiciones y puede ejecutarse sola y en cualquier orden. Lo corregí a partir de la revisión del sprint.
- Usé **esperas explícitas** (WebDriverWait) en lugar de pausas fijas, para que las pruebas sean estables.

**Resultado:** 9 pruebas automatizadas que cubren la ruta, la tarifa Comfort, la verificación del teléfono, la tarjeta, el comentario al conductor, los extras y la confirmación con los datos del conductor.

**Herramientas:** Python, Selenium WebDriver, Pytest, localizadores por ID, CSS y XPath.
**Evidencia:** [github.com/Obed-Mz/qa-project-Urban-Routes-es](https://github.com/Obed-Mz/qa-project-Urban-Routes-es)

---

### 2. Urban Grocers — Automatización de pruebas de API

**Contexto:** la API de Urban Grocers permite crear "kits" de productos. Había que comprobar las reglas de validación del campo `name` en `POST /api/v1/kits`.

**Mi contribución:** diseñé el checklist y automaticé las 9 comprobaciones.

**Cómo lo abordé:** apliqué **valores límite y clases de equivalencia**: 1 y 511 caracteres (válidos), vacío y 512 (inválidos), caracteres especiales, espacios, números y tipo de dato incorrecto.

**Resultado:** **4 pruebas fallaron por defectos reales**: la API aceptaba datos que debía rechazar. Los documenté como bugs.

**Herramientas:** Python, Pytest, Requests.
**Evidencia:** [github.com/Obed-Mz/qa-project-Urban-Grocers-app-es](https://github.com/Obed-Mz/qa-project-Urban-Grocers-app-es)

---

### 3. Urban Scooter — Pruebas web, móviles y de API

**Contexto:** Urban Scooter es un servicio de alquiler de scooters con una web para clientes, una app Android para repartidores y una API. Probé las tres partes contra los requisitos.

**Mi contribución:** diseñé los checklists y casos de prueba, los ejecuté y reporté los defectos en Jira.

**Cómo lo abordé:**
- **Web:** validación de los campos del formulario (por ejemplo, teléfono de 10 a 12 caracteres, probado con 9, 10, 12, 13 y 14), flujo de pedido y pantalla de estado del pedido, en varios navegadores.
- **Móvil (Android, emulador):** comportamiento sin conexión a Internet en cada botón activo y la notificación 2 horas antes de la entrega.
- **API:** checklist de 50 comprobaciones sobre 4 endpoints (crear y eliminar repartidor, consultar y cancelar pedido). Verifiqué los efectos en los datos con consultas a la propia API.

**Hallazgos principales:**
- **Bloqueante:** al confirmar el pedido no se enviaba la solicitud `POST /api/v1/orders`.
- **Crítico:** la cancelación mostraba "pedido cancelado", pero la API respondía 400 y el pedido seguía activo.
- **Móvil:** la notificación de 2 horas nunca llegaba, y algunos botones no mostraban el aviso de "Sin acceso a Internet".
- **API:** 11 defectos (KAN-31 a KAN-41): campos sin validar, errores 500 donde correspondía 400, y pedidos que no se borraban al eliminar a su repartidor.

**Herramientas:** Jira, Postman, Python (Requests), Android Studio, DevTools, Google Sheets.
**Evidencia:** _[Agregar el enlace público a la hoja de checklists y a las capturas]_

---

## Contacto
[LinkedIn](https://www.linkedin.com/in/obed-abisai-mares-zaleta-13a579346) · obedzaleta@outlook.com
