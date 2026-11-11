# Historias de usuario

Formato: *Como [rol], quiero [acción], para [beneficio]*. Los requisitos no funcionales están en [Requerimientos No Funcionales](Requerimientos-No-Funcionales).

## Cuentas
| ID | Historia | Criterios de aceptación |
|---|---|---|
| HU-01 | Como usuario, quiero registrarme con nombre, correo y contraseña, para acceder a las funciones. | Valida formato de correo y unicidad; contraseña cifrada; confirmación de registro. |
| HU-02 | Como usuario, quiero iniciar y cerrar sesión, para proteger mi información. | Credenciales inválidas muestran error sin revelar cuál dato falló; el cierre invalida la sesión. |
| HU-03 | Como usuario, quiero actualizar mi perfil, para mantener mis datos al día. | Permite editar nombre y contraseña. |
| HU-04 | Como administrador, quiero gestionar usuarios, para controlar el acceso. | Solo el rol Administrador accede; toda acción queda registrada. |

## Análisis de URL
| ID | Historia | Criterios de aceptación |
|---|---|---|
| HU-05 | Como usuario, quiero ingresar una URL para analizarla, para saber si es phishing antes de abrirla. | Valida el formato; devuelve resultado en menos de 5 s. |
| HU-06 | Como usuario, quiero ver el nivel de riesgo y la puntuación, para entender qué tan peligrosa es. | Muestra clasificación, puntuación y recomendaciones. |
| HU-07 | Como usuario, quiero conocer las características detectadas, para comprender por qué es riesgosa. | Lista cada indicador con su valor y descripción. |
| HU-08 | Como sistema, quiero consultar fuentes externas (Safe Browsing y VirusTotal), para reforzar el análisis. | Si una fuente falla, el análisis continúa con heurística y contenido. |
| HU-09 | Como usuario, quiero consultar mi historial de análisis, para revisar URL anteriores. | Lista por fecha con URL, riesgo y fecha; filtra por nivel. |

## Protección y alertas (extensión y Android)
| ID | Historia | Criterios de aceptación |
|---|---|---|
| HU-10 | Como usuario, quiero que la extensión analice los enlaces que visito, para recibir protección en tiempo real. | Se activa antes de cargar la página; los sitios seguros no se interrumpen. |
| HU-11 | Como usuario, quiero recibir una alerta cuando una URL sea de riesgo alto. | Mensaje con nivel y motivo; queda en Alertas. |
| HU-12 | Como usuario, quiero consultar y marcar como leídas mis alertas. | Cambia el estado a leída. |
| HU-20 | Como usuario, quiero que la extensión bloquee un sitio peligroso antes de que cargue. | Página de advertencia con motivo y puntuación; «continuar de todos modos» vale 30 minutos. |
| HU-21 | Como usuario, quiero que se revise el destino real de los enlaces de Gmail, WhatsApp e Instagram. | Se desenvuelven los redirectores conocidos y se analiza el destino final. |
| HU-22 | Como usuario, quiero un aviso cuando el texto de un enlace muestre un dominio distinto del destino. | Marca el enlace: «el texto dice X pero lleva a Y». |
| HU-23 | Como usuario de Android, quiero que se revisen en segundo plano los enlaces de WhatsApp, Instagram, correo y SMS. | Veredicto rápido en menos de 1 s; alerta con vibración si es peligroso. |
| HU-24 | Como usuario de Android, quiero que se lean los enlaces visibles en un chat abierto. | Servicio de accesibilidad limitado a mensajería y correo; solo extrae URL. |
| HU-25 | Como usuario de Android, quiero que mis toques en enlaces se revisen antes de abrirse. | Con PhishWare como navegador predeterminado, abre el navegador real solo si es seguro. |
| HU-26 | Como usuario de Android, quiero ver y activar cada permiso desde un solo lugar. | Pantalla con el estado de cada permiso. |
| HU-27 | Como usuario de Android, quiero consultar los enlaces revisados en segundo plano. | Lista separada del historial manual, con app de origen, veredicto y hora. |
| HU-28 | Como usuario, quiero que un mensaje sin enlace que pide códigos o claves se marque como sospechoso. | Análisis local; el texto no sale del dispositivo. |

## Comunidad
| ID | Historia | Criterios de aceptación |
|---|---|---|
| HU-13 | Como usuario, quiero reportar una URL sospechosa con una descripción. | Formulario con URL y descripción; queda pendiente. |
| HU-14 | Como administrador, quiero revisar y actualizar el estado de los reportes. | Estados pendiente, en revisión y resuelto; el usuario ve el cambio. |

## Educación y panel
| ID | Historia | Criterios de aceptación |
|---|---|---|
| HU-15 | Como usuario, quiero acceder a lecciones sobre phishing. | Lecciones por módulo y nivel; registra las completadas. |
| HU-16 | Como usuario, quiero realizar evaluaciones al finalizar una lección. | Calcula la puntuación y da retroalimentación. |
| HU-17 | Como usuario, quiero ganar puntos y subir de nivel. | Puntos por análisis y evaluaciones; nivel visible en el panel. |
| HU-18 | Como administrador, quiero gestionar el contenido educativo. | Crear, editar y eliminar módulos y lecciones. |
| HU-19 | Como usuario, quiero un panel con nivel, puntos, URL analizadas y amenazas. | Los indicadores se actualizan tras cada análisis. |
