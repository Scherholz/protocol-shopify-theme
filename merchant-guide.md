# Merchant Guide — Protocol v1.0.0

A complete onboarding for non-developer merchants. From "I downloaded the zip" to "my store is live" in about 15 minutes.

---

## What you're getting

**Protocol** is a Shopify theme designed for technical commerce — developer hardware, digital products, productized services, technical B2B catalogs. It ships with:

- **45 sections** covering homepage, product, collection, blog, article, page, cart, search, and 404 templates.
- **4 visual presets**: Cyberpunk Cyan (default), Light Industrial, Console Mono, Aurora.
- **Cart drawer + predictive search** built in.
- **Zero apps required** — newsletter, search, cart, structured data all use Shopify native primitives.
- **App-friendly** — every section has an app block slot where merchants plausibly need to drop reviews, chat, popups, or upsells.

---

## Before you start

- A Shopify store (development store is fine).
- The `theme-1.0.0.zip` from this release.
- ~15 minutes.
- Optional: your logo (PNG or SVG, ideally with transparent background).

---

## Part 1 — Install (3 minutes)

### 1.1 Upload the zip

1. Shopify admin → **Online Store → Themes**.
2. Click **Upload theme** (top right).
3. Drag `theme-1.0.0.zip` into the upload box. Wait for the upload to finish.
4. Protocol appears in **Theme library** as **unpublished**.

> Don't click "Publish" yet. Customize first, then publish.

### 1.2 Open the editor

Click **Customize** next to Protocol to enter the theme editor. The first thing you'll see is the homepage preview with default content.

---

## Part 2 — Brand setup (5 minutes)

### 2.1 Pick your visual preset

In the editor sidebar, click the **Theme settings** gear (bottom of the sidebar). Open the **Colors** group.

Protocol's four presets are pre-curated color combinations. Set the color slots to match:

| Preset | Background | Surface | Text | Accent |
|--------|-----------|---------|------|--------|
| **Cyberpunk Cyan** (default) | Near-black | Dark surface | Light gray | Cyan |
| **Light Industrial** | Warm white | Light gray | Deep slate | Amber |
| **Console Mono** | Pure black | Dark gray | Terminal green | Green |
| **Aurora** | Deep purple | Indigo | Light lavender | Magenta + cyan |

The 7 editable color slots (bg, surface, surface-raised, fg, fg-muted, border, accent) flow through every section via CSS custom properties.

> **Tip**: Pick a preset before customizing. Switching after you've adjusted individual slots requires manual re-entry.

### 2.2 Upload your logo + favicon

**Theme settings → Branding**:

- **Logo** — your logo, ideally with transparent background. PNG or SVG.
- **Logo width** — 80px to 240px. Adjust until it looks right.
- **Favicon** — 32×32 PNG.
- **Brand short name** — text used when no logo is set, and in the mobile menu. Default: `PROTOCOL_`.

If you don't upload a logo, the brand short name renders as a monospace wordmark. That's intentional and on-brand for Protocol.

### 2.3 Set your fonts

**Theme settings → Typography**:

- **Body font** — default IBM Plex Mono. Pick anything from Shopify Font Library.
- **Heading font** — default Barlow Bold. Pick a heavier face for impact.

> Heading fonts that don't ship a bold weight will be rejected on upload. If you see an "invalid font handle" error, choose a different face.

### 2.4 Set your container width + spacing

**Theme settings → Layout**:

- **Container width**: Narrow (640px), Default (1080px), or Wide (1280px).
- **Section padding default**: 0–200px top + bottom. Individual sections can override.
- **Border radius scale**: 0 (sharp), 4 (subtle), 8 (rounded), 16 (soft).

---

## Part 3 — Header + footer (3 minutes)

### 3.1 Header

**Theme settings → Header**:

- **Header style**: sticky (default) or static.
- **Show search icon**: on by default.
- **Show account icon**: on by default.
- **Main menu**: pick your link list. Default `main-menu`.
- **Show system status panel**: a cyberpunk-style fake-telemetry panel in the mobile menu. **Off by default** in v1.0.0 — turn on only if you want the aesthetic flourish.

To edit menus, leave the editor and go to **Online Store → Navigation**.

### 3.2 Announcement bar

**Sections → Header group → Announcement bar**:

- **Message** — your promo text. Leave blank to hide.
- **Link** — optional click destination.
- **Background**: Accent color (cyan), Surface raised, or Dark.
- **Dismissable**: when on, customers can close it. Closing is remembered per-browser (cleared when message text changes).

### 3.3 Footer

**Sections → Footer group → Footer**:

- **Brand text** — brief description under your logo.
- **Menu columns** — up to 4 link lists.
- **Newsletter heading + body** — leave blank to hide.
- **Social links** — set in Theme settings → Footer.
- **Show payment icons**: shows the payment methods you accept (Shopify-managed).

---

## Part 4 — Homepage (3 minutes)

The default homepage includes:

1. Hero
2. Trust bar
3. Featured products
4. Story / image-with-text
5. Featured collections
6. Logo wall
7. Testimonials
8. Newsletter

To add a section: scroll to the bottom of the section list and click **Add section**. To reorder: drag the grip handle. To remove: click the trash icon.

### 4.1 Customize the hero

**Templates → index → Hero**:

- **Headline** — your H1. Default: "Engineered for what's next". Keep under ~40 characters.
- **Subheadline** — supporting paragraph.
- **Primary CTA label + URL** — e.g., "Shop collections" → `/collections/all`.
- **Secondary CTA label + URL** — e.g., "Explore solutions" → an about page.
- **Hero backdrop image** — upload your own, or leave blank for the shipped wireframe SVG.
- **Width** — Narrow or Default.

### 4.2 Pick which products are featured

**Templates → index → Featured products**:

- **Heading** — section heading.
- **Collection** — pick a collection to feature. Default: most recent products.
- **Product count**: 3, 4, 6, 8, 12.
- **Show vendor**, **show rating**, **show second image on hover**: toggles.

### 4.3 Tell your brand story

**Templates → index → Story / image-with-text**:

- **Heading + body** — your brand voice.
- **Image** — supporting image (or leave blank).
- **Image position**: left or right.
- **CTA**: optional button.

---

## Part 5 — Cart behavior (2 minutes)

**Theme settings → Cart**:

- **Free shipping threshold** — dollar amount. Set to 0 to hide the progress bar.
- **Free shipping message** — uses `{{ amount }}` placeholder. Default: "$\{\{ amount \}\} away from free shipping."
- **Show note field** — toggle.
- **Cross-sell collection** — optional collection shown when cart is empty.

The cart drawer opens automatically when a customer adds a product. Customers can also click the cart icon in the header to open it.

---

## Part 6 — Product page (2 minutes)

The product page assembles from these sections (under **Templates → product**):

- **Product details** (main): gallery, title, price, variant picker, ATC, description.
- **Product spec tabs**: optional tabs for specs, warranty, shipping.
- **Trust row**: small icons like "Free shipping" / "Warranty" / "Returns".
- **Bundle**: optional bundle/upsell.
- **Compatibility**: optional compatibility-with list.
- **Related products**: auto-recommended.
- **Recently viewed**: customer's last 8 products. Section auto-hides if fewer than 2.

Configurable per-section:

- **Product details → Gallery layout**: thumbs left, thumbs bottom, stacked.
- **Product details → Aspect ratio**: 1:1, 4:3, 3:4, 16:9.
- **Product details → Enable zoom**: lightbox toggle.
- **Product details → Sticky add-to-cart on mobile**: on by default.

---

## Part 7 — Preview, test, publish (2 minutes)

### 7.1 Preview

Click **Preview** (top of theme editor). Walk through:

- Mobile + desktop both render correctly.
- Logo + brand short name look right.
- Hero copy is what you want.
- At least one collection page loads with products.
- Cart icon opens the drawer.
- Search icon opens the search overlay.

### 7.2 Publish

Click **Publish** in the top-right. Your store is live.

---

## Troubleshooting

### My logo looks blurry on Retina
Upload a 2× version (e.g., 960×240 for a 480-wide logo). Shopify serves the high-DPI variant automatically.

### The performance score dropped after I added a 4 MB hero image
Recompress the image with [TinyPNG](https://tinypng.com) or [Squoosh](https://squoosh.app) — aim for under 200 KB. Protocol's responsive image pipeline serves appropriate sizes per viewport, but a giant source file is a giant source file.

### Cart icon goes to /cart instead of opening the drawer
JavaScript may have failed to load. Hard-refresh the storefront (Cmd/Ctrl+Shift+R). If the drawer still doesn't open, check the browser console.

### Search opens the page instead of the overlay
Same — JS didn't load. The page navigation is the intentional fallback.

### A section looks broken in the editor preview
Try hard-refreshing the preview. Shopify's section caching can lag a setting change by a few seconds.

### My color customizations don't show up
Check that you saved the changes (top-right "Save" button). Some color slots only affect specific sections — see the [Theme Editor Guide](theme-editor-guide.md) for the full color-to-section map.

### The mobile menu shows fake "System status" telemetry
**Theme settings → Header → Show system status panel** → uncheck. (Default is off in v1.0.0.)

### A font setting is rejected with "invalid font handle"
Some fonts in Shopify Font Library don't ship every weight Protocol asks for. Try a different font or contact support.

### Where do I add an app block?
App block slots are at the bottom of every section that exposes one. Look for an "Add block" button with "Apps" listed in the choices. The full list of slots is in the [Theme Editor Guide](theme-editor-guide.md).

---

## Getting help

See [support.md](support.md) for support channel + response time.

---

## What's next?

- Read the [Theme Editor Guide](theme-editor-guide.md) to learn every section and setting.
- Read [known-limitations.md](../release/known-limitations.md) so you know what the theme intentionally does not do at v1.0.0.
- For developers: see [developer-handoff.md](developer-handoff.md).
