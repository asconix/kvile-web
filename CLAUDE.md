# Kvile website

Static site for the Kvile theme, **generated from the `../kvile` repo** (`node generate-site.mjs`). Served as-is by GitHub Pages from the `main` branch root (`CNAME` is set).

## Rules
- Don't hand-edit generated pages (`index.html`, `palette.html`, `book/`, …). Change the generator in `../kvile`, regenerate, then copy the result here.
- Assets: `wallpapers/`, `screenshots/`, `fonts/`, `download/`, `og.png`, `sitemap.xml`, `robots.txt`.
- No build step, no dependencies. Preview with `python3 -m http.server`.
