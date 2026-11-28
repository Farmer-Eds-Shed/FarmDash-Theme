# FarmDash Theme

Shared visual language for [FarmDash.ie](https://farmdash.ie) equipment companion utilities.

**Status:** Initial design system, proposed v1.0.0. Based on the theme used by the [AWR Web Utility](https://awr.farmdash.ie/).

## Contents

- `farmdash.css` — CSS variables and opt-in `fd-` component classes.
- `index.html` — static, interactive living style guide.
- `CHANGELOG.md` — history of visual design releases.

## Preview

Open `index.html` locally in a browser. It has no build process, package manager or external dependencies. Optionally publish this repository as a static site.

## Integration

For now, copy a specific tagged release of `farmdash.css` into each utility. Avoid referencing the mutable GitHub `main` branch at runtime.

```html
<link rel="stylesheet" href="./farmdash.css">
<body class="fd-app">
  <main class="fd-container">
    <section class="fd-card">
      <h1 class="fd-heading">My Utility</h1>
      <button class="fd-btn fd-btn--primary">Connect</button>
    </section>
  </main>
</body>
```

All components are opt-in classes with the `fd-` prefix. The root design tokens also use `--fd-` to avoid collisions. Application-specific styling belongs in each application's own stylesheet **after** `farmdash.css`.

The existing AWR app uses its earlier `--brand`, `.btn`, `.pill`, and other classes; this repository does **not** automatically update that application. Migrating any app to `fd-` classes should be a separate, tested change.

## Colours

| Token | Value | Purpose |
| --- | --- | --- |
| `--fd-green` | `#28794B` | Brand and primary actions |
| `--fd-slate` | `#243746` | Main text and headings |
| `--fd-bg` | `#F4F7F5` | Background |
| `--fd-surface` | `#FFFFFF` | Cards and form surfaces |
| `--fd-muted` | `#64748B` | Secondary labels |
| `--fd-danger` | `#C95757` | Destructive actions |

## Principles

- Distinct FarmDash brand, not tied to reader manufacturers.
- Keep equipment workflows functional, legible and mobile friendly.
- Prefer local assets for offline-friendly tools.
- Keep stable sites separate from test versions.
- No JS framework or required central stylesheet server.

## Versioning

Use semantic tags (starting with `v1.0.0` after review). Avoid breaking app-wide global selectors without a major version change. Document visual breaking changes in the changelog.

## Assets

No official logo or favicon is included yet. Add them only after a design has been agreed; don't treat a generic placeholder as approved FarmDash branding.
