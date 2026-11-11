# API REST

**Base:** `https://api.phishware.pro/api` (local: `http://localhost:8080/api`). Documentación interactiva: `/swagger-ui.html`.

Autenticación: JWT en `Authorization: Bearer <token>`. Límite: 30 peticiones por minuto (HTTP 429).

## Autenticación (público)
| Método | Ruta | Descripción |
|---|---|---|
| POST | `/auth/register` | Registro. Cuerpo: `username` (3 a 50, letras, números y `_`), `email`, `password` (8 a 100), nombres. |
| POST | `/auth/login` | Inicio de sesión. Cuerpo: `usernameOrEmail`, `password`. Devuelve `accessToken`, `refreshToken`, `roles`, `points`, `level`. |
| POST | `/auth/refresh` | Renueva el token. |

## Análisis
| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| POST | `/analysis` | JWT | Analiza una URL. Cuerpo: `{ "url": "https://..." }` (máx. 2048). |
| GET | `/analysis/history` | JWT | Historial paginado. |
| GET | `/public/url/check?url=` | Público | Verificación rápida, solo reglas (usada por la extensión). |
| GET | `/public/url/blocklist` | Público | Dominios confirmados por la comunidad. |

Respuesta de `POST /analysis`: `riskLevel`, `riskScore`, `isPhishing`, `analysisSource`, `threats[]`, `riskMessage`, `recommendations[]`, `scoreBreakdown`, `officialSeal`, `analysisTimeMs`.

## Alertas, panel y gamificación (JWT)
| Método | Ruta | Descripción |
|---|---|---|
| GET | `/alerts` | Lista de alertas. |
| GET | `/alerts/unread-count` | Cantidad sin leer. |
| PATCH | `/alerts/{id}/read` | Marca una como leída. |
| PATCH | `/alerts/read-all` | Marca todas. |
| GET | `/dashboard` | Resumen del usuario. |
| GET | `/gamification/badges` | Insignias. |
| GET | `/gamification/streak` | Racha. |

## Educación y cuestionarios
| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| GET | `/education` | Público | Lista de lecciones. |
| GET | `/education/{slug}` | Público | Detalle de una lección. |
| POST, PUT, DELETE | `/education`, `/education/{id}` | Admin | Gestión de contenido. |
| GET | `/quiz/progress` | JWT | Avance del usuario. |
| GET | `/quiz/module/{slug}` | JWT | Cuestionario de un módulo. |
| GET | `/quiz/{id}` | JWT | Cuestionario. |
| POST | `/quiz/submit` | JWT | Envía respuestas: `quizId`, `answers`, `timeTakenSec`. |

## Comunidad
| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| POST | `/reports` | JWT | Crear reporte: `reportedUrl`, `reportType`, `description`, `severity`. |
| GET | `/reports/my-reports` | JWT | Mis reportes. |
| GET | `/reports/pending` | Admin | Reportes pendientes. |
| PATCH | `/reports/{id}/review` | Admin | Cambiar estado. |

## Seguridad y sistema
| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| POST | `/security/password-check` | JWT | Verifica una contraseña con k-anonimato (envía solo los 5 primeros caracteres del hash). |
| GET | `/admin/stats` | Admin | Estadísticas. |
| GET | `/system/api-status` | Admin | Estado de las fuentes externas. |
| GET | `/actuator/health` | Público | Estado del servicio. |

## Errores
Formato común: `status`, `error`, `message` y, en validaciones, `fieldErrors`. Códigos: 400 (validación), 401 (token inválido), 403 (sin rol), 429 (límite de peticiones).

