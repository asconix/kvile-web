# Kvile website

The static website of the Kvile color theme, served as-is by GitHub Pages from the root of `main`.
No build step and no dependencies here.

**This repo is a published copy.** The canonical source is `web/` in the theme repo
[`asconix/kvile`](https://github.com/asconix/kvile), generated there with:

```sh
node generate-landing.mjs web
```

Do not hand-edit `index.html`, `palette.html` or `sitemap.xml` here: change the generator in the
theme repo, regenerate, then copy `web/` over this folder. The full procedure is in `asconix/kvile`
under `docs/runbooks/publish-website.md`, and the reasons are in `docs/adr/0006-web-folder-and-pages.md`.

## Preview
```sh
python3 -m http.server     # then open http://localhost:8000
```

## Contents
| Path | What |
|---|---|
| `index.html`, `palette.html` | landing page and palette page (generated) |
| `og.png`, `robots.txt`, `sitemap.xml` | social preview image, crawler files |
| `screenshots/` | only the screenshots the site uses (`.webp`, `-t.webp` thumbnails, `index.json`) |
| `books/` | the e-books (PDF, EPUB) with covers and sample pages |
| `download/` | the free pack (zip) |
| `fonts/`, `wallpapers/` | assets used by the pages |

`README.md`, `CLAUDE.md`, `.claude/` and `.nojekyll` belong to this repo and must be kept when
syncing from `web/`.

## Documentation
Design documents (architecture, decisions, runbooks) live in the theme repo, `asconix/kvile`. They
are deliberately not kept here, because everything in this repo is published on the website.

Copyright 2026 Christoph Pilka.
