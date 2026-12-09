# MEMORY.md

Dónde nos quedamos en **kEnAi MSG**. Estado, pendientes y decisiones con su fecha y su porqué. La regla vive en `CLAUDE.md`; aquí, la razón por la que existe.

## Estado

- **2026-12-08**: **v1.0.1 publicada** el 2026-11-11, con su tag anotado y su release en GitHub. El repositorio es público ([jonmircha/kenai-msg](https://github.com/jonmircha/kenai-msg)) y corre el lint de PHP en cada push (`.github/workflows/lint.yml`).
- **jonmircha.com v11 corre sobre una copia de este motor**, aplanada en la raíz de su proyecto (`~/Sync/My/Taller/jonmircha/web`). `helpers.php`, `ContentFile.php` y `YamlParser.php` son idénticos; `MarKenai.php` solo difiere en `setExternalLinksNewTab()`, que nació allá (ver «Pendientes»).
- **Los arreglos viajan en los dos sentidos.** Los dos de MarKenai de la v1.0.1 se encontraron construyendo la v11 y se hicieron en los dos repos.

## Decisiones

- **2026-06-11 · Sin paso de _build_.** Jonathan dejó Eleventy y Astro justo para no tener una carpeta de origen y otra de compilado. El HTML se renderiza en cada petición desde una sola carpeta; no se agrega un exportador estático.
- **2026-06-11 · MarKenai en lugar de Parsedown.** Para que el motor no tenga dependencias de terceros: Parsedown se borró y el parser es propio.
- **2026-06-11 · `content/` fuera de `app/`.** El motor es autocontenido en `app/`; `content/` son los datos del autor, y así se ve a primera vista qué es de quién.
- **2026-06-11 · Prism y Mermaid auto-hospedados.** La CSP es `script-src 'self'`: un CDN la rompería. Mermaid (11.15.0, 3.3 MB) viene en el repo y solo se descarga en las páginas que tienen un diagrama.
- **2026-11-11 · Identidad kEnAi homologada con MAG y MOG.** Los tres generadores comparten paleta, imagotipo y favicon, con tema claro y sin emoji en el título.
- **2026-12-08 · README corto y `content/acerca.md` como manual.** El README había llegado a 674 líneas, repetía casi todo `acerca.md` y ya se había desincronizado del código: seguía mostrando los colores de antes de la v1.0.1 y pedía descargar Mermaid, que viene incluido desde la v1.0.0. Ahora tiene 137 líneas —qué es, cómo se instala, la estructura y cómo se despliega, al estilo de MAG y MOG— y manda al manual, que es lo único que tiene el detalle. Los colores ya no se copian en ningún documento: viven en `assets/styles.css`.

## Pendientes

- [ ] **MarKenai: un segundo párrafo con sangría dentro de un ítem de lista sale pegado al primero.** Es el fallo conocido que quedó tras el arreglo de la v1.0.1; hoy no afecta a ningún artículo de jonmircha.com.
- [ ] **Decidir si `setExternalLinksNewTab()` sube al motor.** En la v11, desde el 2026-10-21, los enlaces del Markdown hacia otro dominio abren en pestaña nueva (`target="_blank" rel="noopener noreferrer"`). Subiría como opción apagada por defecto, con su línea en el CHANGELOG. **Lo decide Jonathan.**
