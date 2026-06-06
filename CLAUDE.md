# CLAUDE.md

Guidance for AI assistants (Claude Code and similar) working in this repository.

## What this project is

A **single-page, pure-frontend marketing/navigation website** for **帕洛丁
Paladin Brewing** (a craft beer brand). The page presents a searchable,
filterable "flavor map" of craft beer ingredients — malts, hops, yeasts, and
adjuncts (麦芽、啤酒花、酵母、辅料) — aimed at consumers and channel partners.

Key characteristics:
- **100% client-side.** No build step, no framework, no dependencies, no
  backend. Everything is plain HTML/CSS/vanilla JS in a single file.
- **Works offline** and can be opened directly via `file://` or served as a
  static asset (GitHub Pages / Netlify / Vercel).
- **Language:** UI copy and content data are in **Simplified Chinese**
  (`<html lang="zh-CN">`). Keep new user-facing text in Chinese to match.

## Repository layout

```
.
├── index.html   # The entire application: HTML + CSS (<style>) + JS (<script>)
├── README.md    # One-line project title
└── CLAUDE.md    # This file
```

There is intentionally **no `package.json`, no node_modules, no bundler, no
tests, no CI**. Do not introduce a build toolchain unless explicitly asked —
the single-file, zero-dependency design is a deliberate feature.

## Architecture of `index.html`

The file has three regions:

1. **`<style>` (lines ~9–346):** All CSS. Theming is driven by CSS custom
   properties on `:root` and overridden under `[data-theme="light"]`. The
   default theme is dark. Layout is responsive via CSS grid with `@media`
   breakpoints (~960px, ~980px, ~720px, ~560px, ~520px).
2. **`<body>` markup (lines ~349–661):** Topbar, hero, ingredients section
   (search/filter toolbar + empty `#grid` container), About / FAQ / Contact
   sections, footer, the detail modal (`#modalOverlay`), and a `#toast`.
   The grid is rendered by JS — the markup only provides the container.
3. **`<script>` (lines ~663–1075):** All behavior. No modules, no imports.

### The data model (most important part)

The content lives in the **`DATA` array** (starts ~line 667). Each entry is an
ingredient object:

```js
{
  id: "h_citra",                 // unique, prefix by type: m_/h_/y_/a_
  name: "Citra",                 // display name (often bilingual)
  type: "hop",                   // "malt" | "hop" | "yeast" | "adjunct"
  popular: 98,                   // 0–100, drives default "常用优先" sort
  flavors: ["citrus","tropical"],// keys from FLAVOR_LABEL
  tags: ["西柚","青柠","热带水果"], // short free-text chips
  desc: "...",                   // consumer-friendly one-liner
  usage: "...",                  // usage guidance
  pairs: ["..."],                // pairing suggestions (rendered as <ul>)
  tips: ["..."],                 // caveats / notes (rendered as <ul>)
  styles: ["IPA","Hazy IPA"]     // recommended beer styles
}
```

Two label maps must stay in sync with the data and the `<select>` filters in
the markup:
- **`TYPE_LABEL`** — maps the four `type` keys to Chinese labels.
- **`FLAVOR_LABEL`** — maps flavor keys to Chinese labels. Any key used in an
  entry's `flavors` array **must** exist here, and the `#flavor` `<select>`
  in the markup should offer it as an option.

### Key functions

- `renderGrid()` — filters/sorts `DATA` and rebuilds `#grid` innerHTML; also
  updates the entry count and `#statCount`. Re-bound on every render.
- `filtered()` — applies type filter, flavor filter, free-text search (over
  name/desc/usage/tags/styles/pairs/tips), and the chosen sort.
- `openModal(id)` / `closeModal()` — populate and show the detail modal;
  `openModal` also sets `location.hash = "ingredient-<id>"` for deep links.
- `init()` — wires all event listeners and supports opening a detail directly
  from a `#ingredient-<id>` URL hash on load.

### State & persistence

- **Theme** is stored in `localStorage` under `paladin_theme` (`"dark"`/`"light"`).
- **Favorites** are stored under `paladin_favs` (JSON array of ids).
- Keys are defined as `LS_THEME` / `LS_FAVS` constants — reuse them.

### Conventions to follow

- All dynamic strings inserted into the DOM go through `escapeHtml()` — keep
  doing this for any new `innerHTML` rendering to avoid XSS.
- DOM lookups use the `$ = (s) => document.querySelector(s)` helper.
- Ingredient type color dots come from `dotColor(type)` and the
  `--warn` / `--brand2` / `--brand` / neutral palette (malt/hop/yeast/adjunct).
- Keyboard shortcuts already wired: `/` focuses search, `Esc` clears
  search / closes modal, `T` toggles theme. Preserve these.
- Keep everything in **one file** and dependency-free.

## Common tasks

**Add a new ingredient:** append an object to `DATA`. Pick a unique `id`
(prefix `m_`/`h_`/`y_`/`a_` by type), set a valid `type`, and only use
`flavors` keys that exist in `FLAVOR_LABEL`. No other wiring is needed — the
grid, search, filters, modal, and counts are all data-driven.

**Add a new flavor category:** add the key to `FLAVOR_LABEL`, then add a
matching `<option>` to the `#flavor` `<select>` in the markup, then use the key
in entries' `flavors` arrays.

**Restyle:** prefer editing the CSS variables in `:root` (and the
`[data-theme="light"]` overrides) so both themes stay consistent.

## Running / previewing

No build. Either:
- Open `index.html` directly in a browser, or
- Serve statically, e.g. `python3 -m http.server` then visit the page.

## Development workflow (git)

- Active development branch for AI-assisted work: **`claude/claude-md-docs-VKX2C`**.
- Default/integration branch: `main`.
- Commit with clear, descriptive messages. Push with
  `git push -u origin <branch-name>`.
- **Do not** open a pull request unless explicitly asked.

## Verifying changes

There is no test suite. After editing, sanity-check by:
1. Opening the page and confirming the grid renders and the entry count
   matches `DATA.length`.
2. Exercising search, the type/flavor/sort filters, and the reset button.
3. Opening a card → modal, copying a note, toggling favorite, toggling theme,
   and reloading a `#ingredient-<id>` deep link.
Watch the browser console for errors.
