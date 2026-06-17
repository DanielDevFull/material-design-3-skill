# M3 Layout & Adaptive Design

## Window size classes (breakpoints)
M3 layouts adapt across **width** size classes, not device names:

| Class | Width | Typical device | Primary navigation |
|---|---|---|---|
| Compact | 0–599dp | phone portrait | Navigation bar (bottom) |
| Medium | 600–839dp | tablet portrait, foldable | Navigation rail (left) |
| Expanded | 840–1199dp | tablet landscape, small desktop | Navigation rail, or drawer |
| Large | 1200–1599dp | desktop | Navigation drawer (standard) |
| Extra-large | 1600dp+ | large desktop / TV | Navigation drawer |

Navigation moves bottom → side as width grows. Don't keep a bottom nav bar on a
wide desktop layout — switch to a rail or permanent drawer.

## Spacing & margins
- Built on a **4dp grid**; spacing tokens: 4 / 8 / 12 / 16 / 24 / 32 / 40 / 48.
- **Pane margins** (the outer page gutter):
  - Compact: **16dp**
  - Medium and up: **24dp**
- **Spacing between panes** in multi-pane layouts: **24dp**.
- Content max measure for readability: keep body text columns ≤ ~70ch.

## Layout grid
- Compact: typically a single column of content.
- Medium/Expanded: 8–12 column grids; use a **list-detail** or **supporting
  pane** canonical layout rather than stretching one column full-bleed.

## Canonical layouts
- **List-detail** — list pane + detail pane side by side on Expanded+; collapses
  to list→detail navigation on Compact.
- **Supporting pane** — primary content + a secondary supporting pane (filters,
  info) that docks beside on wide, moves below/into a sheet on narrow.
- **Feed** — responsive grid of cards that reflows by column count.

## Component density & sizing (quick reference, dp)
- Touch target minimum: **48×48** (even if the visual is smaller, e.g. a 40px
  icon button still occupies a 48px target).
- Top app bar: small/center **64**, medium **112**, large **152**.
- Navigation bar: **80** tall. Navigation rail: **80** wide. Drawer: **360** wide.
- Buttons: **40** tall (M3 Expressive adds XS 32 / S 40 / M 56 / L 96 / XL 136).
- FAB: small **40**, standard **56**, large **96**; extended **56** tall.
- Text fields: **56** tall. Chips: **32** tall. Lists: 1-line **56**, 2-line **72**, 3-line **88**.
- Switch: **52×32**. Checkbox box **18**, radio **20** (both in 40 targets).
- Dialog: min width **280**, max **560**.

## Safe areas & edge-to-edge
M3 (esp. on Android 15+) is **edge-to-edge**: content draws under the status and
navigation bars; pad interactive content with the device insets. On the web,
respect `env(safe-area-inset-*)` for PWAs and keep the bottom navigation bar
clear of the home indicator.

## Accessibility
- Color contrast comes free from the role/`on-` pairing — keep them paired.
- Maintain the 48dp target even for small controls.
- Provide visible focus (the focus state layer + a focus ring where appropriate).
- Honor `prefers-reduced-motion` and `prefers-color-scheme`.
