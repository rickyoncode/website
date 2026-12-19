# CLAUDE.md

Guidance for agents working in this repository.

## What this is

The public website of **Ricky On Code** (personal brand of a freelance developer), served at
<https://rickyoncode.com>. Site content is in **Spanish** (`<html lang="es">`).

This repo holds **only the built output** of the site: prerendered HTML plus the hashed JS/CSS
bundles. There is no source code, no `package.json`, no build step and no dependencies here. The site
was generated elsewhere with [Vike](https://vike.dev) + React (SSR prerender, client-side routing)
and the `dist` output was committed as is.

**Exception: the home page (`/`) and the three "Qué revisar antes de…" articles are not Vike.**
`index.html` and `blog/que-revisar-antes-de-*/index.html` are hand-written static pages (plain HTML +
`assets/home.css`, no React, no JavaScript besides Google Tag Manager). Edit them directly; there is
no JS bundle to keep in sync and nothing to register in `entry-server-routing.*.js`. Every other page
is still the Vike build described below.

## Layout

```
index.html                      Home page (/), hand-written static HTML (not Vike)
assets/home.css                 Stylesheet of the static pages (home and the static articles)
article/index.html              /article (placeholder article template, title "Article title")
blog/<slug>/index.html          Blog posts (/blog/<slug>); the que-revisar-antes-de-* ones are static
                                pages linked from the home, the other two are Vike pages
credits/index.html              /credits
style-guide/index.html          /style-guide
assets/                         Images, SVGs and the font, file names end in a content hash
assets/entries/pages_*.js       One client bundle per Vike page (used for hydration); pages_index is
                                now unused, the home no longer loads it
assets/entries/entry-server-routing.*.js   Vike client router; lists every page bundle
assets/chunks/chunk-*.js        Shared code: React, layout, header/footer, Calendly link
assets/static/*.css             Global stylesheet of the Vike pages
CNAME                           Custom domain for GitHub Pages (rickyoncode.com) — do not change
favicon.ico
```

Every page is a folder with an `index.html`, so URLs have no `.html` extension.

## Running it locally

Any static file server pointed at the repo root works. Paths are absolute (`/assets/...`), so serve
from the root, not from a subfolder:

```sh
python3 -m http.server 4173 --bind 127.0.0.1
# open http://127.0.0.1:4173/
```

Opening the HTML files with `file://` does not work (absolute asset paths and client routing break).

## Lint and tests

There are none: no linter, no type-checker, no test suite. Verify changes by serving the site locally
and checking the affected pages in a browser, including the browser console (hydration errors show up
there). A quick smoke check:

```sh
for p in / /credits/ /style-guide/ /article/ /blog/hosting-multiple-projects-for-freenlancers/ /blog/mi-primera-clase-de-robotica-para-ninos/ \
  /blog/que-revisar-antes-de-instalar-una-app-en-shopify/ /blog/que-revisar-antes-de-cambiar-de-courier/ \
  /blog/que-revisar-antes-de-contratar-un-desarrollo-en-shopify/; do
  curl -s -o /dev/null -w "%{http_code} $p\n" "http://127.0.0.1:4173$p"
done
```

All must answer `200`.

## How a page is rendered (Vike pages, everything except the home)

1. The browser gets the prerendered `index.html` (full markup, SEO meta tags, JSON-LD, Google Tag
   Manager `GTM-MPL34FRB`, and a `<script id="vike_pageContext">` blob).
2. The client loads `entry-server-routing.*.js`, which imports the page bundle in
   `assets/entries/pages_<page>.*.js` and shared code in `assets/chunks/`, then **hydrates** the page
   with React.
3. The bundle uses Vike server routing, so following a link is a full page load that serves the
   target folder's `index.html` (this is why links from the Vike pages to `/` reach the static home).

Consequence: **visible content exists twice** — once in the page's `index.html` and once in its JS
bundle (shared parts such as the header, footer and the Calendly booking link live in
`assets/chunks/chunk-*.js`). If you change text or links in only the HTML, React overwrites it on
hydration. Change both, with the same exact markup.

## Deployment

GitHub Pages, legacy build, from the `main` branch at the repo root (`/`). Merging to `main` publishes
the site; there is no CI. Because there is no `.nojekyll`, Pages runs Jekyll over the repo: files and
folders starting with `_` or `.` are not published, and Markdown files such as this one may be
published as HTML.

Branches: task branches are cut from `dev` and merged through PRs; `main` is what is live.

## Project rules

- **Do not rename hashed assets.** File names in `assets/` are referenced from every HTML file, from
  `entry-server-routing.*.js` and from the chunks. If you add or replace an asset, update every
  reference (`grep -r '<old-name>' .`) and make sure nothing points to a missing file.
- **Keep HTML and JS in sync** (see "How a page is rendered").
- **Adding a static article** (like the "Qué revisar antes de…" ones): copy one of
  `blog/que-revisar-antes-de-*/index.html`, update its `title`, `description`, `og:*`, canonical and
  JSON-LD, and link it from the home if it belongs there. No JS changes.
- **Adding a Vike page** means: a new `<route>/index.html`, a new
  `assets/entries/pages_<route>.*.js`, and registering that bundle in
  `entry-server-routing.*.js`. Copy an existing blog post as the template. Previous posts were added
  this way (see commit `da06bac`).
- Keep `CNAME`, the GTM snippet and the SEO meta tags (`title`, `description`, `og:*`, JSON-LD)
  on every page.
- User-facing copy stays in Spanish; code comments, commit messages and docs are in English.
- Do not commit tooling leftovers (e.g. `.shopify/`, screenshots, `node_modules`).
