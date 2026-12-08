# Mesa de anonimización

Página web que prepara un texto antes de pegarlo en un chatbot público y restaura después la respuesta. Todo se procesa en el navegador: el texto y los archivos no salen del equipo.

> [!WARNING]
> **Prototipo (madurez 1).** Funciona, pero no tiene tests ni se ha evaluado con un corpus. La detección de nombres es heurística. Es **seudonimización**, no anonimización: los datos siguen siendo personales para quien tiene la tabla de correspondencias. Trabajo personal; no representa la posición de ningún organismo ni empresa.

## Qué hace

1. Detecta en el texto DNI/NIE, CIF, IBAN, tarjetas, correos, teléfonos, referencias (póliza, expediente…), IP, direcciones, fechas, importes, secretos (claves, tokens) y nombres, además de los términos de un diccionario propio.
2. Sustituye cada dato por un marcador estable en toda la conversación (`[PERSONA_1]`, `[CUENTA_1]`…), generaliza las fechas a mes y año y **retira** los secretos sin posibilidad de restaurarlos.
3. Hace una segunda pasada sobre el resultado para avisar de restos.
4. Restaura la respuesta del chatbot sustituyendo los marcadores por los valores reales.
5. Extrae el texto de PDF, DOCX y PPTX, y permite tapar zonas de capturas y de páginas escaneadas.

## Uso

Abre [`src/index.html`](src/index.html) en el navegador. No necesita servidor ni instalación. Las librerías para leer PDF y Word se descargan solo al usarlas (ver la hoja de ruta: está previsto incluirlas en el repositorio).

## Contexto

Es el prototipo de la «mesa de preparación» que describe la ficha de anonimización de la [Guía de flujos de trabajo con agentes](https://github.com/rlopezv/guia-flujos-agentes/blob/main/docs/fichas/anonimizacion.md). La ficha explica cuándo usarla, qué otras opciones hay (DLP, pasarela, extensión) y por qué antes de anonimizar conviene **abstraer** la consulta.

## Documentación

| Ruta | Qué es |
|---|---|
| [`docs/especificacion.md`](docs/especificacion.md) | Qué debe hacer la herramienta: criterios de aceptación |
| [`ROADMAP.md`](ROADMAP.md) | Trabajo pendiente |
| [`AGENTS.md`](AGENTS.md) | Instrucciones para agentes que trabajen en el repositorio |

## Licencia

Código: [EUPL 1.2](LICENSES/EUPL-1.2.txt). Documentación: [CC BY 4.0](LICENSES/CC-BY-4.0.txt). Detalle en [`LICENSE.md`](LICENSE.md).
