# M3 Color System

The M3 color system is **role-based**. You never apply a raw hex; you apply a
*role* (e.g. `primary`, `surface-container`). Roles are generated from a small
set of **tonal palettes**, so light/dark and any re-skin stay internally
consistent and accessible.

## The pipeline: seed → palettes → roles

1. **Source/seed color** (e.g. `#6750A4`) → HCT color space.
2. Five **key colors** are derived: Primary, Secondary, Tertiary, Neutral,
   Neutral Variant (plus Error).
3. Each key color expands into a **tonal palette** of 13 tones:
   `0, 10, 20, 30, 40, 50, 60, 70, 80, 90, 95, 99, 100`
   (0 = black, 100 = white; the number is luminance).
4. **Roles** map to specific tones, *differently* for light vs dark — this is
   why the same palette produces a coherent scheme in both modes.

## Tone → role mapping (memorize this — it's the heart of M3)

| Role | Light tone | Dark tone |
|---|---|---|
| Primary | P40 | P80 |
| On Primary | P100 | P20 |
| Primary Container | P90 | P30 |
| On Primary Container | P10 | P90 |
| Secondary | S40 | S80 |
| Secondary Container | S90 | S30 |
| Tertiary | T40 | T80 |
| Error | E40 | E80 |
| Error Container | E90 | E30 |
| Surface | N98 | N6 |
| On Surface | N10 | N90 |
| Surface Variant | NV90 | NV30 |
| On Surface Variant | NV30 | NV80 |
| Outline | NV50 | NV60 |
| Outline Variant | NV80 | NV30 |
| Surface Dim | N87 | N6 |
| Surface Bright | N98 | N24 |
| Surface Container Lowest | N100 | N4 |
| Surface Container Low | N96 | N10 |
| Surface Container | N94 | N12 |
| Surface Container High | N92 | N17 |
| Surface Container Highest | N90 | N22 |
| Inverse Surface | N20 | N90 |
| Inverse Primary | P80 | P40 |

Containers are tonal swaps in dark mode (light uses the *light* container/dark
text; dark uses the *dark* container/light text) — never just invert.

## The golden rule: pair every color with its `on-` role

Each container/accent role has a matching `on-` role guaranteed to meet WCAG
contrast. **Always** use them together:

- `primary` text/icons → `on-primary`
- `primary-container` bg → `on-primary-container`
- `surface` bg → `on-surface` (primary text) / `on-surface-variant` (secondary text, icons)
- `secondary-container` (e.g. selected chip, nav indicator) → `on-secondary-container`
- `error-container` → `on-error-container`

Never put `primary` text on `secondary-container`, etc. — that's the canonical M3 mistake.

## When to use which role

- **primary** — highest-emphasis actions: filled buttons, FAB tint, active states, selected switch.
- **secondary** — less-prominent accents: filter chips, secondary toggles.
- **tertiary** — contrasting accent to balance/highlight; use sparingly.
- **error** — only for error/destructive states.
- **surface** family — backgrounds. M3 replaced one flat "background" with a
  **surface container hierarchy** to express elevation *with tone instead of
  shadow*. Higher container = higher perceived elevation:
  `surface-container-lowest < low < (surface) < container < high < highest`.
  Cards, sheets, menus, nav bars sit on progressively higher containers.
- **surface-variant / outline-variant** — dividers, disabled fills, subtle borders.
- **outline** — decorative borders, text-field outlines.
- **inverse-surface / inverse-on-surface / inverse-primary** — snackbars and
  brief high-contrast surfaces that invert the scheme.
- **surface-tint** — the color (= primary) blended into elevated surfaces.
- **scrim** — modal backdrop, applied at ~32% opacity.
- **fixed / fixed-dim** roles — accent colors that stay the *same* across light
  and dark; used in adaptive layouts where a region must look identical in both.

## Surface tint & elevation
In M3, raising a surface's elevation tints it toward `surface-tint` (primary).
On the web the practical equivalent is stepping up the `surface-container-*`
role and adding the matching elevation shadow. Don't fake elevation with pure
gray drop-shadows on a flat surface — step the container tone too.

## Dynamic color (Material You)
On Android 12+ the seed comes from the user's wallpaper, regenerating all roles
at runtime. On the web you emulate this by generating a scheme from a brand seed
(Material Theme Builder → export CSS) and swapping only the role hex values in
`m3-tokens.css`. Everything else is already wired to the roles.

## Re-skinning
To rebrand: generate a new scheme at the Material Theme Builder
(material-foundation.github.io/material-theme-builder) from your seed color,
export "Web (CSS)", and replace the `--md-sys-color-*` values in the `:root`
and `[data-theme="dark"]` blocks. Do not touch any component CSS.
