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
  single quotes, no trailing commas, prose-wrap always); no `make` target for this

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

**Content-type-driven layouts**: Hugo selects layouts by content section and an explicit `layout:`
front matter key, not by convention alone. Each content section under `content/` has a matching
directory under `layouts/`:

- `content/blog/*.md` → `layouts/blog/post.html` (front matter: `layout: post`, `author`,
  `createDate`, `updateDate`, `image`, `imageAlt`, `canonical`)
- `content/blog/simple-database/*` → `layouts/blog/simple-database/section.html` for the series
  index (front matter: `layout: simple-database`), individual posts still use
  `layouts/blog/post.html`
- `content/photography/**/_index.md` (year/month sections) → `layouts/photography/year.html` /
  `section.html`; leaf albums use `layouts/photography/album.html`, which reads a `photos` JSON
  resource (see below) rather than page bundle images
- Root pages (`experience.md`, `projects.md`, `_index.md`, `404.md`) map to `layouts/page/*.html`

**Photography albums**: each album under `assets/photography/<year>/<month>/photos.json` is a JSON
array of pre-generated `<picture>` source sets (srcset per image type, dimensions, alt/caption text)
that `layouts/photography/album.html` unmarshals and renders directly — photos are not processed
through Hugo image pipelines at build time the way blog cover images are.

**Head/meta partials**: `layouts/partials/head.html` is the general `<head>` (OpenGraph, JSON-LD
Person schema, Google Fonts, CSS). Blog posts and albums use their own head variants
(`blog-post-head.html`, `album-head.html`) for content-specific meta tags — check these when adding
new content types instead of assuming `head.html` covers everything.

**Images**: Hugo's image processing (`resources.Get` + `.Fill`/`.Resize`) is used for portrait and
blog cover images throughout layouts, generating resized/cropped variants cached under
`resources/_gen/`. `resources/` and `public/` are gitignored build artifacts — never hand-edit files
there.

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
