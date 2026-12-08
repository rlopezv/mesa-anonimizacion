# Especificación: Mesa de anonimización

| Estado | Responsable | Revisada por | Fecha |
|---|---|---|---|
| borrador | Ramón López Viana | — | 8 de diciembre de 2026 |

Sigue la [plantilla de especificación](https://github.com/rlopezv/guia-flujos-agentes/blob/main/docs/plantillas/especificacion.md) de la guía. Describe el comportamiento del prototipo actual y lo que debe conservar cualquier cambio.

## Qué y por qué

Quien usa un chatbot público o una cuenta personal a veces necesita consultar sobre un caso con datos personales o de la organización. La primera opción es **abstraer** la consulta. Cuando no basta, la mesa sustituye los datos por marcadores antes de pegar el texto y los restaura en la respuesta, sin que nada salga del navegador.

## Criterios de aceptación

**Privacidad**

- CA-1: Ningún texto ni archivo del usuario se envía a la red. Las únicas peticiones permitidas son las de las librerías de lectura de archivos, y solo al usarlas (objetivo: ninguna, con las librerías en el repositorio).
- CA-2: La tabla de correspondencias solo existe en la memoria de la pestaña. Solo el diccionario se puede guardar en el navegador, y solo si el usuario lo marca.

**Detección**

- CA-3: Se detectan DNI y NIE con letra de control válida; los que no la tienen no se marcan.
- CA-4: Se detectan CIF, IBAN y tarjetas solo si su dígito de control es válido.
- CA-5: Se detectan correos, teléfonos españoles (9 cifras empezando por 6–9) e internacionales con prefijo, y referencias precedidas de «póliza», «expediente», «contrato», «pedido», «referencia» o «ref.».
- CA-6: Los términos del diccionario (`TIPO: término`) se detectan sin distinguir mayúsculas y con prioridad sobre la heurística de nombres.
- CA-7: Los nombres propios de dos o más palabras con mayúscula se detectan por heurística, ignorando saludos y palabras comunes; las apariciones sueltas de una parte del nombre reciben el mismo marcador.
- CA-8: Las detecciones opcionales (nombres, fechas, direcciones, IP, importes) se activan y desactivan por separado.

**Sustitución**

- CA-9: El mismo dato recibe el mismo marcador en toda la conversación, aunque cambien los espacios o las mayúsculas.
- CA-10: Las fechas se generalizan a «mes de año», no se sustituyen por marcador.
- CA-11: Los secretos (claves privadas, tokens de proveedores, `password=…`, `Bearer …`) se retiran como `[SECRETO RETIRADO]`, no entran en la tabla y se muestra un aviso para no pegarlos y rotarlos.
- CA-12: Tras sustituir, una segunda pasada avisa de los posibles restos.
- CA-13: El usuario puede desmarcar una detección y ocultar a mano un texto seleccionado con un tipo.

**Restauración**

- CA-14: Los marcadores de la respuesta se sustituyen por sus valores, aunque el chatbot altere el formato (`[PERSONA 1]`, `PERSONA_1` sin corchetes).
- CA-15: Los marcadores sin correspondencia se señalan y no se modifican.

**Archivos**

- CA-16: De PDF con texto, DOCX (cuerpo, encabezados, pies y notas) y PPTX (diapositivas y notas del orador) se extrae el texto al cuadro original. Los cambios eliminados y los comentarios de Word no se extraen.
- CA-17: Las imágenes y los PDF escaneados (hasta 20 páginas) pasan al editor, donde se tapan zonas con rectángulos opacos. La imagen resultante se regenera desde cero: las zonas no se recuperan y se pierden los metadatos.

**Uso**

- CA-18: Funciona abriendo el fichero HTML, sin servidor ni instalación.
- CA-19: Se puede usar con teclado y en pantallas de móvil; respeta el modo oscuro y la reducción de movimiento.

## Fuera de alcance

- Lectura del texto de imágenes (OCR).
- Integración con los chatbots (extensión de navegador) y bloqueo obligatorio (eso es DLP).
- Anonimización en sentido estricto: no se garantiza que no se pueda reidentificar a nadie.
- Cuasi-identificadores (cargo y sede, edad, fecha exacta de un hecho): se avisa al usuario, pero no se detectan.

## Referencias

- [Ficha de anonimización de consultas a modelos públicos](https://github.com/rlopezv/guia-flujos-agentes/blob/main/docs/fichas/anonimizacion.md).
- [Guía, página 12: Anonimización](https://github.com/rlopezv/guia-flujos-agentes/blob/main/docs/guia/12-anonimizacion.md).

## Preguntas abiertas

- ¿Se mantiene como un único HTML autocontenido o se separa en módulos con un paso de empaquetado? Ver la hoja de ruta.
- Métrica mínima aceptable de la detección de nombres (precisión y exhaustividad) en el corpus de evaluación.
