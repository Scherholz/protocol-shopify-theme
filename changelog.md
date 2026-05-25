# Changelog — Protocol

Format: [Keep a Changelog](https://keepachangelog.com/).
Semver: see [`_config/release-rules.md`](../../../_config/release-rules.md).

---

## 1.0.0 — 2026-05-25

First public release of Protocol — a marketplace-safe Shopify theme for technical commerce.

### Added

- **45 sections** covering homepage, product, collection, blog, article, page, cart, search, and 404 templates.
- **30 snippets** for shared markup: image, price, product card, collection card, breadcrumbs, structured data, badges, empty states, cart line, cart summary, variant picker, product media, search result, and more.
- **12 vanilla JS interaction modules**: cart drawer, predictive search, AJAX variant picker, sticky add-to-cart, AJAX collection filters, product gallery, tabs, FAQ accordion, quantity stepper, mobile menu, announcement bar, recently-viewed.
- **Four visual presets**: Cyberpunk Cyan (default), Light Industrial, Console Mono, Aurora.
- **7 merchant-editable color slots** wired through CSS custom properties as RGB triplets (`rgb(var(--color-X) / <alpha>)`).
- **2 font pickers** (body + heading) plus size/weight ranges.
- **8 settings groups** in the theme editor: Colors, Typography, Layout, Header, Footer, Product, Cart, Search.
- **Increased-contrast mode** via `[data-pr-contrast="high"]` selector — drops glow effects, flattens muted text to full foreground.
- **Cart drawer + predictive search overlay** with focus traps, Esc-to-close, body scroll lock, and JS-disabled fallbacks.
- **App block slots** (`@app`) on every section where merchants plausibly need to drop reviews, chat, popups, or upsell apps.
- **Section Rendering API integration** for the cart drawer re-render and AJAX collection filtering.
- **JSON-LD structured data** for Product and Organization (via `pr-structured-data` snippet).

### Architecture

- Base: **Shopify Skeleton Theme** (marketplace-safe, MIT). First commit untouched per `_config/base-policy.md`.
- Theme prefix: **`pr`** — applied to every custom file, class, and CSS variable.
- No frameworks (no React, no Vue, no Alpine). IIFE + event delegation pattern for all JS modules.
- All assets deferred. Single served CSS bundle (`pr-app.css`) + Skeleton's `critical.css`, both preloaded.
- Inline `pr-css-variables.liquid` bridges merchant settings → CSS custom properties (first-byte ready).
- Total JS shipped: ~13 KB compressed (budget: ≤ 60 KB).
- Total CSS shipped: ~12 KB compressed above the fold.

### Compliance

- **MARKETPLACE-SAFE** — all 7 Dawn/Horizon non-derivation checks pass.
- Theme-check: 116 files / 0 offenses.

### Performance

- Lighthouse mobile: **94** (homepage), **94** (product).
- Lighthouse desktop: **100** (homepage), **100** (product).
- Lighthouse a11y: **98** (homepage), **97** (product).
- Lighthouse best practices: **100** across all measured pages.

### Known limitations

See [`known-limitations.md`](known-limitations.md). The fourteen documented limitations are all intentional v1 trade-offs.
