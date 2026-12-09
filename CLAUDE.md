# CLAUDE.md

Guía para Claude Code (claude.ai/code) al trabajar en este repositorio.

## Qué es esto

**kEnAi MSG — Minimalist Site Generator.** PHP vanilla (8.0+), **sin dependencias de
terceros**. Aunque se llame «Generator», **no** es un generador de sitios estáticos:
**no hay paso de build ni división `src/`→`build/`**. Renderiza el HTML **al vuelo en
cada petición** desde una sola carpeta. Es una decisión de diseño deliberada (el autor
dejó Eleventy y Astro justo para no tener el modelo de dos carpetas con build). No
agregues un exportador estático ni un pipeline de build.

Requiere PHP 8.0+ (`str_starts_with`, `str_ends_with`, `str_contains`).

**Lee [MEMORY.md](MEMORY.md) antes de un cambio estructural**: el estado actual, los
pendientes y el porqué de cada decisión, con su fecha. **Git**: se trabaja directo en
`main`; el commit, solo cuando Jonathan lo pide, y el push lo hace siempre él.

## Comandos

```bash
# Servidor de desarrollo — usa router.php (ver abajo), no 'php -S' pelón
php -S localhost:8084 router.php

# Desarrollo con errores visibles y borradores/programados en los listados
APP_DEBUG=1 php -S localhost:8084 router.php

# Comprobar la sintaxis de un archivo PHP (no hay tests ni configuración de linter)
php -l ruta/al/archivo.php
```

**No hay tests automáticos, ni build, ni composer/npm.** La verificación es levantar el
servidor de desarrollo y hacer `curl` a las rutas. Si cambias algo de seguridad
(`.htaccess`, bloqueo de directorios), verifícalo contra un **Apache** real: `php -S`
ignora el `.htaccess`. El destino de despliegue es Apache (el `.htaccess` de la raíz es
el front controller); `router.php` solo existe para que el servidor de desarrollo de PHP
se comporte como Apache (sirve los estáticos, bloquea `app/` y `content/` y enruta el
resto a `index.php`).

## El recorrido de una petición (se leen juntos para entender el todo)

1. **`.htaccess`** (Apache) o **`router.php`** (desarrollo) → todo lo que no sea un
   archivo estático real va a **`index.php`** (front controller). `app/` y `content/`
   están bloqueados para el acceso HTTP directo.
2. **`index.php`**: define `$debug` a partir de `APP_DEBUG`, manda las cabeceras de
   seguridad (CSP, etc.), normaliza `$uri` y despacha:
   - **Rutas dinámicas especiales** (generan la salida y hacen `exit`, sin layout):
     `/sitemap.xml`, `/feed.xml`, `/robots.txt`.
   - **Rutas amigables**: `/categorias/<tag>` → `content/categorias.php` (define
     `$_GET['tag']`); `/blog/page/N` → `content/blog.php` (define `$_GET['page']`).
   - **Por defecto**: resuelve `content/<uri>.{md,html,php}`, **confinado a
     `content/` con `realpath()`** (la defensa contra _path traversal_).
3. **`app/core/ContentFile.php`** separa el FrontMatter YAML del cuerpo
   (`splitFrontMatter()` es el único lugar donde se lee el FrontMatter). La
   interpolación `{{ var }}` corre **solo en `.md` y `.html`** (nunca en `.php`).
4. **Render por extensión**: `.md` → **MarKenai** (`setSafeMode(false)`); `.php` →
   `renderTemplate()` (`include` cacheado desde `app/cache/`, **nunca `eval`**);
   `.html` → tal cual.
5. **Layout** (`app/layouts/page.php` o `post.php`, según el `layout` del FrontMatter,
   con el nombre validado): envuelve el contenido y trae los parciales de
   `app/partials/` (`metatags`, `header`, `footer`, `search`).

## Piezas clave

- **`app/core/MarKenai.php`** — el parser de Markdown propio (reemplazó a Parsedown,
  que se borró). GFM de uso común: encabezados con IDs únicos, código cercado
  (`language-*` para Prism), Mermaid (`<pre class="mermaid">`), tablas, _task lists_,
  emojis, _safe mode_ y saneo de URLs (siempre bloquea `javascript:` y `data:`). No
  trae notas al pie.
- **`app/core/helpers.php`** — consultas de contenido y generadores. Los items que
  devuelven `getCollection()`, `getAllSiteContent()` y `getAllPosts()` tienen la forma
  `['url', 'data' => <frontmatter>, 'filepath']`. También: `isPublished()` (filtra
  borradores y fechas futuras), `paginate()`, `loadSiteConfig()` y
  `renderSitemap()`/`renderFeed()`/`renderRobots()`. Se memoiza por petición con una
  caché `static` en `getAllSiteContent()`.
- **`app/config/site.yml`** — `url` es **opcional**: si falta, se deriva de la petición
  (en producción, fíjala para tener URLs canónicas estables). También `ogImage`,
  `twitter` y `perPage`.

## Cómo se escribe el contenido

- Dentro de una **plantilla de contenido `.php`** están disponibles `$page` (claves:
  `meta`, `filepath`, `uri`, `layout`, `base`, `site`; ojo: **no trae `content`**, que
  solo existe en los layouts), `$site` y todas las funciones helper. Escapa siempre la
  salida con `htmlspecialchars`; filtra y compara con el valor **crudo**, no con el ya
  escapado.
- **Campos opcionales del FrontMatter**: `image` (imagen social), `draft: true` (lo
  oculta de listados, búsqueda y sitemap) y `sitemap: false` (lo saca del sitemap).
  Los borradores y las fechas futuras se ocultan en producción y se muestran con
  `APP_DEBUG`; el acceso directo por URL nunca se bloquea.
- `$page['base']` (el prefijo de ruta, independiente del host) es para los assets y
  los enlaces internos; `$site['url']` es la base absoluta para la canónica y Open
  Graph.

## Convenciones y trampas

- **Un `?>` dentro de un comentario `//` cierra el bloque PHP** (dentro de `/* */`
  no). Ya ha mordido a este código: nunca escribas `?>` en un comentario de una línea.
- **`README.md` es la entrada corta; `content/acerca.md`, el manual completo** (la
  documentación del sitio, que MarKenai renderiza en vivo en `/acerca`). **Ya no se
  mantienen iguales** (desde el 2026-12-08): el detalle —helpers, sintaxis de
  MarKenai, SEO, sitemap, seguridad— vive solo en `acerca.md`, y el README lo enlaza.
  Al editar `acerca.md`, evita los triples acentos graves anidados (usa una cerca de
  cuatro para mostrar la sintaxis literal de ```` ```mermaid ````).
- **Mermaid es auto-hospedado**: el layout solo emite el script de carga si la página
  renderizó un `<pre class="mermaid">` real, y `assets/js/mermaid-init.js` solo baja el
  pesado `assets/js/mermaid.min.js` (incluido en el repo, Mermaid 11.15.0) cuando hay
  diagramas. Mantén la CSP estricta (`script-src 'self'`) y no agregues CDNs: en
  general, auto-hospedar gana sobre un CDN (Prism también está vendorizado).
- **`content/` se queda en la raíz** (no dentro de `app/`), a propósito: el motor es
  autocontenido en `app/`, y `content/` son los datos del autor.
- **Errores**: en producción se ocultan (se registran con `error_log`); con
  `APP_DEBUG=1` se muestran. El `catch` de nivel superior es `\Throwable` y limpia los
  búferes de salida.
