# batangas-city-homepage — Static homepage design prototype for the City Government of Batangas

> **Status:** Finished · **Last commit:** 2026-10-13 · **Commits:** 13 · **Started:** 2026-10-06 · **Visibility:** Public
> **Client / owner:** Unknown (City Government of Batangas is the subject of the design) · **Type:** Mockups (static website)

## What it is
A static multi-page HTML prototype of an official website for the City Government of Batangas, titled "Mockup 8, Drawn to Life". It uses an ink-and-wash illustration style and sample content; the original README states it is not a live government site. Pages cover the home page, about, government, officials and individual official pages, mayor and congresswoman, offices (BPLO, CDRRMO, civil registrar, engineer, health, information, PESO, planning, social welfare, tourism, treasurer), services, forms, news, events, bids, jobs, ordinances, projects, transparency, barangays, heritage, contact, privacy, terms, accessibility, and 404/500 pages.

## Status
- **Where it stands:** Delivered as a design presentation. The last commit ("Mockup 8 at f705732") is a published copy of the mockup; no further work is recorded after 2026-10-13. No status or plan documents.
- **Related repos:** Published copy of Mockup 8 from `BatangasCityTwo` (all files also in `BatangasCity2027`).

## Tech stack
Plain HTML, CSS (`assets/css/style.css`) and vanilla JavaScript (`assets/js/main.js`) with GSAP and ScrollTrigger vendored under `assets/js/vendor/`. Self-hosted fonts (Archivo, Cormorant). Data files for search and the shell in `assets/data/`. Web manifest included. `.nojekyll` suggests GitHub Pages hosting. No build step, package manager or backend.

## Repository layout
```
*.html                 about 60 pages (index, offices, officials, news, services, ...)
assets/css/            style.css
assets/js/             main.js and vendored GSAP / ScrollTrigger
assets/data/           pages.js, shell.js, coast.js/json, sto-nino.ics
assets/art/            ink SVGs and wash images (illustration layers)
assets/images/         seal, portraits, icons, per-page share images
assets/fonts/          woff2 fonts
manifest.webmanifest, .nojekyll, README.md
```

## Run locally
1. Prerequisites: any static file server (or open `index.html` directly).
2. Configuration: none.
3. Commands: e.g. `python -m http.server` in the repo root, then open `http://localhost:8000`.
4. Sign-in: none.

## Deployment
Not documented. The `.nojekyll` file indicates it is meant to be served as a static site, likely GitHub Pages.

## Key documents
- `README.md` (original, one paragraph, below)

<!-- For a repo that already had a README: everything above is the new standard summary. The original README follows unchanged below this line. -->
---

## Original README
# Batangas City homepage prototype

A homepage design prototype for the official website of the City Government of Batangas (Mockup 8, "Drawn to Life"). Sample content; not a live government site.
