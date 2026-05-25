# Support — Protocol v1.0.0

## Channel

Open a ticket via the issue tracker for the Protocol theme. Repository link is published in the Theme Store listing once the v1.0.0 zip is submitted.

For private merchants who received the theme directly (custom-client track), contact the developer who provisioned the theme.

## Response time

- **Critical bugs** (storefront broken, cart can't checkout, theme won't upload): target 1 business day.
- **High** (specific section misrendering, accessibility violation, perf regression): target 3 business days.
- **Normal** (cosmetic, copy, request-for-comment): best effort, typically within 2 weeks.

## What's in scope

- Bugs in Protocol-shipped code (anything under `themes/protocol/theme/`).
- Documentation gaps where a real merchant got stuck.
- Compliance regressions (Dawn/Horizon lineage creep, accessibility violations).
- Performance regressions vs. the v1.0.0 baseline (mobile 94 / desktop 100 Lighthouse perf).

## What's out of scope

- Third-party app misbehavior. (We document `@app` slot conventions; what apps do inside those slots is the app's responsibility.)
- Merchant code changes after install. (If you've edited `themes/protocol/theme/` directly, we can advise but not maintain.)
- Shopify platform issues. Report those via your Shopify admin.
- Free customizations for individual merchants. (We may write a recipe in the developer handoff if the request is broadly useful.)

## Patch / update policy

- **Patches** (1.0.x): bug fixes, performance fixes, copy fixes. Released as needed, no settings impact.
- **Minor** (1.x.0): new sections, new settings, additive changes. Released roughly quarterly.
- **Major** (x.0.0): breaking changes to settings or templates. Released with migration notes and at least 90 days' notice.

Upgrading: merchants pull the latest zip from the release archive, upload to a new theme slot, preview, then publish. Settings are preserved within a minor version line.

## Reporting a bug

Useful info to include:

1. Theme version (`themes/protocol/release/version.json` → `version`).
2. Browser + version, OS, device (especially "mobile Safari 17 on iPhone 14").
3. URL where the issue occurs.
4. Screenshot or screen recording.
5. Console errors (DevTools → Console).
6. What you expected, what you saw.

The first three alone usually unblock investigation.

## Known limitations

Before filing a bug, check [known-limitations.md](../release/known-limitations.md). The 14 documented limitations are intentional v1 trade-offs with explicit v-targets for resolution.
