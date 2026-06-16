# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a single-file, zero-dependency static website for **帕洛丁 Paladin Brewing** — a customer-facing "flavor map" that catalogs craft beer ingredients (malts, hops, yeasts, adjuncts) and their flavor profiles. The entire site (HTML, CSS, JS, and content data) lives in `index.html`. The UI text is in Simplified Chinese (`lang="zh-CN"`).

There is no build step, package manager, test suite, or framework. It is vanilla HTML/CSS/JS designed to run offline and deploy to GitHub Pages / Netlify / Vercel.

## Running & Developing

- **Preview:** Open `index.html` directly in a browser, or serve the directory (e.g. `python3 -m http.server`) and visit it. No install or build is required.
- **Deploy:** Push to a static host; the repo root is the document root.

## Architecture

Everything is in `index.html`, organized top to bottom as:

1. **`<style>`** — Theming is driven by CSS custom properties on `:root`, with a full light-theme override under `[data-theme="light"]`. Persisted via `localStorage` key `paladin_theme`.
2. **`<body>` markup** — Static sections (`#ingredients`, `#about`, `#faq`, `#contact`) plus an empty `#grid` container and a hidden detail modal (`#modalOverlay`) that are populated/driven by JS.
3. **`<script>`** — The application logic.

### The data model is the primary thing you'll edit

The `DATA` array (near the top of the script, marked with a `你主要改这里` / "you mainly edit here" comment) is the single source of truth for all ingredient content. Each entry is an object:

```js
{
  id, name, type,        // type ∈ "malt" | "hop" | "yeast" | "adjunct"
  popular,               // number; drives the "常用优先" (popular) sort
  flavors: [...],        // keys into FLAVOR_LABEL
  tags, desc, usage,
  pairs: [...], tips: [...], styles: [...]
}
```

Two lookup maps translate keys to Chinese display labels and **must be kept in sync** with the data and the filter `<select>` options in the markup:
- `TYPE_LABEL` — the four `type` categories.
- `FLAVOR_LABEL` — every flavor key. The `#flavor` dropdown in the HTML lists these same keys; adding a new flavor means updating the data, `FLAVOR_LABEL`, and the `<option>` list together.

### Rendering & interaction flow

- `filtered()` applies the search box (`#q`), category (`#type`), and flavor (`#flavor`) filters, then sorts per `#sort` (popular / A-Z / by type).
- `renderGrid()` rebuilds `#grid` from `filtered()` and re-binds click/keydown handlers on each tile. Re-render is the standard update path — most interactions call `renderGrid()` again rather than mutating the DOM in place.
- `openModal(id)` looks the item up by `id`, fills the detail modal, and sets `location.hash` to `#ingredient-<id>` so detail views are shareable; on load `init()` reads that hash to deep-link.
- Favorites are stored in `localStorage` under `paladin_favs` (array of ids).
- Keyboard shortcuts (wired in `init()`): `/` focuses search, `Esc` clears search / closes modal, `T` toggles theme.

## Conventions

- All user-facing strings are Chinese — match the existing tone (clear, non-technical, customer-oriented) when adding content.
- User-supplied/data strings rendered into the DOM go through `escapeHtml()`; preserve this when adding any new `innerHTML` rendering.
- Category dot colors come from `dotColor(type)`, which maps to the theme variables (`--warn` malt, `--brand2` hop, `--brand` yeast, neutral for adjunct). Keep this mapping consistent with the legend chips in the `#ingredients` section.
- Keep the project dependency-free and single-file unless explicitly asked otherwise.
