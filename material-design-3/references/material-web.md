# Using Google's official components directly (`@material/web`)

For **maximum fidelity**, use Google's own Material 3 web components instead of
hand-written CSS. They are the same components Google ships, so they match the
spec exactly (color roles, shapes, ripple, state layers, a11y). Reach for this
when the user wants guaranteed-faithful M3 or asks to "use the real Material
components."

## Load from CDN (no build step)
```html
<head>
  <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700&display=swap">
  <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined">
  <script type="importmap">
    { "imports": { "@material/web/": "https://esm.run/@material/web/" } }
  </script>
  <script type="module">
    import '@material/web/all.js';
    import { styles as typescaleStyles } from '@material/web/typography/md-typescale-styles.js';
    document.adoptedStyleSheets.push(typescaleStyles.styleSheet);
  </script>
</head>
```
Import only what you use for smaller bundles, e.g.
`import '@material/web/button/filled-button.js';`.

## Theming = the SAME tokens
Material Web reads the exact `--md-sys-color-*` custom properties from
`m3-tokens.css`. So apply your generated scheme to `:root` and the Google
components adopt it automatically — your hand-CSS components and the official
components share one theme. Type scale classes are `.md-typescale-*`
(e.g. `md-typescale-headline-small`).

## Components available (web components)
Buttons (`md-elevated-button`, `md-filled-button`, `md-filled-tonal-button`,
`md-outlined-button`, `md-text-button`), FAB (`md-fab`, `md-branded-fab`),
icon buttons (`md-icon-button`, `md-filled-icon-button`,
`md-filled-tonal-icon-button`, `md-outlined-icon-button`), `md-checkbox`,
`md-radio`, `md-switch`, `md-slider`, chips (`md-chip-set` +
`md-assist-chip`/`md-filter-chip`/`md-input-chip`/`md-suggestion-chip`),
`md-dialog`, `md-divider`, `md-elevation`, `md-icon`, lists (`md-list`,
`md-list-item`), menus (`md-menu`, `md-menu-item`, `md-sub-menu`), progress
(`md-circular-progress`, `md-linear-progress`), `md-ripple`, `md-focus-ring`,
selects (`md-filled-select`, `md-outlined-select`, `md-select-option`), tabs
(`md-tabs`, `md-primary-tab`, `md-secondary-tab`), text fields
(`md-filled-text-field`, `md-outlined-text-field`).

```html
<md-filled-button>Salvar</md-filled-button>
<md-outlined-text-field label="Nome"></md-outlined-text-field>
<md-switch selected></md-switch>
<md-list>
  <md-list-item>
    <md-icon slot="start">folder</md-icon>
    Documentos
  </md-list-item>
</md-list>
```

## What `@material/web` does NOT include — use the skill's CSS for these
Material Web is in maintenance mode and never shipped: **top app bar,
navigation bar / rail / drawer, snackbar, tooltip, bottom/side sheets, search,
carousel, date picker, time picker**, and the Expressive **split button /
button group / FAB menu / toolbars**. Build those from `m3-components.css` +
the specs in `components.md` (they share the same tokens, so they sit seamlessly
next to the official components).

## Other authoritative, non-SPA sources to read directly
`m3.material.io` is a JS SPA and returns empty to fetchers — go to source instead:
- **Material Web** components & code: github.com/material-components/material-web (`docs/components/`).
- **MDC Android** per-component specs (anatomy, role mapping):
  raw.githubusercontent.com/material-components/material-components-android/master/docs/components/<Name>.md
- **Material Theme Builder** (generate/export a color scheme):
  material-foundation.github.io/material-theme-builder
- **Compose Material3** API + values: developer.android.com/jetpack/androidx/releases/compose-material3.
