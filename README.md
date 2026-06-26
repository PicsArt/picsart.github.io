# picsart.github.io

GitHub Pages **org root** for `https://picsart.github.io/`.

Serves the host-root files that project pages cannot:
- `robots.txt` — crawler directives + sitemap pointer (crawlers only read robots.txt from the host root).
- `sitemap.xml` — a **sitemap index** referencing each project page sitemap (e.g. `picsart-mcp-cli-docs`).
- `index.html` — landing page that redirects to the primary docs.

Project pages (e.g. `https://picsart.github.io/picsart-mcp-cli-docs/`) are served from their own repos and are unaffected by this one.

## Adding a new project sitemap
Append a `<sitemap>` entry to `sitemap.xml` pointing at the new project page sitemap.
