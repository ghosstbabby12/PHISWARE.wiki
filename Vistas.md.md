# Vistas arquitectónicas

La arquitectura se describe con cuatro vistas, siguiendo el enfoque de Rozanski y Woods y la idea de describir un sistema desde varias perspectivas de Kruchten.

## 1. Vista de contexto
Qué hay fuera del sistema y cómo se relaciona con él: usuarios, administrador, plataformas de mensajería, navegadores y servicios externos (Safe Browsing, VirusTotal, RDAP, Have I Been Pwned).

![Vista de contexto](https://raw.githubusercontent.com/ghosstbabby12/PHISWARE/main/docs/architecture/vistas/v_contexto.png)

## 2. Vista funcional
Los tres clientes, la API REST (12 controladores, 30 endpoints), los servicios de dominio, la persistencia y los servicios externos.

![Vista funcional](https://raw.githubusercontent.com/ghosstbabby12/PHISWARE/main/docs/architecture/vistas/v_funcional.png)

**Secuencia del análisis de una URL**

![Secuencia](https://raw.githubusercontent.com/ghosstbabby12/PHISWARE/main/docs/architecture/vistas/v_secuencia.png)

## 3. Vista de desarrollo
Organización del monorepositorio: backend, frontend, extensión y Android.

![Vista de desarrollo](https://raw.githubusercontent.com/ghosstbabby12/PHISWARE/main/docs/architecture/vistas/v_desarrollo.png)

**Canal de integración y ejecución local**

![Canal](https://raw.githubusercontent.com/ghosstbabby12/PHISWARE/main/docs/architecture/vistas/v_canal.png)

## 4. Vista de despliegue
Producción en Railway: frontend (`phishware.pro`), backend (`api.phishware.pro`) y PostgreSQL, con despliegue automático al hacer push a `main`.

![Vista de despliegue](https://raw.githubusercontent.com/ghosstbabby12/PHISWARE/main/docs/architecture/vistas/v_despliegue.png)
