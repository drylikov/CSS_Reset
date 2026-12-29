# CSS Reset

<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT"></a>
<a href="css_reset.css"><img src="https://img.shields.io/badge/CSS-reset-1572B6?logo=css3&logoColor=white" alt="CSS: reset"></a>
<a href="https://github.com/drylikov/CSS_Reset/actions/workflows/ci.yml"><img src="https://github.com/drylikov/CSS_Reset/actions/workflows/ci.yml/badge.svg" alt="CI"></a>

A lightweight, zero-dependency CSS reset stylesheet that removes inconsistent browser defaults while respecting accessibility preferences.

## Quick start

Copy `css_reset.css` into your project and load it before your own styles:

```html
<link rel="stylesheet" href="css_reset.css">
<link rel="stylesheet" href="styles.css">
```

Or import it directly from CSS:

```css
@import url("css_reset.css");
```

## What's included

- **Box sizing** — Sets `box-sizing: border-box` on all elements and pseudo-elements.
- **Margin and padding** — Resets default `margin` and `padding` to `0`.
- **List decoration** — Removes default markers on `ul[role='list']` and `ol[role='list']`.
- **Scroll behavior** — Enables smooth scrolling on `html` and `body`.
- **Link underlines** — Uses `text-decoration-skip-ink: auto` on unclassed links.
- **Media defaults** — Makes `img`, `picture`, `svg`, `video`, and `canvas` responsive with clean alignment, italic alt text, and `background-size: cover`.
- **Form controls** — Sets `font: inherit` on `input`, `button`, `textarea`, and `select`.
- **Reduced motion** — Disables animations, transitions, and smooth scrolling when `prefers-reduced-motion: reduce` is enabled.

## License

[MIT](./LICENSE) © [Denis Rylikov](https://github.com/drylikov)
