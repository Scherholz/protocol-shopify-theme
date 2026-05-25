# Developer Handoff — Protocol v1.0.0

For developers maintaining, extending, or customizing the theme. Assumes Shopify Liquid + Online Store 2.0 familiarity.

---

## TL;DR

- **Prefix**: `pr` — every custom file, class, JS data attribute, CSS variable, and JS event prefixed.
- **Base**: Shopify Skeleton Theme (MIT). First commit in `themes/protocol/` is untouched Skeleton; never edit that commit's history.
- **No build step**. ES2020 JS ships raw; CSS is hand-authored. Skeleton's `critical.css` + Protocol's `pr-app.css` are the only stylesheets.
- **No frameworks**. No React, no Vue, no Alpine. JS is IIFE + event delegation.
- **Compliance**: must remain MARKETPLACE-SAFE. Run `npm run qa:base-compliance` from the repo root before any release commit. Specifically: don't name a JS class `CartItems`, `ProductInfo`, `PredictiveSearch`, `StickyHeader`, or `MenuDrawer` — those are Dawn signatures.

---

## Repo layout

```
themes/protocol/
├── CLAUDE.md           # Per-theme agent rules
├── CONTEXT.md          # Per-theme context (high-level brief)
├── README.md           # GitHub-style overview
├── SKELETON-LICENSE.md # Carry-forward Skeleton MIT
├── decisions.md        # Append-only decisions log
├── package.json        # dev/push/pull scripts
├── tailwind.config.mjs # Present from scaffold; UNUSED in v1
├── docs/               # Merchant + developer documentation
│   ├── merchant-guide.md
│   ├── theme-editor-guide.md
│   ├── developer-handoff.md   ← you are here
│   └── support.md
├── release/            # Versioned release artifacts
│   ├── version.json
│   ├── theme-1.0.0.zip        (gitignored)
│   ├── manifest.md
│   ├── known-limitations.md
│   ├── changelog.md
│   └── compliance-report.md
├── src/                # Source CSS (not shipped — used at dev time)
│   └── styles/
├── tests/              # Reserved for future Playwright/axe suites
└── theme/              # The Shopify-uploadable bundle ← THIS is what ships
    ├── assets/         # JS + CSS + images
    ├── blocks/         # Theme blocks
    ├── config/         # settings_schema.json + settings_data.json
    ├── layout/         # theme.liquid, password.liquid
    ├── locales/        # en.default.json + en.default.schema.json
    ├── sections/       # All .liquid sections
    ├── snippets/       # All .liquid snippets
    └── templates/      # JSON template files
```

---

## Naming conventions

| Surface | Convention | Example |
|---------|-----------|---------|
| File | `pr-*` | `pr-hero.liquid`, `pr-cart-drawer.js` |
| CSS class | `pr-*` (BEM-flavored) | `.pr-hero__headline`, `.pr-button--primary` |
| CSS variable | `--color-*`, `--space-*`, `--font-*` | `--color-accent`, `--space-md` |
| JS data attribute | `data-pr-*` | `data-pr-cart-toggle`, `data-pr-variant-picker` |
| JS custom event | `pr:<noun>:<verb>` | `pr:variant:change`, `pr:cart:update` |
| Setting ID | snake_case, scoped | `header_show_search`, `cart_free_shipping_threshold` |
| Translation key | dotted snake_case | `t:settings.colors.name`, `t:general.search` |

Renames go through the [file ownership map](../../../_config/file-ownership-map.md) — don't rename setting IDs without a MAJOR semver bump.

---

## CSS architecture

### Tokens (RGB triplets)

Every color is defined as `R G B` (no commas, no `rgb()`) so opacity composes naturally:

```css
:root {
  --color-bg: 8 12 18;
  --color-fg: 224 240 255;
  --color-accent: 0 234 255;
}

.pr-button {
  color: rgb(var(--color-bg));
  background: rgb(var(--color-accent));
  border: 1px solid rgb(var(--color-accent) / 0.5);
}
```

Tokens are defined in [`theme/snippets/pr-css-variables.liquid`](../theme/snippets/pr-css-variables.liquid) which reads merchant settings and emits the `:root` block inline in `<head>`. This is the **only** place merchant color settings get translated to CSS — never duplicate the bridge.

### Single CSS bundle

`theme/assets/pr-app.css` is the single served stylesheet (~50 KB uncompressed, ~12 KB compressed). It contains tokens, base/reset, components, all section styles. Skeleton's `critical.css` ships first as a baseline.

Don't split into per-section files. The single-bundle approach is intentional: one HTTP request, ideal for Shopify's HTTP/2 push.

### Component CSS pattern

```css
/* Block */
.pr-foo { ... }

/* Element */
.pr-foo__bar { ... }

/* Modifier */
.pr-foo--variant { ... }
.pr-foo--variant .pr-foo__bar { ... }

/* State */
.pr-foo[data-state="open"] { ... }
.pr-foo:hover { ... }
.pr-foo:focus-visible { ... }
```

### Reduced motion + contrast

Always wrap motion in `@media (prefers-reduced-motion: reduce)` blocks. The increased-contrast mode is a body-level data attribute (`[data-pr-contrast="high"]`) that flattens muted text and drops glow.

---

## JS architecture

### IIFE + event delegation, no custom elements

Every JS module is a self-contained IIFE in `theme/assets/pr-*.js`. They bind via event delegation on `document` or per-component containers:

```js
/* Protocol — pr-something.js */
(() => {
  'use strict';

  function init(el) {
    if (el.dataset.prSomethingInit) return;
    el.dataset.prSomethingInit = '1';
    el.addEventListener('click', onClick);
  }

  function onClick(e) {
    const target = e.target.closest('[data-pr-something-trigger]');
    if (!target) return;
    e.preventDefault();
    // do the thing
  }

  document.querySelectorAll('[data-pr-something]').forEach(init);
  document.addEventListener('shopify:section:load', (e) => {
    e.target.querySelectorAll('[data-pr-something]').forEach(init);
  });
})();
```

**Why this pattern**:
- Smaller than custom elements (no class boilerplate, no constructor chains).
- Compliance gate Check #5 forbids JS class names that match Dawn signatures. IIFE has no class names to flag.
- Easier to reason about — every script is "find this attribute, listen for this event, do this thing."

### Custom events

Modules communicate via namespaced custom events:

| Event | Detail | Emitted by | Listeners |
|-------|--------|-----------|-----------|
| `pr:qty-change` | `{ value, input }` | qty-stepper | open for app/B2B integrations |
| `pr:variant:change` | `{ variant, product, picker }` | variant-picker | product-media, sticky-atc |
| `pr:cart:update` | `{ cart }` | cart-drawer | open for analytics |
| `pr:cart:error` | server JSON | cart-drawer | open for inline error UI (v1.1) |
| `pr:cart:open` | — | (caller) | cart-drawer (opens drawer) |
| `pr:collection:update` | `{ url }` | collection-filters | open for analytics |

### Script loading

All twelve modules are loaded with `<script defer>` from `theme/layout/theme.liquid` in source order. No `async`, no module imports.

### Section JS re-init

Modules must handle `shopify:section:load` — fired when the merchant edits a section in the theme editor. The init function should be idempotent (guard with `dataset.prInit`).

---

## Liquid patterns

### Defensive guards

Every section must survive missing data:

```liquid
{%- if product.media.size > 0 -%}
  {% for media in product.media %}
    {{ media | image_url: width: 800 | image_tag: alt: product.title }}
  {% endfor %}
{%- else -%}
  {{ 'product-1' | placeholder_svg_tag }}
{%- endif -%}
```

```liquid
{%- assign menu = linklists[settings.header_menu] -%}
{%- if menu != blank -%}
  <nav>...</nav>
{%- endif -%}
```

Use `| default:` filters liberally:

```liquid
{{ section.settings.heading | default: 'Latest' }}
```

### Translation keys

Every user-facing string uses `{{ 'key' | t }}`. Schema strings use `t:` keys backed by `locales/en.default.schema.json`. Don't hardcode English strings.

### Image rendering

Use the `pr-image` snippet for consistent responsive behavior:

```liquid
{% render 'pr-image',
    image: section.settings.image,
    alt: section.settings.image_alt | default: section.settings.heading,
    sizes: '(min-width: 1024px) 50vw, 100vw' %}
```

Never use the deprecated `img_url` / `img_tag` filters.

### Section schema discipline

- Section names ≤ 25 characters.
- Every setting has a `t:` label.
- Non-obvious settings have `info`.
- Empty array `enabled_on: { "groups": [] }` is invalid — drop the key entirely if you mean "always enabled."
- `presets` array can be omitted for utility sections that should not appear in the section picker.

---

## Section vs. snippet vs. block

| Use case | Pick |
|----------|------|
| Reusable full-width module a merchant can add to a template | **Section** |
| Reusable markup chunk that takes parameters (image, card, badge) | **Snippet** |
| Small reusable nestable component inside a section | **Block** (in the new `blocks/` directory) |
| Endpoint for AJAX re-render (Section Rendering API) | **Section** — must exist as a `.liquid` file in `sections/` |

The cart drawer is a section specifically so we can re-fetch it via `?section_id=pr-cart-drawer`.

---

## How to extend

### Add a new section

1. Create `themes/protocol/theme/sections/pr-<name>.liquid`.
2. Start with this skeleton:

```liquid
{%- comment -%}
  pr-<name>.liquid — <one-line purpose>.
  Contract: stages/04_section_planning/output/section-contracts/pr-<name>.md
{%- endcomment -%}

<section class="pr-section pr-<name>" {{ section.shopify_attributes }}>
  <div class="pr-container pr-container--{{ section.settings.container_width }}">
    {{ section.settings.heading | escape }}
  </div>
</section>

{% schema %}
{
  "name": "<Name>",
  "tag": "section",
  "class": "pr-<name>-section",
  "settings": [
    { "type": "text", "id": "heading", "label": "t:sections.<name>.heading_label" }
  ],
  "presets": [{ "name": "<Name>" }]
}
{% endschema %}
```

3. Add styles to `theme/assets/pr-app.css` under a `/* ---------- <Name> ---------- */` comment.
4. Add translation keys to `theme/locales/en.default.schema.json`.
5. Run `npm run lint:theme` from `themes/protocol/`. Then `npm run qa:base-compliance` from repo root.

### Add interaction JS

1. Create `theme/assets/pr-<name>.js` as an IIFE.
2. Add `<script src="{{ 'pr-<name>.js' | asset_url }}" defer></script>` to `theme/layout/theme.liquid` (in alphabetical order with the others).
3. Wire DOM via `data-pr-*` attributes; do not query by class name.
4. Use a custom event (`pr:<noun>:<verb>`) if other modules need to react.

### Add a setting to a theme settings group

1. Edit `theme/config/settings_schema.json`.
2. Add the translation key to `theme/locales/en.default.schema.json`.
3. Consume in Liquid via `{{ settings.<id> }}`.
4. If it controls a CSS value, plumb through `pr-css-variables.liquid`.
5. Schema changes that rename or remove settings are MAJOR semver bumps — see [release-rules.md](../../../_config/release-rules.md).

---

## Build + commands

All commands run from `themes/protocol/` unless noted:

```bash
npm run dev          # shopify theme dev — local preview on test store
npm run push         # push to ninebind-protocol live theme
npm run push:unpublished  # push as unpublished draft
npm run pull         # pull settings_data.json + assets back
npm run lint         # CSS + Liquid lint
npm run lint:css     # stylelint on src/
npm run lint:theme   # shopify theme check
npm run format       # prettier
```

From the repo root:

```bash
npm run qa:base-compliance     # Dawn/Horizon non-derivation gate
node scripts/factory/package-theme.mjs --name=protocol  # build release manifest + print zip command
```

---

## What NOT to do

- ❌ Don't introduce a build pipeline. ES2020 + raw CSS is intentional.
- ❌ Don't add a CSS framework. Tailwind config exists from scaffold but is unused.
- ❌ Don't import a JS framework. Vanilla only.
- ❌ Don't name a JS class `CartItems`, `ProductInfo`, `PredictiveSearch`, `StickyHeader`, or `MenuDrawer` — those are Dawn signatures and trip the compliance gate.
- ❌ Don't edit the first commit of `themes/protocol/` (the untouched Skeleton baseline).
- ❌ Don't push to the live theme without `--nodelete --allow-live` and (for production stores) explicit human approval.
- ❌ Don't add a setting without translation keys + schema validation.
- ❌ Don't query DOM by class name in JS — use `data-pr-*` attributes.
- ❌ Don't hardcode store-specific copy, products, or images.

---

## Pointers

- File ownership: [`_config/file-ownership-map.md`](../../../_config/file-ownership-map.md)
- Compliance gate spec: [`_config/compliance-gate.md`](../../../_config/compliance-gate.md)
- Performance budget: [`_config/performance-budget.md`](../../../_config/performance-budget.md)
- Accessibility rules: [`_config/accessibility-rules.md`](../../../_config/accessibility-rules.md)
- Decisions log (per-theme): [`themes/protocol/decisions.md`](../decisions.md)
- All Stage handoffs: [`stages/<NN>_<name>/output/HANDOFF.md`](../../../stages/)

---

## Questions

If you find an undocumented setting, file path, or behavior, treat it as a missing entry in this doc and raise a PR. The decisions log is the source of truth for "why is it like this" questions.
