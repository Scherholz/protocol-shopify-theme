# Theme Editor Guide — Protocol v1.0.0

A section-by-section, setting-by-setting reference. Use the [Merchant Guide](merchant-guide.md) for the 15-minute onboarding walkthrough; use this guide when you want to know what a specific setting does.

---

## Table of contents

- [Theme settings (Colors, Typography, Layout, Branding, Header, Footer, Cart)](#theme-settings)
- [Marketing sections](#marketing-sections)
- [Product page sections](#product-page-sections)
- [Collection page sections](#collection-page-sections)
- [Content sections](#content-sections)
- [Commerce sections](#commerce-sections)
- [Header + footer + global](#header--footer--global)
- [App block slots — where to drop reviews / chat / popups](#app-block-slots)

---

## Theme settings

Open by clicking the **Theme settings** gear at the bottom of the editor sidebar. 7 merchant-facing groups.

### Colors (9 settings)

The 7 RGB-triplet color slots that flow through every section:

| Setting | Default (Cyberpunk Cyan) | What it controls |
|---------|--------------------------|------------------|
| Background | `8 12 18` (near black) | Page background. |
| Surface | `16 22 30` (dark surface) | Card backgrounds, drawer/overlay panels. |
| Surface raised | `22 30 40` | Hover states, raised cards, popovers. |
| Foreground | `224 240 255` (light) | Body text. |
| Foreground muted | `148 168 188` | Captions, meta text, secondary labels. |
| Border | `40 56 72` | Dividers, input borders, card outlines. |
| Accent | `0 234 255` (cyan) | Links, focus rings, primary CTAs, badges. |

Plus two derived settings:

| Setting | Purpose |
|---------|---------|
| Accent hover | Auto-darkened accent for hover states. Edit to override. |
| Focus ring | Outline color when a control is keyboard-focused. Defaults to accent. |

> All seven slots are read as `rgb(var(--color-X) / <alpha>)` in CSS so opacity layering works naturally. Changing one slot updates every section that uses it.

### Typography (3 settings)

| Setting | Default | Notes |
|---------|---------|-------|
| Body font | IBM Plex Mono | Pick from Shopify Font Library. Used for paragraphs, captions, UI. |
| Heading font | Barlow Bold | Used for h1–h6. Must ship a bold weight; theme preloads bold for hero LCP. |
| Heading scale | 1.2 (perfect fourth) | Modular scale multiplier. 1.125 (denser) to 1.333 (bigger). |

### Layout (10 settings)

| Setting | Default | Notes |
|---------|---------|-------|
| Container width | Default (1080px) | Narrow (640px), Default (1080px), Wide (1280px), Full. |
| Section padding top default | 64px | Per-section overrides available. |
| Section padding bottom default | 64px | Per-section overrides available. |
| Border radius scale | 4px | 0 (sharp), 4 (subtle), 8 (rounded), 16 (soft). |
| Card padding | 24px | Inner padding of `.pr-card`. |
| Card border | 1px | Stroke width. |
| Gap (default) | 16px | Default grid/flex gap. |
| Gap (lg) | 24px | Larger gap used in spec tables, comparison rows. |
| Stroke (focus) | 2px | Focus ring width. |
| Reading max-width | 64ch | Limits paragraph width in long-form content. |

### Branding (6 settings)

| Setting | Default | Notes |
|---------|---------|-------|
| Logo | (none) | PNG/SVG. Recommended 480×120, transparent. |
| Logo width | 120px | 80–240. |
| Favicon | (none) | 32×32 PNG. |
| Brand short name | "PROTOCOL_" | Used in mobile menu + when no logo set. |
| Tagline | "Engineered for what's next" | Optional, appears in footer. |
| Increased contrast mode default | off | When on, body has `[data-pr-contrast="high"]` and muted text flattens to full foreground. |

### Header (5 settings)

| Setting | Default | Notes |
|---------|---------|-------|
| Header style | Sticky | Sticky stays on scroll; Static doesn't. |
| Show search icon | on | Off hides the icon (search overlay still works via `/` keyboard shortcut). |
| Show account icon | on | Off hides the account icon. |
| Main menu | `main-menu` | Pick your nav link list. |
| Show system status panel | off (v1.0.0) | Optional cyberpunk-style fake-telemetry panel in mobile menu. |

### Footer (11 settings)

| Setting | Default | Notes |
|---------|---------|-------|
| Layout | 4 columns | 2, 3, or 4 columns. |
| Brand text | (Tagline from Branding) | Override or use tagline. |
| Menu column 1–4 link lists | (footer link list defaults) | Pick a link list per column. |
| Newsletter heading | "Stay synced." | Leave blank to hide newsletter block. |
| Newsletter body | "Releases, drops, technical notes." | |
| Social links | (empty) | Twitter/X, Instagram, YouTube, GitHub, LinkedIn URLs. Empty fields hide. |
| Show payment icons | on | Shopify-managed list of payment methods. |
| Show locale picker | on | When localizations are configured. |
| Show currency picker | on | When multi-currency is configured. |
| Bottom-row copyright | "© {year} {shop_name}" | `{year}` and `{shop_name}` are auto-replaced. |
| Bottom-row links | (empty) | Privacy / Terms / etc. |

### Cart (4 settings)

| Setting | Default | Notes |
|---------|---------|-------|
| Free shipping threshold | $75 | Dollar amount. Set 0 to hide progress bar. |
| Free shipping message | `{{ amount }} away from free shipping.` | `{{ amount }}` is replaced. |
| Show note field | on | Customers can add an order note. |
| Cross-sell collection | (none) | Optional collection shown when cart is empty. |

---

## Marketing sections

### Hero (`pr-hero`)
**Purpose**: above-the-fold homepage section with headline, supporting copy, CTAs, optional backdrop image.
**Key settings**: headline, subheadline, primary CTA label+URL, secondary CTA label+URL, hero backdrop image, container width, padding.
**Variants**: `pr-hero-clean` — simpler hero without the wireframe SVG defaults.

### Trust bar (`pr-trust-bar`)
**Purpose**: 3–6 trust pills (free shipping, warranty, support).
**Key settings**: per-pill icon + label + sub-label.

### Trust logo wall (`pr-trust-logo-wall`)
**Purpose**: logos of clients, partners, or press mentions.
**Key settings**: per-logo image + alt text + optional URL; grayscale on/off; columns (4 or 6).

### Features grid (`pr-features-grid`)
**Purpose**: 2/3/4-column feature grid with icon + heading + body.
**Key settings**: per-feature icon, heading, body, optional CTA; column count; alignment.

### Story block (`pr-story-block`)
**Purpose**: image-with-text long-form story section.
**Key settings**: heading, body (rich text), image, image position (left/right), CTA.

### Image with text (`pr-image-with-text`)
**Purpose**: simpler image-with-text than story block — single image + 1-2 paragraphs.
**Key settings**: image, alt, heading, body, image side.

### Rich text (`pr-rich-text`)
**Purpose**: standalone rich-text block.
**Key settings**: body (rich text editor), text alignment, container width.

### Newsletter (`pr-newsletter`)
**Purpose**: email signup using Shopify's native customer form.
**Key settings**: heading, body, button label, post-submit success message.

### FAQ (`pr-faq`)
**Purpose**: accordion of question/answer pairs.
**Key settings**: per-FAQ heading + body (rich text); single-open mode toggle.

### Process timeline (`pr-process-timeline`)
**Purpose**: numbered timeline of process steps.
**Key settings**: per-step number, heading, body; vertical or horizontal layout.

### Changelog (`pr-changelog`)
**Purpose**: visual changelog (for SaaS-style merchants).
**Key settings**: per-entry version, date, body; show latest N.

### System status (`pr-system-status`)
**Purpose**: cyberpunk-style status panel (uptime / load / temp). Static text the merchant edits.
**Key settings**: heading, status label, 4× metric label+value rows.

### Benchmark (`pr-benchmark`)
**Purpose**: side-by-side metric comparison (e.g., "5× faster than X").
**Key settings**: per-bar label, value, max value; show percent.

---

## Product page sections

### Main product (`pr-main-product`) — template-locked
**Purpose**: PDP main section. Gallery + title + price + variant picker + ATC + description.
**Key settings**: gallery layout (thumbs left/bottom/stacked), aspect ratio (1:1, 4:3, 3:4, 16:9), enable zoom, enable sticky ATC on mobile, show vendor, show SKU, show stock pill, show share row.

### Product spec tabs (`pr-product-spec-tabs`)
**Purpose**: tabbed specs / warranty / shipping under the PDP.
**Key settings**: per-tab heading + body (rich text); default open tab.

### Product trust row (`pr-product-trust-row`)
**Purpose**: small icon row under ATC ("Free shipping", "Warranty", "Returns").
**Key settings**: per-pill icon + label.

### Product bundle (`pr-product-bundle`)
**Purpose**: "Frequently bought together" bundle with combined price.
**Key settings**: per-product handle; auto-show savings; CTA label.

### Product compatibility (`pr-product-compatibility`)
**Purpose**: compatibility list for technical products ("Works with: X, Y, Z").
**Key settings**: per-entry heading, body, optional product link.

### Related products (`pr-related-products`)
**Purpose**: auto-recommended related products grid.
**Key settings**: heading, intent (related/complementary), product count.

### Recently viewed (`pr-recently-viewed`)
**Purpose**: customer's last 8 viewed products. Auto-hides if fewer than 2 stored.
**Key settings**: heading, product count.

### Spec table (`pr-spec-table`)
**Purpose**: technical spec table — reads `product.metafields.protocol.specs` or merchant rows.
**Key settings**: heading; per-row label + value (used when metafield is empty).

---

## Collection page sections

### Main collection header (`pr-main-collection-header`) — template-locked
**Purpose**: collection title + description + breadcrumbs.
**Key settings**: show breadcrumbs, show description, show featured image, show product count.

### Main collection grid (`pr-main-collection-grid`) — template-locked
**Purpose**: product grid + pagination.
**Key settings**: columns (2/3/4/6), card aspect (1:1, 4:3, 3:4), show vendor, show rating, show second image on hover, products per page (12, 24, 48).

### Collection filters (`pr-collection-filters`)
**Purpose**: facet filters (collection filters from Shopify Search & Discovery app or storefront filters).
**Key settings**: position (left rail or top bar), expand by default, show count per facet.

### Collection spotlight (`pr-collection-spotlight`)
**Purpose**: featured single collection with hero image + CTA.
**Key settings**: collection, heading override, body, image, CTA label.

### Featured products (`pr-featured-products`)
**Purpose**: hand-picked product grid for homepage or campaigns.
**Key settings**: heading, collection, product count, show vendor, show rating.

### Featured collections (`pr-featured-collections`)
**Purpose**: grid of collection cards.
**Key settings**: per-collection card (handle + image override + label override); columns.

### Comparison table (`pr-comparison-table`)
**Purpose**: side-by-side product comparison.
**Key settings**: per-column product handle; per-row label.

---

## Content sections

### Main page (`pr-main-page`) — template-locked
**Purpose**: standard page template.
**Key settings**: show title, container width, padding.

### Main article (`pr-main-article`) — template-locked
**Purpose**: blog article template — title, meta, hero image, content, share row, back-to-blog link.
**Key settings**: show breadcrumbs, show featured image, show author, show date, show share row, show back link, container width, padding.

### Main blog (`pr-main-blog`) — template-locked
**Purpose**: blog index — grid of article cards.
**Key settings**: columns (2/3/4), show excerpt, show author, show date, posts per page.

### Documentation (`pr-documentation`)
**Purpose**: documentation page layout — content body + sidebar.
**Key settings**: heading, body (rich text); sidebar TOC auto-generated.

### Documentation aside (`pr-doc-aside`)
**Purpose**: sidebar callout in documentation pages.
**Key settings**: variant (info / warning / tip), heading, body.

### Documentation downloads (`pr-doc-downloads`)
**Purpose**: file download list for documentation pages.
**Key settings**: per-file label, file URL, file size, file type.

### Case studies (`pr-case-studies`)
**Purpose**: case-study grid for B2B / services merchants.
**Key settings**: per-case image, headline, body, link.

### Integration grid (`pr-integration-grid`)
**Purpose**: third-party integration logos + names.
**Key settings**: per-integration logo, name, URL; columns.

### Service packages (`pr-service-packages`)
**Purpose**: pricing/package grid for productized services.
**Key settings**: per-package name, price, frequency, features list, CTA.

---

## Commerce sections

### Main cart (`pr-main-cart`) — template-locked
**Purpose**: full-page cart (JS-disabled fallback for the drawer).
**Key settings**: show note field, show cross-sell, cross-sell collection.

### Cart drawer (`pr-cart-drawer`) — global, fetch endpoint
**Purpose**: slide-out cart drawer rendered globally from `layout/theme.liquid`. Re-fetched via Section Rendering API after every cart mutation.
**Key settings**: none — inherits from theme-level Cart settings.

### Main search (`pr-main-search`) — template-locked
**Purpose**: full-page search results.
**Key settings**: results per page, show filter facets.

---

## Header + footer + global

### Header (`pr-header`)
**Purpose**: site header — brand, nav, search/account/cart icons, mobile menu.
**Key settings**: show cart count badge, enable predictive search overlay, mobile menu position (full-screen / drawer-left / drawer-right). Blocks: menu link override, system status panel (default off), `@app`.

### Announcement bar (`pr-announcement-bar`)
**Purpose**: dismissable site-wide promo strip above the header.
**Key settings**: message, link, background (accent/surface/dark), dismissable, show on mobile.

### Footer (`pr-footer`)
**Purpose**: site footer. Settings inherit from theme-level Footer group.
**Blocks**: menu column, text column, social row, payment icon row, `@app`.

### App slot (`pr-app-slot`)
**Purpose**: standalone section that only renders an `@app` block — useful when a merchant wants a full app block at section level without other content.
**Key settings**: container width, padding.

### Media (`pr-media`)
**Purpose**: rich media block (video or 3D model) with lite-embed lazy loading.
**Key settings**: media source (video URL or Shopify model), aspect ratio, autoplay (muted only), poster image.

---

## App block slots

`@app` blocks let merchants drop installed apps (reviews, chat, popups, upsell) into the theme without editing code. Available on:

| Section | Where the app block appears |
|---------|----------------------------|
| Header | Top bar, after cart icon |
| Footer | Bottom row |
| Main product | Below ATC, above spec tabs |
| Main article | Below body, before share row |
| Main cart | Above checkout button |
| Newsletter | Below form |
| All template-locked main sections | Configurable per section |
| `pr-app-slot` | The entire section is the slot |

If your app isn't picking the slot you want, **the standalone `pr-app-slot` section** can be added anywhere.

---

## Coverage notes

This guide covers every section's **purpose** and **key settings**. A handful of edge-case settings (per-section padding overrides, etc.) are merchant-discoverable in the editor itself. If you can't find a setting you expect, check the [decisions log](../decisions.md) — it may have been intentionally cut for v1.
