# Hoja de ruta

| Revisado | Estado |
|---|---|
| 8 de diciembre de 2026 | Prototipo (madurez 1) importado. Sirve de caso V3 «desde cero» de la guía |

Este repositorio es también la validación **V3** de la [guía](https://github.com/rlopezv/guia-flujos-agentes): un proyecto pequeño desarrollado con OpenCode siguiendo el arquetipo A9 (desarrollo agéntico) y una especificación aprobada. Anotar en cada punto qué funcionó y qué no.

## 1. Base para trabajar con agentes (madurez 1 → 2)

- [ ] Aprobar [`docs/especificacion.md`](docs/especificacion.md) (revisión humana antes de planificar).
- [ ] Separar la lógica de detección, sustitución y restauración de `src/index.html` en un módulo JavaScript sin dependencias del DOM, que la página siga cargando sin paso de empaquetado (CA-18).
- [ ] Tests con `node --test` sobre ese módulo: al menos uno por criterio de aceptación CA-3 a CA-15, solo con datos sintéticos.
- [ ] Comando de comprobación único (`node --test`) y workflow de GitHub Actions que lo ejecute.
- [ ] Añadir el comando a `AGENTS.md` y a `opencode.jsonc`.

## 2. Privacidad verificable (madurez 2 → 3)

- [ ] Incluir pdf.js y JSZip en el repositorio con versiones fijadas y hash, en lugar de cargarlos de una CDN (CA-1).
- [ ] Política de seguridad de contenido (CSP) en la página que impida cualquier conexión saliente.
- [ ] Test de navegador (Playwright) que compruebe que no hay peticiones de red al procesar texto y archivos.

## 3. Calidad de la detección

- [ ] Corpus de evaluación sintético (cartas, reclamaciones, correos, informes) con los datos marcados.
- [ ] Medir precisión y exhaustividad por tipo; publicar los resultados en `docs/`.
- [ ] Mejorar la heurística de nombres con los fallos del corpus.

## 4. Publicación

- [ ] Revisar el repositorio y hacerlo público.
- [ ] Enlazarlo desde la ficha de anonimización de la guía (punto 2.3 de su hoja de ruta) cuando alcance madurez 2.
- [ ] Publicar la página con GitHub Pages para usarla sin descargarla.
