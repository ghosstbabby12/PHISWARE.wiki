# Vistas arquitectónicas

La arquitectura se describe con cuatro vistas, siguiendo el enfoque de Rozanski y Woods y la idea de describir un sistema desde varias perspectivas de Kruchten.

## 1. Vista de contexto
Qué hay fuera del sistema y cómo se relaciona con él: usuarios, administrador, plataformas de mensajería, navegadores y servicios externos (Safe Browsing, VirusTotal, RDAP, Have I Been Pwned).

<img width="2000" height="1200" alt="1-vista-de-contexto" src="https://github.com/user-attachments/assets/1ff647b8-033a-41f7-944f-c9c388c02429" />


## 2. Vista funcional
Los tres clientes, la API REST (12 controladores, 30 endpoints), los servicios de dominio, la persistencia y los servicios externos.

<img width="2400" height="1510" alt="2-vista-funcional" src="https://github.com/user-attachments/assets/1954db53-5451-4c06-8e95-34626127d93d" />

**Secuencia del análisis de una URL**

<img width="2100" height="1330" alt="3-secuencia-analisis-url" src="https://github.com/user-attachments/assets/910384b8-a831-4015-8b83-c00cf09dd176" />


## 3. Vista de desarrollo
Organización del monorepositorio: backend, frontend, extensión y Android.

<img width="2300" height="1560" alt="4-vista-de-desarrollo" src="https://github.com/user-attachments/assets/dcfd3e88-70a7-49b0-812b-6cc18937a8eb" />


**Canal de integración y ejecución local**
<img width="2200" height="960" alt="5-canal-de-integracion" src="https://github.com/user-attachments/assets/61862897-247e-495c-acc2-b598090fd3ff" />


## 4. Vista de despliegue
Producción en Railway: frontend (`phishware.pro`), backend (`api.phishware.pro`) y PostgreSQL, con despliegue automático al hacer push a `main`.

<img width="2300" height="1300" alt="6-vista-de-despliegue" src="https://github.com/user-attachments/assets/f83b5999-b285-40d6-b9a8-fc5dfa38dd7d" />

