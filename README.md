# jonnymcbanjo.github.io

Static portfolio and AI-readable profile for **Jonathan ("Jonny") Stringer** — Catalog Architecture, Master Data Governance (MDM/PIM), and AI-Assisted Operations Automation.

## Architecture
- **Zero-framework static site:** Single self-contained `index.html` with inline CSS, inline SVG architecture diagrams, accessible vanilla JavaScript (copy-email + dynamic `/llms.txt` modal), and a clean light-mode `@media print` brief stylesheet.
- **Machine-readable & SEO/GEO ready:** `llms.txt` maintained in lockstep with `index.html`, structured `JSON-LD` `@graph` (`Person` + `WebSite`), Open Graph / Twitter social card (`og-card.png`), `robots.txt`, and `sitemap.xml`.
- **Static hosting:** `.nojekyll` bypasses Jekyll processing on GitHub Pages for fast, direct delivery.

## Files
- `index.html` — Primary portfolio page
- `llms.txt` — Structured plain-text summary for AI agents & evaluators
- `og-card.png` — `1200x630` Open Graph / social preview card
- `favicon.svg`, `favicon-32x32.png`, `apple-touch-icon.png` — Geometric `JS` monogram icons
- `robots.txt`, `sitemap.xml` — Search & AI crawler directives
- `.nojekyll` — Direct static asset serving on GitHub Pages

## Local Preview
```bash
python3 -m http.server 8000
```
Then open `http://127.0.0.1:8000/`.
