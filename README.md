# 🦊 kEnAi MSG — Minimalist Site Generator

[![Lint](https://github.com/jonmircha/kenai-msg/actions/workflows/lint.yml/badge.svg)](https://github.com/jonmircha/kenai-msg/actions/workflows/lint.yml)
[![Versión](https://img.shields.io/badge/versión-1.0.1-blue.svg)](CHANGELOG.md)
[![PHP](https://img.shields.io/badge/PHP-8.0%2B-777BB4.svg)](https://www.php.net/)
[![Licencia: MIT](https://img.shields.io/badge/licencia-MIT-green.svg)](LICENSE)

Un generador de sitios web minimalista hecho con **Vanilla PHP**, **sin dependencias de terceros**. Acepta contenido en **HTML**, **Markdown** y **PHP**, con metadatos en **YAML** y un parser de Markdown propio (**MarKenai**) con soporte estilo GitHub, diagramas **Mermaid** y _safe mode_.

Es el molde para sitios de contenido: blogs, documentación, portafolios. Para una app con usuarios y roles, usa [kEnAi MAG](https://github.com/jonmircha/kenai-mag); para una herramienta de un solo archivo, [kEnAi MOG](https://github.com/jonmircha/kenai-mog).

---

## 💡 Una sola carpeta, sin paso de _build_

Los generadores estáticos (Eleventy, Astro, Jekyll, Hugo…) dividen el proyecto en una carpeta de **origen** y otra de **compilado**, y piden un **paso de _build_**. En kEnAi MSG **todo vive en una sola carpeta**: el HTML se **renderiza al vuelo en cada petición**.

```text
SSG tradicional                  kEnAi MSG
─────────────────────────        ─────────────────────────
src/    → (build) → dist/        content/  → (se sirve tal cual)
escribes           publicas      escribes y publicas: es lo mismo
```

El contenido **es** el sitio: editas y listo. De ahí el nombre: **M**inimalist **S**ite **G**enerator (no _Static_).

---

## 📋 Qué trae

- **Contenido en `.md`, `.html` y `.php`**, con FrontMatter YAML.
- **MarKenai**: GFM de uso común, IDs en los encabezados, tablas, _task lists_ y diagramas **Mermaid**, sin librerías.
- **Layouts y partials** (`page`, `post`) con URLs amigables.
- **Blog** con etiquetas (`/categorias/<tag>`), paginación (`/blog/page/N`) y búsqueda (`/busqueda?q=`).
- **Borradores y publicación programada**: `draft: true` y `date` futura.
- **SEO automático**: canonical, Open Graph y Twitter Cards.
- **`/sitemap.xml`, `/feed.xml` y `/robots.txt`**, generados al vuelo.
- **Prism y Mermaid auto-hospedados**: sin CDN.
- **Seguridad de fábrica**: anti _path traversal_, CSP y cabeceras, _safe mode_ y saneo de URLs.

---

## 🚀 Instalación

Requisitos: **PHP 8.0+** y Apache, Nginx o el servidor embebido de PHP.

```bash
git clone https://github.com/jonmircha/kenai-msg.git
cd kenai-msg
php -S localhost:8084 router.php
```

Abre `http://localhost:8084`. Para ver los errores y los borradores en los listados, antepón `APP_DEBUG=1`.

> El `router.php` existe **solo para el servidor de desarrollo**: hace que `php -S` se comporte como Apache con el `.htaccess` (sirve los estáticos, bloquea `app/` y `content/` y enruta el resto a `index.php`).

Los datos de tu sitio van en `app/config/site.yml`:

```yaml
title: Mi Sitio Web
description: Descripción de mi sitio
author: Tu Nombre
# url: https://misitio.com   # opcional en local; en producción, fíjala
```

---

## 📁 Estructura

```text
kenai-msg/
├── app/            # el motor (bloqueado por HTTP)
│   ├── config/     # site.yml
│   ├── core/       # MarKenai, ContentFile, YamlParser y helpers
│   ├── layouts/    # page.php y post.php
│   ├── partials/   # metatags, header, footer y search
│   └── cache/      # plantillas .php compiladas (autogenerada)
├── content/        # tu sitio: .md, .html y .php (bloqueado por HTTP)
├── assets/         # CSS y JS, con Prism y Mermaid
├── img/
├── index.php       # front controller
└── router.php      # solo para el servidor de desarrollo
```

---

## ✍️ Tu primera página

Cada archivo de `content/` es una ruta: `content/hola.md` se sirve en `/hola`.

```markdown
---
layout: page
title: Hola
description: Mi primera página
tags: ["paginas"]
date: 2026-12-08
---

Este es el contenido en **Markdown**.
```

---

## 📖 Documentación completa

El manual —formatos, FrontMatter, MarKenai, Mermaid, layouts, helpers, SEO, sitemap y seguridad— está en [`content/acerca.md`](content/acerca.md). Con el sitio corriendo se lee en `/acerca`, renderizado por el propio motor.

---

## 🎨 Hazlo tuyo

- **El contenido**: cambia los artículos de `content/blog/` y las páginas de ejemplo por los tuyos. `blog.php`, `busqueda.php`, `categorias.php` y `404.md` son las plantillas de esas rutas: se adaptan, no se borran.
- **La marca**: edita las variables `:root` de `assets/styles.css` y reemplaza `img/favicon.png` e `img/kEnAi.png`.

---

## 🚀 Despliegue

- **Apache**: funciona tal cual. El `.htaccess` de la raíz es el front controller y bloquea `app/` y `content/`.
- **Nginx**: ignora el `.htaccess`. Enruta todo a `index.php` y bloquea los directorios internos:

  ```nginx
  location ~ ^/(app|content)/ { deny all; return 403; }
  ```

- **En producción, fija `url`** en `site.yml`: así la URL canónica es estable y no depende del encabezado `Host`.

---

## 📝 Licencia

**MIT** — ver [`LICENSE`](LICENSE). El historial de versiones está en [`CHANGELOG.md`](CHANGELOG.md).

## 👤 Autor

[**Jonathan MirCha**](https://jonmircha.com)
