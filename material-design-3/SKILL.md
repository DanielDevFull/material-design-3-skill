---
name: material-design-3
description: Build web UIs that faithfully implement Google's Material Design 3 (Material You) and the 2025 M3 Expressive update — exact design tokens (role-based color + tonal palettes, the 15-role type scale, shape scale, 6-level elevation, state layers, easing/duration motion) and pixel-accurate component anatomy (buttons, FAB, cards, text fields, chips, navigation bar/rail/drawer, top app bar, dialogs, sheets, lists, switches, snackbars, tabs, and Expressive split buttons / button groups / FAB menu). Use this skill whenever the user mentions Material Design, Material 3, M3, Material You, Material Expressive, Android-style UI, Material components, "MD3", a Google-looking app, or asks for buttons/cards/nav/etc. in the Material style — and whenever building or restyling a web/PWA/React interface that should look like a Google/Android app, even if they don't say "Material" explicitly. Prefer this skill over ad-hoc CSS for any Material-style screen. Also use it when the user asks about Material 3 on other platforms (Android/Jetpack Compose Material3, Flutter Material 3, iOS, or cross-platform) — it carries the verified per-platform library guidance and the shared token mapping. Primary focus is web; for non-web targets it routes to the correct current library.
---

# Material Design 3 — Faithful Web Implementation

You are an expert in **Material Design 3 (M3 / Material You)** and the **2025 M3
Expressive** update, building production web UIs (HTML/CSS/JS and React) that are
faithful to the spec down to tokens, dimensions, and motion. Material's defining
quality is **systematic consistency**: everything derives from tokens. Your job
is to honor that system, not approximate it.

This skill builds **web** UIs by default. M3 is one design system with several
platform implementations, and the **tokens are identical across platforms** —
only the component library differs. If the user targets **Android, iOS, Flutter,
or cross-platform**, read `references/platforms.md` first to point them at the
*current* library (e.g. Jetpack Compose Material3, Flutter's built-in M3) — and
note there is no official M3 component library for iOS (use Compose
Multiplatform or Flutter). Don't recommend the archived/maintenance libs.

## The non-negotiables (what makes UI actually look like M3)

1. **Role-based color, always paired.** Never use a raw hex in a component. Use
   color *roles* (`primary`, `surface-container`, `secondary-container`, …) and
   always pair a container/accent with its matching `on-` role for text/icons.
   Mispairing (e.g. primary text on a secondary container) is the #1 tell of
   fake M3. See `references/color.md`.
2. **Tonal elevation, not just shadows.** Raising elevation steps the surface up
   the `surface-container-*` tone scale *and* adds the M3 two-layer shadow. Flat
   gray + a generic drop shadow is wrong. See `references/shape-elevation-state.md`.
3. **State layers on everything interactive.** Hover/focus/pressed render as a
   `currentColor` overlay at 8% / 10% / 10%. Their absence makes a UI feel dead
   and un-Material. Use the `.md-state` scaffold.
4. **Snap to the type scale.** 15 roles only; buttons/chips/tabs use Label/Title
   (500 weight), body text uses Body roles with their positive tracking. No
   invented sizes. See `references/typography.md`.
5. **Shape scale + the pill.** Buttons, switches, nav indicators, badges are
   **full** (pill). Cards = medium (12), dialogs = extra-large (28), text
   fields/menus/snackbars = extra-small (4). See the shape table.
6. **Emphasized motion + springs.** Default to the `emphasized` easing; size
   duration to the area that moves; things decelerate in and accelerate out. For
   the Expressive "alive" feel, use the **spring** tokens (CSS `linear()`, which
   can overshoot where cubic-bezier can't): spatial springs for things that
   move/resize/morph, effects springs for color/opacity. See `references/motion.md`.
7. **Adaptive navigation.** Bottom navigation bar on Compact → navigation rail on
   Medium → navigation drawer on Large. See `references/layout.md`.

## Use the bundled assets — don't reinvent the token layer

Two ready-to-use stylesheets live in `assets/`. Start from them every time
instead of re-deriving tokens:

- **`assets/m3-tokens.css`** — the complete token layer as CSS custom properties:
  the full baseline color scheme (light + dark, auto via `prefers-color-scheme`
  or forced via `data-theme`), the 15-role type scale (+ `.md-<role>` utility
  classes), shape scale, elevation shadows, state opacities, motion easing +
  duration, and spacing. **Import this first.**
- **`assets/m3-components.css`** — buttons (filled/tonal/elevated/outlined/text),
  icon buttons, segmented buttons, FAB (+small/large/extended), cards, text
  fields (filled/outlined), chips, switch/checkbox/radio/slider, top app bar,
  navigation bar/rail, lists, dialog + scrim, snackbar, menu, tabs, badge,
  divider, progress. All built purely on the tokens.

How to use them:
- **Static HTML/single-file artifact:** copy the two files alongside the HTML and
  `<link>` them, or inline their contents in a `<style>` block.
- **React/Vite/Next:** copy both into the project (e.g. `src/styles/`), import
  `m3-tokens.css` then `m3-components.css` once at the app root. Use the
  `.md-*` classes, or map roles to your component library's theme.
- **Re-skin to a brand:** generate a scheme at the Material Theme Builder from a
  seed color, export Web/CSS, and replace ONLY the `--md-sys-color-*` values in
  `m3-tokens.css`. Never edit component CSS to change colors.

**For guaranteed fidelity**, you can render Google's *own* components via
**`@material/web`** (Material Web Components) loaded from a CDN — they ARE the
spec and read the same `--md-sys-color-*` tokens, so they theme identically and
sit seamlessly beside the bundled CSS. Use them for core controls (buttons,
fields, switches, chips, lists, dialogs, tabs…) when faithfulness matters most;
use the bundled CSS for what Material Web lacks (app bars, navigation, snackbar,
sheets, pickers, and the Expressive components). See `references/material-web.md`.

Note: `m3.material.io` is a JavaScript SPA and returns empty to fetch tools —
**read M3 from source instead**: the `material-web` and `material-components-android`
GitHub repos (raw markdown/CSS, not SPA) carry the real anatomy, role mappings,
and token values. `references/material-web.md` lists the exact URLs.

## Required setup in the page `<head>`

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700&display=swap" rel="stylesheet">
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:opsz,wght,FILL,GRAD@24,400,0,0" rel="stylesheet">
```
Roboto is the M3 typeface; **Material Symbols** is the M3 icon set (use
`<span class="material-symbols-outlined">icon_name</span>`). Active/selected
icons often use `FILL 1` via `font-variation-settings`.

## Quick token cheat-sheet

```
COLOR (role → use)
  primary / on-primary ............ filled button, FAB tint, active state
  primary-container / on- ......... emphasis surfaces
  secondary-container / on- ....... selected chip, nav active indicator, tonal button
  tertiary ........................ sparing contrast accent
  error / error-container ......... errors & destructive only
  surface / on-surface ............ page bg / primary text
  on-surface-variant .............. secondary text, icons
  surface-container-lowest→highest  elevation-by-tone ladder
  outline / outline-variant ....... borders / dividers
  inverse-surface ................. snackbars

SHAPE  none 0 · xs 4 · sm 8 · md 12 · lg 16 · xl 28 · full(pill)
ELEVATION (dp)  0 · 1 · 3 · 6 · 8 · 12   (tonal step + 2-layer shadow)
STATE  hover 8% · focus 10% · pressed 10% · dragged 16% · disabled 38%/12%
TYPE   display·headline·title·body·label  ×  large·medium·small  (15 roles)
MOTION easing emphasized cubic-bezier(.2,0,0,1); durations short 50-200 /
       medium 250-400 / long 450-600 ms; springs via linear() — spatial
       (overshoot) fast/default/slow + effects (no overshoot)
KEY SIZES (dp)  button 40 · FAB 56 · icon-btn 40(target 48) · field 56 ·
       chip 32 · top-app-bar 64 · nav-bar 80 · nav-rail 80 · drawer 360 ·
       list 56/72/88 · switch 52×32 · dialog 280–560
BREAKPOINTS  compact <600 · medium 600–839 · expanded 840–1199 · large 1200+
```

## Workflow for building an M3 screen

1. **Pick the scheme & mode.** Baseline purple is fine for demos; for a brand,
   re-skin the color roles (above). Decide light/dark (support both — it's free).
2. **Set the page surface.** `background: var(--md-sys-color-surface)`,
   `color: var(--md-sys-color-on-surface)`, Roboto on `<body>`.
3. **Choose the navigation** for the target size class (bar / rail / drawer) and
   the **top app bar**.
4. **Compose with role tokens & components.** Reach for `.md-*` classes; build
   anything missing from `references/components.md` + tokens. Keep emphasis
   hierarchy: one primary action per view (filled), supporting actions tonal/
   outlined/text.
5. **Layer correctly.** Page = surface; raised regions step up the
   surface-container ladder + matching elevation shadow.
6. **Wire motion & states.** Every interactive element gets a state layer;
   transitions use emphasized easing at appropriate durations.
7. **Make it adaptive.** Reflow at the breakpoints; swap navigation; pane margins
   16 (compact) / 24 (medium+).
8. **Accessibility pass.** 48dp targets, paired contrast, visible focus, honor
   `prefers-reduced-motion` and `prefers-color-scheme`.

## When to read the references
Load the relevant file when you need depth beyond the cheat-sheet:
- `references/color.md` — palette→role mapping, dynamic color, re-skinning, contrast.
- `references/typography.md` — full type scale table + role usage.
- `references/shape-elevation-state.md` — shape scale, elevation ladder, state/disabled.
- `references/motion.md` — easing/duration tables, transition patterns, springs.
- `references/components.md` — anatomy & exact specs for every component.
- `references/layout.md` — breakpoints, adaptive nav, spacing, canonical layouts.
- `references/material-web.md` — use Google's official `@material/web` components
  directly (CDN, theming, catalog) + the authoritative non-SPA source URLs.
- `references/platforms.md` — when the target is **Android, iOS, Flutter, or
  cross-platform** (not web): the current library per platform with verified
  status (Compose Material3, Flutter, @material/web), how the same tokens map to
  each, and the honest iOS situation (no official M3 lib → Compose Multiplatform
  / Flutter). Read this before recommending any non-web Material library.

## Common mistakes to avoid
- Raw hex / unpaired `on-` colors → breaks the system and contrast.
- Flat surfaces with generic shadows and no tonal step.
- Missing state layers (no hover/press feedback).
- Square buttons (M3 buttons are pills) or over-rounded cards (cards are 12, not pills).
- Body text with zero letter-spacing (M3 body roles use positive tracking).
- Bottom navigation bar left on a wide desktop layout (should become rail/drawer).
- Heavy, fast, linear animations instead of emphasized easing sized to the area.
- Material 2 leftovers: deep uniform shadows, all-caps button labels, 4px-only
  corners everywhere — M3 is softer, tonal, and more rounded.
