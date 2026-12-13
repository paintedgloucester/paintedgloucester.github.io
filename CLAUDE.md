# Painted Gloucester — notes for Claude

A free public field guide to painting Cape Ann, Massachusetts. Live at
https://paintedgloucester.github.io/. Full description of every folder and tool: @README.md

This file is Claude's memory for this site. It is loaded at the start of every session that has
this repository attached. When the owner corrects you or states a lasting preference, add it
under "Owner's standing preferences" and commit it, so the next session knows.

This repository is public and this file is served on the live site. Never put anything private in it.

## How the site works

- Plain HTML, CSS and JavaScript on GitHub Pages. **Every push to `main` deploys the live site**
  (`.github/workflows/pages.yml`), which checks the scripts parse, runs `node tools/build.mjs`,
  publishes, then tells IndexNow which pages changed. There is no staging copy.
- Hand-edited sources: `index.html`, `brief.html`, `css/`, and the data files in `js/`
  (`data.js` for works and sites, `places.js` for shops, schools, museums and galleries,
  `extras.js` for trails, companion pages and gallery entries, `guide.js` for palettes and kit).
- **Generated, never edit by hand:** `works/`, `sites/`, `trails/`, `shops.html`,
  `field-notes.html`, `painters.html`, `waterfront.html`, `winter.html`, `photographers.html`,
  `teachers.html`, `gallery.html`, `404.html`, `sw.js`, both sitemaps, `js/trailhome.js`, and
  every language folder (`es/ fr/ de/ it/ pt/ nl/ fi/ zh/ ko/`). Change the data file or the
  tool in `tools/` instead.

## Commands

- Build: `node tools/build.mjs` (about 15 seconds, Node 22). It ends with a line such as
  `154 pages, sitemap 1571 urls ...`.
- Preview: `python3 -m http.server 8000`, then http://localhost:8000.
- After adding a painting image to `img/`: `python3 tools/images.py` (needs Pillow), and commit
  the smaller copies it makes.
- After changing a site on the chart: `node tools/printmap.mjs`, then `python3 tools/printmap.py`
  (see README, "Printable chart").

## Things that are easy to get wrong

- Sitemap dates come from git history. Cloud sessions clone only the latest commit, so a local
  build rewrites every date. If you build in a shallow clone, **do not commit the changed
  `sitemap.xml` and `sitemap-pages.xml`**; the deploy builds its own from full history.
- The generated pages committed in the repo can lag the data files, because the deploy rebuilds
  them anyway. A local build that touches the language `index.html` files and `sw.js` without
  your having edited them is that lag, not your change. Commit only what follows from your edit.
- Translations: after changing any English text, build, read `i18n/missing.json`, add the
  translations, run `node tools/i18n-merge.mjs`, and build again. `i18n/master.json` is
  append-only; never renumber or reorder it. Painting titles, painters, museums, place names
  and source notes stay in English. About 38 strings per language (addresses, accession
  numbers) are expected to remain untranslated.
- Every page has exactly one `<h1>`. Other views use `<h2 class="disp">`.
- Search descriptions are cut to 155 characters by `tools/desc.mjs`; write the full sentence in
  the data file and let the tool shorten it.

## Rules for listings and paintings

- Each place in `js/places.js` needs a `type`, address, `ll` coordinates, at least one public
  source in `src`, and a `checked` month. Update `checked` only when you have actually compared
  the entry with its sources. Never invent an address, hours, or a source.
- Only public-domain painting images released by the holding museum go in `img/`, with credit.
- Gallery submissions: publish only when the consent boxes on the issue are ticked and the
  photo shows no one who has not agreed (see README, "Visitors' gallery").

## Do not remove

- `a44ea50c6b02ca52267f9dc54747b52f.txt` (IndexNow ownership key)
- `google50ff8d7b96dda287.html` (Google Search Console ownership)
- the GoatCounter tag, `robots.txt`, `manifest.webmanifest`

## Owner's standing preferences

(None recorded yet. Add them here as they come up.)
