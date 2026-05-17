# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

`paladin-ingredients` is a single-page brand navigation site for 帕洛丁 Paladin Brewing,
introducing craft beer ingredients (malts, hops, yeasts, adjuncts) and their flavors.
The UI text is in Chinese (`lang="zh-CN"`).

## Architecture

The entire site is **one self-contained file: `index.html`** (~1077 lines). There is no
build system, no dependencies, no package.json, and no tests. It runs by opening the
file in a browser or serving it statically (e.g. `python3 -m http.server`).

The file has three sections:

1. **`<style>`** — all CSS. Theming is driven by CSS custom properties on `:root`, with a
   `[data-theme="light"]` override block. Dark is the default.
2. **`<body>`** — static markup: topbar, hero, `#ingredients` (search/filter + `#grid`),
   `#about`, `#faq`, `#contact`, footer, plus a detail `#modalOverlay` and a `#toast`.
3. **`<script>`** — the `DATA` array and all behavior. No framework; uses a `$` =
   `querySelector` helper and direct DOM manipulation.

### Data model

The ingredient catalog is the `const DATA` array near the top of the script (the comment
marks it as the main thing to edit). Each entry:

```js
{ id, name, type, popular, flavors:[], tags:[], desc, usage, pairs:[], tips:[], styles:[] }
```

- `type` is one of `malt | hop | yeast | adjunct` — keys of `TYPE_LABEL`.
- `flavors` are keys of `FLAVOR_LABEL` (e.g. `citrus`, `caramel`, `roast`).
- `popular` (0–100) drives the "热门" sort order.
- When adding ingredients, reuse existing `type`/`flavors` keys; introducing a new key
  requires adding it to `TYPE_LABEL` / `FLAVOR_LABEL`, otherwise it renders unlabeled.

### Behavior flow

`init()` (called at the bottom of the script) wires all event listeners. `filtered()`
applies the search box + type/flavor selects + sort, then `renderGrid()` rebuilds
`#grid`. Clicking a tile calls `openModal(id)`. Theme and favorites persist in
`localStorage` under keys `paladin_theme` and `paladin_favs`.

## Conventions

- Keep everything in `index.html` — do not split into separate JS/CSS/asset files.
- Preserve the Chinese UI copy and tone (consumer-facing, not overly technical).
- Style new colors via the CSS custom properties so both themes stay consistent.
- Use the `$` helper and `addEventListener` pattern already in the file.

## Git workflow

Active development branch: `claude/add-claude-documentation-est8x`. Push with
`git push -u origin <branch>`.
