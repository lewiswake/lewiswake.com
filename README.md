# lewiswake.com

Official website for **Lewis Wake** — DJ & Producer based in Scotland, hosted on GitHub Pages.

## Overview

A fast, zero-build static site serving as the central hub for bookings, upcoming gigs, music releases, featured links, and social profiles, alongside standalone archive and utility pages.

### Highlights
- **2027 Brand & Visual System**: Incorporates the 2027 Lewis Wake wordmark (`images/logo/`) with automatic light/dark adaptation (`prefers-color-scheme`), off-white / off-black surfaces, and subtle layered mesh gradients (`css/screen.css`).
- **Modern Web Standards**: Native CSS `light-dark()`, `@view-transition` page transitions, `prefers-reduced-motion` support, semantic landmarks, and accessible `:focus-visible` states.
- **SEO & Metadata**: Structured `Person` JSON-LD schema, Open Graph / Twitter Card metadata, `robots.txt`, and `sitemap.xml`.

## Structure

- `index.html` — Main public landing page (profile, 2027 logo, upcoming gigs & booking links, social dock, featured links, trending mashup video, and Formspree contact form).
- `css/screen.css` — Shared design system and page styles.
- `images/logo/` & `logo 2027/` — 2027 horizontal and stacked SVG/PNG brand marks.
- `music/` — Original music catalogue and release landing pages (`hear-your-echo.html`).
- `hallowake/` — Hallowake Halloween mashup album series.
- `dj-edits/` — Searchable DJ edits catalogue (`data.json`).
- `mashup-database/` — Searchable mashup archive, artist index, and stats.
- `dj-gigs.html` — Verified club gig history & stats.
- `podcast/` — Podcast & full-length DJ mixes RSS hub.
- `requests/` — Redirects to [requestcue.com/lewiswake](https://requestcue.com/lewiswake).
- `privacy.html` & `404.html` — Privacy policy and custom 404 page.

## Local Development

No build step or dependencies required.

```sh
git clone https://github.com/lewiswake/lewiswake.com.git
cd lewiswake.com
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

## Deployment

Deployed automatically to GitHub Pages from `main` via `.github/workflows/static.yml`.
