# Known Limitations — Protocol v1.0.0

Date: 2026-05-25
Theme: Protocol v1.0.0
Track: public-marketplace-theme

This document is consolidated from Stage 09's [qa-report.md](../../../stages/09_quality_review/output/qa-report.md) and is the authoritative list of things the theme **intentionally does not do**, or does only partially, at v1.0.0. Every item below is a deliberate trade-off — none is a bug masquerading as a feature.

Each entry is in the format:

> **What:** the limitation
> **Why:** the trade-off that made us choose it
> **Merchant impact:** how a real merchant feels the gap
> **Workaround:** what the merchant can do today
> **Planned for:** when (if) we expect to address it

---

## Accessibility

### 1. No `aria-live` cart-success announcement

**What:** When a product is AJAX-added to the cart, the cart count badge updates and the drawer slides open. There's no off-screen `aria-live="polite"` region that announces "Item added — N in cart."

**Why:** The visual+motion change is obvious to sighted users; adding a live region adds complexity that we wanted to defer to a v1.1 a11y refinement pass.

**Merchant impact:** Customers using screen readers learn the add succeeded by noticing the cart count changed, not by hearing a confirmation announcement. WCAG 2.1 AA still met.

**Workaround:** Customers can navigate to the cart drawer (now in focus after add) and hear its contents read.

**Planned for:** v1.1.

### 2. No `aria-live` predictive-search results announcement

**What:** Search results render into a `role="listbox"` but no `aria-live` region announces "N results found." Arrow-key navigation surfaces results to keyboard users.

**Why:** Combobox pattern handles this via `aria-activedescendant` — arrow keys read the current result. Adding a parallel live announcement would create dual chatter.

**Merchant impact:** Screen reader users get results via arrow-key exploration, not via passive announcement. Same as Shopify's own predictive search UX.

**Workaround:** None needed — pattern is WCAG-compliant as-is.

**Planned for:** v1.1 evaluation; may stay as-is if user-testing shows the current pattern works.

### 3. No inline error UI for cart errors

**What:** Server-side cart errors (out-of-stock, quantity > inventory, etc.) trigger a `pr:cart:error` custom event that no UI listens for. The underlying `<form>` still surfaces native errors.

**Why:** A polished inline error banner per-form needs design + ARIA work. v1 ships the event hook so v1.1 can wire it up without a behavior change.

**Merchant impact:** A customer who tries to add a sold-out variant sees a browser-default error from the form submission rather than a styled inline message.

**Workaround:** The native form fallback works.

**Planned for:** v1.1.

### 4. Per-preset contrast not automated

**What:** Only the default **Cyberpunk Cyan** preset is verified against WCAG AA 4.5:1 body-text contrast. The three other presets (Light Industrial, Console Mono, Aurora) need a per-preset audit.

**Why:** The factory does not yet have a token-pair contrast verifier; manual per-preset audit was out of v1 Stage 09 scope.

**Merchant impact:** A merchant who picks a non-default preset and additionally customizes a color slot can produce an unreadable combo without warning.

**Workaround:** Test color customizations against an online contrast checker; the theme also ships an `[data-pr-contrast="high"]` override class that boosts contrast.

**Planned for:** Factory enhancement, target v1.1.

---

## Editor & customization

### 5. No preset switcher in the theme editor

**What:** Presets (Cyberpunk Cyan, Light Industrial, Console Mono, Aurora) are picked at install. Switching after the merchant has customized colors requires manual color-by-color re-edit.

**Why:** A one-click preset switcher would have to either overwrite merchant customizations (data loss risk) or merge them in a way that's almost certainly wrong.

**Merchant impact:** Pick the preset carefully before customizing. Switching mid-customization is painful.

**Workaround:** Use the theme editor's "duplicate theme" feature to try presets in copies first.

**Planned for:** v1.2.

### 6. App block slot catalogue is per-section, not centralized

**What:** Sections that expose `@app` block slots are labeled in their schemas, but there's no single document or editor view listing every slot.

**Why:** Theme editor doesn't have a UI for "show me everywhere I can drop an app block."

**Merchant impact:** Merchants who install a reviews app or chat widget have to know which section to add it to.

**Workaround:** The Stage 11 documentation will list every slot. See [theme-editor-guide.md](../../../stages/11_release_notes/output/theme-editor-guide.md) once Stage 11 ships.

**Planned for:** Documented in Stage 11.

---

## Cart & interactions

### 7. Cart drawer intercepts every `/cart/add` form

**What:** The cart drawer JS uses a document-level `submit` listener that catches every `form[action$="/cart/add"]`. Apps that inject non-standard product forms may behave unexpectedly.

**Why:** A blanket intercept gave "drawer pops on add" UX everywhere for free. Per-form opt-in would force theme-builders to add `data-pr-ajax="true"` to every product form, which is fragile.

**Merchant impact:** Third-party apps with custom product forms (e.g., bundle builders, B2B quick-order pads) may either work fine or get caught by the drawer's handler with mixed results.

**Workaround:** If a specific app misbehaves, the drawer's `addFromForm` can be bypassed by stopping submit propagation in the app's form handler.

**Planned for:** v1.1 — add a `data-pr-no-cart-drawer` attribute to opt forms out.

### 8. Recently viewed depends on a product-handle DOM marker

**What:** The recently-viewed module reads `document.body.dataset.prProductHandle`, then any `[data-pr-product-handle]` element, then the variant picker's `data-product-handle`. A fully custom product template without any of these won't track product views.

**Why:** Cleaner than parsing the URL pathname for the handle. All built-in templates render the variant picker, so this is robust for the default install.

**Merchant impact:** Merchants who replace the product template with a custom one need to add a `data-pr-product-handle` attribute somewhere on the page for recently-viewed to keep working.

**Workaround:** Add `<meta data-pr-product-handle="{{ product.handle }}">` to any custom product template.

**Planned for:** Documented; no code change planned.

### 9. Predictive search shortcut keys may collide

**What:** Pressing `/` or `Cmd/Ctrl+K` (when not in an input) opens the predictive search overlay.

**Why:** These are the de facto conventions on text-heavy sites (Slack, GitHub, Linear). Most users expect them.

**Merchant impact:** Merchants who install an app with conflicting shortcuts may see the search overlay open when they didn't expect.

**Workaround:** None currently; the listeners are non-passive but always preventDefault when matched.

**Planned for:** v1.2 — expose as a setting (`enable_search_shortcuts: bool`).

---

## Performance & measurement coverage

### 10. Per-page Lighthouse data captured only for homepage + product

**What:** Stage 09 captured Lighthouse for homepage (mobile + desktop) and product (mobile + desktop). Collection, cart, and search pages were not measured this release.

**Why:** Two pages with identical critical-path architecture matched exactly (94/100 on both); the cost-benefit on running three more was low for a v1 release.

**Merchant impact:** None at install time. Before submitting to Shopify Theme Store, the missing pages should be measured.

**Workaround:** Pre-submission QA task documented in Stage 09's [theme-store-readiness.md](../../../stages/09_quality_review/output/theme-store-readiness.md).

**Planned for:** Pre-submission QA pass.

### 11. Per-metric LCP / CLS / TBT not separately captured

**What:** Lighthouse category scores (Performance 94/100, etc.) are recorded; the individual LCP / CLS / TBT / INP numbers are not separately captured into the Stage 09 reports.

**Why:** Category scores already imply the per-metric numbers are within budget. Capturing every detail was out of v1 Stage 09 scope.

**Merchant impact:** None at install time. Pre-submission QA captures them.

**Workaround:** Run Lighthouse → expand "View Original Trace" → metrics panel.

**Planned for:** Pre-submission QA pass.

---

## Architecture

### 12. No build step / no minification

**What:** Theme JS ships raw as ES2020. CSS is hand-written (no PostCSS transform). No tree-shaking, no minification.

**Why:** Total payload is so small (~13 KB compressed JS, ~12 KB compressed CSS) that minification savings would be marginal (~3 KB total). A build step adds maintenance overhead and diverges from the Skeleton baseline.

**Merchant impact:** None. Performance budget comfortably met.

**Workaround:** None needed.

**Planned for:** Stays as-is unless theme payload grows past ~30 KB compressed.

### 13. Tailwind config present but unused

**What:** `themes/protocol/tailwind.config.mjs` exists from the Stage 05 scaffold but the production CSS does not use Tailwind — it's hand-authored CSS with custom properties.

**Why:** The scaffold copies the file in case a theme decides to use Tailwind; Protocol chose not to. Removing it would be churn.

**Merchant impact:** None — the file is not referenced at theme runtime.

**Workaround:** None needed.

**Planned for:** Possible cleanup in v1.1.

---

## Documentation gaps

### 14. No automated theme regression test suite

**What:** Stage 09 is a paper review + Lighthouse spot-check. There is no Playwright suite, no axe-core CI, no per-template snapshot test.

**Why:** Automated theme testing is a factory capability, not a v1 theme deliverable.

**Merchant impact:** None at install time. v1.1 patches will be QA'd manually.

**Workaround:** Merchants who fork the theme can wire their own CI.

**Planned for:** Factory enhancement, no v-target yet.
