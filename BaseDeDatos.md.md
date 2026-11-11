# Base de datos

PostgreSQL con migraciones Flyway (V1 a V8). Local: PostgreSQL 16; producción en Railway: PostgreSQL 18.6.

## Diagrama

```mermaid
erDiagram
    users ||--o{ user_roles : tiene
    roles ||--o{ user_roles : asigna
    users ||--o{ url_analysis : realiza
    url_analysis ||--o{ threats : detecta
    users ||--o{ alerts : recibe
    url_analysis ||--o{ alerts : origina
    users ||--o{ community_reports : reporta
    educational_content ||--o{ quiz : tiene
    quiz ||--o{ quiz_questions : contiene
    users ||--o{ quiz_results : obtiene
    quiz ||--o{ quiz_results : genera
    users ||--o{ user_badges : gana
    badges ||--o{ user_badges : otorga
    users ||--o{ audit_logs : registra
    users ||--o{ educational_content : autor
```

## Tablas (13)

| Tabla | Contenido | Campos principales |
|---|---|---|
| `users` | Cuentas | username, email, password_hash, is_active, points, level, total_analyses, threats_detected |
| `roles`, `user_roles` | Roles (ROLE_USER, ROLE_ADMIN) | name, description |
| `url_analysis` | Análisis de URL | original_url, domain, risk_level, risk_score, is_phishing, analysis_source, raw_response (JSONB), analysis_time_ms |
| `threats` | Amenazas de cada análisis | threat_type, severity, source |
| `alerts` | Alertas al usuario | title, message, alert_type, severity, is_read, recommendations |
| `community_reports` | Reportes de la comunidad | reported_url, report_type, severity, status (PENDING, REVIEWED, CONFIRMED, REJECTED) |
| `educational_content` | Lecciones | title, slug, category, difficulty, content, is_published |
| `quiz`, `quiz_questions`, `quiz_results` | Cuestionarios y resultados | passing_score, options (JSONB), correct_answers (JSONB), score, passed |
| `badges`, `user_badges` | Insignias | badge_type, condition_type, condition_value, points_reward |
| `audit_logs` | Auditoría | action, entity_type, old_value, new_value, ip_address, success |

Valores permitidos: `risk_level` = SAFE, SUSPICIOUS, DANGEROUS; `severity` = LOW, MEDIUM, HIGH, CRITICAL; `difficulty` = BEGINNER, INTERMEDIATE, ADVANCED.

## Migraciones

| Versión | Descripción |
|---|---|
| V1 | Creación del esquema |
| V2 | Datos iniciales (roles y administrador) |
| V3 | Contenido OWASP y NIST |
| V4 | Reportes de la comunidad |
| V5 | Cuestionario por módulo |
| V6 | Corrección del JSON de cuestionarios |
| V7 | Microlecciones de persuasión |
| V8 | Corrección de la contraseña del administrador |

Flyway aplica las migraciones pendientes al arrancar el backend.
