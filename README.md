# css_reset.css

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![CSS](https://img.shields.io/badge/CSS-reset-1572B6)](css_reset.css)

A surgical, accessibility-first CSS reset for the modern web. One file, zero dependencies, ~1 KB: it removes user-agent inconsistency, keeps the defaults that carry meaning, and never fights the platform.

## Philosophy

- **Surgical, not blanket.** Zero only what fights you; keep UA defaults that carry meaning.
- **Accessibility is a default, not a feature.** Reduced motion, opted-out lists, untouched focus styles.
- **Progressive enhancement.** Newer properties degrade silently in older browsers.
- **Unopinionated.** No colors, fonts, spacing scale or component styles — that is your layer.

## Quick start

Copy `css_reset.css` into your project and load it **before** your own styles:

```html
<link rel="stylesheet" href="css_reset.css">
<link rel="stylesheet" href="styles.css">
```

or from CSS:

```css
@import url("css_reset.css");
```

## What's inside

### 1 · Box sizing

```css
*, *::before, *::after { box-sizing: border-box; }
```

Borders and padding count into the declared width — the only sane box model.

### 2 · Document

```css
html { text-size-adjust: none; scrollbar-gutter: stable; }
body { min-height: 100svh; line-height: 1.5; }
```

No mobile text inflation, no horizontal jump when scrollbars appear, full-height body that survives mobile URL bars (`100vh` fallback included), readable prose leading.

### 3 · Margins, surgically

```css
body, h1, h2, h3, h4, p, figure, blockquote, dl, dd { margin-block-end: 0; }
ul[role='list'], ol[role='list'] { list-style: none; margin: 0; padding: 0; }
```

Trailing margins go away so you own the rhythm; start-margins keep prose breathing. Lists marked `role="list"` lose markers *and* indent; semantic lists keep both.

### 4 · Typography

```css
h1, h2, h3, h4, button, input, label { line-height: 1.1; }
h1, h2, h3, h4 { text-wrap: balance; }
p { text-wrap: pretty; overflow-wrap: break-word; }
a:not([class]) { color: currentColor; text-decoration-skip-ink: auto; }
```

Tight leading for headings and controls, balanced headlines, no orphan words, long strings wrap, unclassed links inherit color with descender-aware underlines.

### 5 · Media

```css
img, picture, svg, video, canvas { display: block; max-width: 100%; height: auto; }
```

Responsive by default, intrinsic ratio preserved, no inline baseline gap. Inline icons override `display` in the component — the reset stays out of your way.

### 6 · Forms

```css
input, button, textarea, select { font: inherit; }
::file-selector-button { font: inherit; }
textarea:not([rows]) { min-height: 10em; }
```

Controls speak your typography, including the file-picker button; row-less textareas are usable out of the box.

### 7 · Anchors

```css
:target { scroll-margin-block: 5ex; }
```

Jump-linked sections land below sticky headers instead of under them.

### 8 · Motion

```css
@media (prefers-reduced-motion: no-preference) { html { scroll-behavior: smooth; } }
@media (prefers-reduced-motion: reduce) { /* collapse animations & transitions */ }
```

Smooth scrolling only for users who haven't asked for reduced motion; with `reduce`, authored motion collapses to a single frame.

## Changed in v2.0.0 (2026)

**Breaking vs the 2024 edition**

- Blanket `* { margin: 0; padding: 0 }` → surgical margin removal + opted-out lists.
- `body, html { height: 100% }` → `min-height: 100svh` on body, with `100vh` fallback.
- `html:focus-within { scroll-behavior: smooth }` → smooth scroll gated behind `prefers-reduced-motion: no-preference`.

**Removed (myths, not features)**

- `font-style: italic` on media — styling alt text is an author decision.
- `background-repeat` / `background-size` on media — a replaced element without `background-image` paints nothing; the "low-quality placeholder on slow connections" story never worked.

**Added**

- `text-size-adjust`, `scrollbar-gutter`, `text-wrap: balance/pretty`, `overflow-wrap`, `::file-selector-button`, `textarea:not([rows])`, `:target` scroll margin, `color: currentColor` for unclassed links.

## Browser support

Everything here is Baseline widely available; `text-wrap: pretty` and `scrollbar-gutter` lag in older Safari. Unknown properties and values are ignored by definition, so elsewhere the reset degrades to a clean classic reset. No polyfills, no build step.

## What this reset deliberately does not do

- No `cursor: pointer`, no `color-scheme`, no font stacks, no spacing scale — opinionated layers belong in your design system.
- Never removes `:focus-visible` outlines.
- Never restyles semantic lists, tables, quotes or code beyond margins.

## Contributing

Issues and PRs welcome. Keep the file dependency-free, commented and unopinionated: every rule needs a reason in a comment or in this README.

## License

[MIT](./LICENSE) © [Denis Rylikov](https://github.com/drylikov)
