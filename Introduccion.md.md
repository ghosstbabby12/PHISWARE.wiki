# PhishWare

Sistema de detección y prevención de phishing con tres clientes (aplicación web, extensión de navegador y aplicación Android) y un módulo educativo. Proyecto de grado de Ingeniería de Software, Universidad Cooperativa de Colombia (Pasto).

**Autores:** Camila Isabel Bastidas Riascos y Jesús David Villota Arteaga.

## Enlaces

| Recurso | Dirección |
|---|---|
| Aplicación web | https://phishware.pro |
| API | https://api.phishware.pro/api (estado: `/actuator/health`) |
| App Android | [Descargar el APK](https://github.com/ghosstbabby12/PHISWARE/releases/latest/download/PhishWare.apk) |
| Código | https://github.com/ghosstbabby12/PHISWARE |

## Qué hace

- **Analiza una URL** con seis fuentes: 18 reglas léxicas, 18 reglas de contenido de la página, antigüedad del dominio (RDAP), Google Safe Browsing, VirusTotal y reportes de la comunidad. Las combina con el modelo noisy-OR: riesgo = 1 − Π(1 − pᵢ).
- **Clasifica** en SAFE (< 20), SUSPICIOUS (20 a 49) y DANGEROUS (≥ 50).
- **Avisa antes de abrir el enlace:** la extensión bloquea el sitio antes de que cargue y la app Android revisa en segundo plano los enlaces de WhatsApp, Instagram, correo y SMS.
- **Educa:** lecciones, cuestionarios, puntos, niveles e insignias.

## Resultados de la evaluación técnica

Con 400 URL reales (200 de phishing de OpenPhish y 200 legítimas): el análisis completo alcanzó F1 = 0,919 (precisión 88,6 %, recall 95,4 %) con las URL sospechosas contadas como positivas. La heurística sola alcanzó F1 = 0,685. Tiempo medio del servidor: 1411 ms.

## Tecnología

Java 17 y Spring Boot 3.5 · PostgreSQL y Flyway · React 18, TypeScript y Vite · Kotlin (MVVM, Hilt) · Manifest V3 · Docker Compose · GitHub Actions · Railway.
