# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this
repository.

## Overview

Adam Comer's personal website (adambcomer.com), a static site built with [Hugo](https://gohugo.io/)
and styled with Tailwind CSS v4. Content includes a home page, a blog (with a multi-part "Build a
Simple Database" series), photography albums, and experience/projects pages.

## Commands

- `make install` — install npm dependencies
- `make dev` — run the Hugo dev server with live reload
- `make build` — production build (`hugo --minify`) into `public/`
- `make serve` — build, then serve `public/` with `npx serve`
- `make clean` — remove `public/` and `resources/` (Hugo's generated asset cache)
- `make sync-originals IP=<host>` — rsync local RAW/original photos in `tools/images/originals/`
  **up** to the same path (`~/personal/website/tools/images/originals/`) on a remote host
- `make upload-images` — `rclone copy` both `tools/images/originals/` and `tools/images/web/` to the
  matching `originals/` and `web/` prefixes on the `r2images` remote (Cloudflare R2 bucket
  `com-adambcomer-images`), setting a one-year immutable `Cache-Control` header; it takes no
  arguments
- `make convert-images DIR=<src> DEST=<dir> [OUT=<json>]` — run the photo pipeline (see below)
- `npm run format` — format the codebase with `oxfmt` (config in `.oxfmtrc.json`: no semicolons,
  single quotes, no trailing commas, prose-wrap always); no `make` target for this. It also reflows
  Markdown and HTML templates, so template code that must not be wrapped needs guarding (see the
  `prettier-ignore` comment and comma-joined srcsets in `layouts/_markup/render-image.html`)

There is no test suite or linter beyond `oxfmt` formatting.

## Architecture

**Styling pipeline**: `assets/main.css` is the single Tailwind entrypoint (`@import 'tailwindcss'`),
which imports the custom Material Design 3 theme through `assets/material/theme.css` (which in turn
imports `tokens.css`, `colors.module.css`, `typography.module.css`, `shape.module.css`,
`theme.light.css`, `theme.dark.css`). There is no `tailwind.config.js`; Tailwind v4 is configured in
CSS, and class detection comes from Tailwind's automatic source scanning plus
`@source "hugo_stats.json"` (Hugo's `buildStats`, mounted at `assets/notwatching/hugo_stats.json`
and used as a CSS cachebuster in `hugo.toml`). CSS is compiled in `layouts/partials/css.html` via
Hugo's `css.TailwindCSS` pipe and inlined into `<head>` through a `templates.Defer` block in
`layouts/partials/head.html` — there is no separate compiled CSS file shipped. Class names like
`surface`, `on-surface-text`, `primary-text`, `secondary-container`, `display-large`,
`headline-small`, `title-large`, `body-large`, `label-large` are custom Material Design 3
tokens/typography utilities defined in the `material/*.css` files, not stock Tailwind classes.

`hugo_stats.json` is checked in. Any build after a layout's classes change regenerates it, and the
regenerated file belongs in the same change; otherwise Tailwind's class list falls out of step with
the layouts.

**Content-type-driven layouts**: Hugo selects layouts by content section and an explicit `layout:`
front matter key, not by convention alone. Each content section under `content/` has a matching
directory under `layouts/`:

- `content/blog/*.md` → `layouts/blog/post.html` (front matter: `layout: post`, `author`,
  `createDate`, `updateDate`, `image`, `imageAlt`, `canonical`)
- `content/blog/simple-database/*` → `layouts/blog/simple-database/section.html` for the series
  index (front matter: `layout: simple-database`), individual posts still use
  `layouts/blog/post.html`
- `content/blog/_index.md` → `layouts/blog/section.html`, which hardcodes a card for the
  simple-database series and lists the other posts
- Every photography page is a section `_index.md`, not a leaf page: `content/photography/_index.md`
  uses `layouts/photography/section.html`, year pages (`<year>/_index.md`, `layout: year`) use
  `year.html`, and month albums (`<year>/<month>/_index.md`, `layout: album`) use `album.html`. An
  album's `photos:` front matter is an `assets/`-relative path to its `photos.json` (see below), and
  `header`/`subheader` drive its headings and its `llms.txt` entry
- Root pages (`experience.md`, `projects.md`, `_index.md`, `404.md`) map to `layouts/page/*.html`

**Photography albums**: each album under `assets/photography/<year>/<month>/photos.json` is a JSON
array of pre-generated `<picture>` source sets (srcset per image type, dimensions, alt/caption text)
that `layouts/photography/album.html` unmarshals and renders directly — photos are not processed
through Hugo image pipelines at build time the way blog cover images are.

**Front matter dates**: blog posts use `createDate`/`updateDate` rather than Hugo's
`date`/`lastmod`. The `[frontmatter]` block in `hugo.toml` maps them (falling back to git commit
dates via `enableGitInfo`), which drives sorting and sitemap `<lastmod>`. `archetypes/default.md` is
Hugo's stock TOML archetype and matches none of the site's YAML front matter, so copy an existing
page in the same section instead of running `hugo new`.

**`/llms.txt`**: a custom `llms` output format on the home page (see `hugo.toml`), rendered by
`layouts/home.llms.txt` from the content tree. Every page's `description` front matter becomes its
entry, so new posts and albums need a real `description`.

**RSS feeds**: `/index.xml` and `/blog/index.xml` both list every blog post, series posts included,
through the shared `layouts/partials/rss.xml` (called from `layouts/home.rss.xml` and
`layouts/blog/section.rss.xml`). Hugo's built-in feeds would leave out posts in subsections and
include non-blog pages. Blog post cards are rendered by `layouts/partials/blog-card.html`, and the
home and projects pages show the three newest non-`deprecated` posts via
`layouts/partials/recent-posts.html`.

**Redirects**: `static/_redirects` holds 301s in Cloudflare Pages format (old `.html` URLs, project
subdomains, removed photo pages). Add an entry whenever a page is moved or removed.

**Head/meta partials**: `layouts/partials/head.html` is the general `<head>` (OpenGraph, JSON-LD
Person schema, font preload, CSS). Blog posts and albums use their own head variants
(`blog-post-head.html`, `album-head.html`) for content-specific meta tags — check these when adding
new content types instead of assuming `head.html` covers everything.

**Images**: Hugo's image processing (`resources.Get` + `.Fill`/`.Resize`) is used for portrait and
blog cover images throughout layouts, generating resized/cropped variants cached under
`resources/_gen/`. `resources/` and `public/` are gitignored build artifacts — never hand-edit files
there. Blog cover images (`image:` front matter) are resolved with `resources.Get`, so they live
under `assets/images/`. Images inside post Markdown go through the render hook
`layouts/_markup/render-image.html`, which turns them into a responsive avif/jpeg `<picture>`. It
resolves the path against the page's resources first, then an ancestor section's (in-content blog
images live in `content/blog/images/`, so they are resources of the `/blog` section), then
`assets/`.

**Fonts**: Roboto and Roboto Mono are self-hosted from the `@fontsource-variable` npm packages.
`hugo.toml` mounts their weight-axis woff2 files to `/fonts/<family>/`, and `assets/fonts.css`
declares them with absolute URLs, since the CSS is inlined and relative URLs would resolve against
each page. `fonts.css` was generated from the packages' `wght.css`/`wght-italic.css`, so regenerate
it after upgrading them. Each head partial preloads the latin Roboto file.

**Blog content typography**: prose rendering (headings, paragraphs, lists, code blocks, images)
inside blog `.Content` is styled via `.blog-content` rules in `assets/main.css`, not Tailwind's
typography plugin.

**Photo processing pipeline** (`tools/images/`, outside the Hugo build):
`img_conv.zsh <dir> <dest-dir> <out-json>` (invoked via
`make convert-images DIR=... DEST=... [OUT=...]`) converts every original photo in `<dir>` into
resized jxl/avif/jpeg variants at six sizes (8.3MP down to 230KP), uploading nothing itself — it
writes files to `<dest-dir>` and collects the per-image photo-entry JSON fragments (`path`, `src`,
`srcWidth`/`srcHeight`, `sources[].srcset`) into a single JSON array written to `<out-json>`, ready
to paste into an album's `photos.json` (see Photography albums above; `header`/`subheader`/`alt` are
left blank for manual fill-in). Requires `magick`, `identify` (ImageMagick), and `jq`. Generated
URLs are rooted at `https://images.adambcomer.com`, matching the `r2images` R2 bucket that
`make upload-images` pushes processed images to. `tools/images/originals/` and `tools/images/web/`
are gitignored — `make sync-originals` pushes originals to a remote host; processed output is
uploaded via `make upload-images` rather than committed.
