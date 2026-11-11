# Requerimientos funcionales

| ID | Requerimiento | Historias | Endpoints o componentes |
|---|---|---|---|
| RF-01 | Registro e inicio de sesión con JWT y renovación de token. | HU-01, HU-02 | `/auth/register`, `/auth/login`, `/auth/refresh` |
| RF-02 | Gestión de perfil y de usuarios (administrador). | HU-03, HU-04 | `/admin/stats`, página de perfil |
| RF-03 | Analizar una URL y devolver nivel, puntuación, amenazas y recomendaciones. | HU-05 a HU-07 | `POST /analysis` |
| RF-04 | Consultar fuentes externas con respaldo si fallan (HEURISTIC_ONLY). | HU-08 | Safe Browsing, VirusTotal, RDAP |
| RF-05 | Historial de análisis con filtro por riesgo. | HU-09 | `GET /analysis/history` |
| RF-06 | Verificación rápida pública, sin sesión, solo con reglas. | HU-10, HU-20 | `GET /public/url/check` |
| RF-07 | Lista de bloqueo comunitaria para la extensión. | HU-20 | `GET /public/url/blocklist` |
| RF-08 | Alertas por riesgo alto, con lectura y conteo de no leídas. | HU-11, HU-12 | `/alerts` |
| RF-09 | Bloqueo previo a la carga y revisión del destino real de enlaces. | HU-20 a HU-22 | Extensión (`background.js`, `content.js`) |
| RF-10 | Revisión en segundo plano, lectura de chats e interceptación de toques. | HU-23 a HU-27 | App Android (`LinkScanner`, servicios) |
| RF-11 | Análisis local de mensajes sin enlace que piden códigos o claves. | HU-28 | `MessageTextAnalyzer` (40 reglas) |
| RF-12 | Reportes de la comunidad con revisión del administrador. | HU-13, HU-14 | `/reports` |
| RF-13 | Contenido educativo, cuestionarios, puntos, niveles e insignias. | HU-15 a HU-18 | `/education`, `/quiz`, `/gamification` |
| RF-14 | Panel con el resumen de actividad. | HU-19 | `GET /dashboard` |
| RF-15 | Verificar si una contraseña fue filtrada, con k-anonimato. | HU-NF13 | `POST /security/password-check` |
