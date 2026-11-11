# Requerimientos no funcionales

Basados en ISO/IEC 25010. La columna *Estado* indica lo que se ha verificado.

| ID | Característica | Requisito | Estado |
|---|---|---|---|
| HU-NF01 | Eficiencia de desempeño | Tiempo de respuesta promedio menor a 5 s. | Cumple en el servidor: media 1411 ms, P95 3856 ms. El máximo fue 16,4 s y 15 de 395 respuestas superaron 5 s. |
| HU-NF02 | Seguridad (confidencialidad) | Contraseñas con hash, HTTPS y cumplimiento de la Ley 1581 de 2012. | BCrypt (costo 12); HTTPS en producción. |
| HU-NF03 | Seguridad (control de acceso) | Funciones administrativas por rol. | Reglas `hasRole('ADMIN')` en el backend. |
| HU-NF04 | Seguridad (no repudio) | Registro de acciones críticas. | Tabla `audit_logs`. |
| HU-NF05 | Adecuación funcional | Clasificación correcta de las URL. | F1 = 0,919 (análisis completo, escenario A) sobre 400 URL reales. |
| HU-NF06 | Usabilidad | Un análisis en máximo 3 pasos. | Pendiente de la prueba piloto con usuarios. |
| HU-NF07 | Fiabilidad (disponibilidad) | Disponibilidad mínima del 95 %. | Sin medir todavía en producción. |
| HU-NF08 | Fiabilidad (tolerancia a fallos) | Respaldo si falla una fuente externa. | Modo HEURISTIC_ONLY. |
| HU-NF09 | Compatibilidad | Chrome, Edge, Brave y Opera; paquete Firefox; Android 8.0 o superior. | Pruebas de extremo a extremo en Chromium y Edge. |
| HU-NF10 | Mantenibilidad | Arquitectura en capas y código modular. | 106 pruebas del backend, 17 del frontend, 20 de Android y 9 de la extensión. |
| HU-NF11 | Portabilidad | Despliegue reproducible. | Docker Compose local y despliegue en Railway. |
| HU-NF12 | Seguridad (integridad) | Validación de entradas contra inyección y XSS. | Validación y saneamiento de entradas (OWASP). |
| HU-NF13 | Seguridad (confidencialidad) | Solo se envía el enlace, no el contenido de los mensajes. | El texto se procesa en el dispositivo. |

Límite de peticiones: 30 por minuto (responde HTTP 429).
