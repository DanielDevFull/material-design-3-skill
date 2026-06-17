# M3 Components — Anatomy & Specs

Ready-made CSS for these lives in `assets/m3-components.css`. This file is the
spec reference: dimensions, the color roles each part uses, and behavior. When a
design needs a component not in the CSS, build it from these specs + the tokens.

## Buttons (5 types)
Height **40dp**, shape **full** (pill), label = **Label Large**, horizontal
padding **24dp** (16dp on the icon-leading side), icon **18dp**, gap **8dp**.
Emphasis order (high→low): **Filled → Tonal → Elevated → Outlined → Text**.

| Type | Container | Label/icon | Notes |
|---|---|---|---|
| Filled | primary | on-primary | highest emphasis, the primary action |
| Tonal | secondary-container | on-secondary-container | medium-high; pairs with a filled button |
| Elevated | surface-container-low + level1 shadow | primary | for placement on busy/colored bgs |
| Outlined | transparent + outline-variant border | primary | medium emphasis |
| Text | transparent (12dp padding) | primary | lowest; in dialogs, cards |

Disabled: container `on-surface` @12%, label `on-surface` @38%.
**Expressive:** sizes XS/S/M/L/XL and shape-morph on press (full → medium corner).

## Button group / Split button (Expressive)
- **Button group** — a connected row of buttons/icon-buttons that share shape &
  motion; the pressed item can widen and neighbors compress.
- **Split button** — a primary action + a connected trailing affordance (e.g. a
  dropdown arrow) that **changes shape/spins** when its menu opens. 5 sizes, 4
  color styles (elevated/filled/tonal/outlined).

## Segmented buttons
A single connected row of 2–5 related options sharing one **full (pill)** outer
shape, height **40dp**, 1dp `outline` border between segments. Selected segment =
`secondary-container` + `on-secondary-container` (often with a leading check);
unselected = transparent + `on-surface`. Single- or multi-select. Use for
switching views/filters — not for primary actions (that's buttons).

## FAB & FAB menu
- FAB **56dp**, corner **large (16)**, `primary-container`/`on-primary-container`
  (or surface/secondary/tertiary styles), level-3 shadow → level-4 on hover.
- Small **40dp** (corner medium), Large **96dp** (corner extra-large).
- **Extended FAB**: 56dp tall, icon + Label Large, auto width, 20dp padding.
- **FAB menu (Expressive)** — tapping the FAB expands a column of labeled
  actions with contrasting colors; replaces the old speed-dial / stacked small FABs.

## Icon buttons
40dp target / **48dp touch target**, 24dp icon. Variants: standard, filled,
tonal, outlined; each can be a toggle (selected/unselected). Use `on-surface-
variant` for the standard resting icon color.

## Cards (3 types)
Corner **medium (12)**. **Elevated** (surface-container-low + level1, →level2 on
hover), **Filled** (surface-container-highest, no shadow), **Outlined**
(surface + outline-variant border). Cards group content + actions for a single
subject; they are containers, not buttons — but can be made clickable with a
state layer.

## Text fields (2 types)
Height **56dp**. **Filled** (surface-container-highest fill, 4dp top corners,
1dp bottom indicator that thickens to a 2dp primary indicator on focus) and
**Outlined** (1dp outline → 2dp primary on focus, notched floating label).
Parts: leading/trailing icon, label (floats up on focus/value), input, supporting
text (Body Small, `on-surface-variant`), optional character counter. Error state
recolors label/indicator/supporting to `error`.

## Chips (4 types)
Height **32dp**, corner **small (8)**, Label Large.
- **Assist** — action related to content (leading icon, outline).
- **Filter** — toggleable selection; selected = `secondary-container` +
  checkmark, border removed.
- **Input** — represents a discrete entry (token) with a trailing remove "×".
- **Suggestion** — dynamically generated suggested response.

## Selection controls
- **Switch** — track **52×32**, thumb **16** (off) → **24** (on); off uses
  `surface-container-highest`/`outline`, on uses `primary`/`on-primary`. Thumb may
  show a checkmark icon when on.
- **Checkbox** — 18dp box in 40dp target; unchecked = 2dp `on-surface-variant`
  outline, checked = `primary` fill + `on-primary` check.
- **Radio** — 20dp in 40dp target; selected = `primary` ring + dot.
- **Slider** — 4dp track (`primary` active / `secondary-container` inactive),
  handle, optional value label and tick marks; continuous or discrete.

## Navigation
- **Navigation bar** (Compact, bottom) — **80dp** tall, 3–5 destinations, each
  with icon + Label Medium; **active item** shows a **pill active indicator**
  (`secondary-container`) behind the icon. Active icon often FILL 1.
- **Navigation rail** (Medium+, left) — **80dp** wide, same active-indicator
  pattern, optional FAB/menu at top.
- **Navigation drawer** (Large+) — **360dp** wide, standard (permanent) or modal
  (over scrim); items are pill-shaped rows, selected = `secondary-container`.

## App bars / Toolbars
- **Top app bar** — small/center **64**, medium **112**, large **152**; holds
  leading nav icon, title (Title Large), trailing actions. Tints to
  `surface-container` when content scrolls under it.
- **Toolbars (Expressive)** — **docked toolbar** (replaces the deprecated bottom
  app bar) and **floating toolbar** (pill container floating above content).

## Lists
Rows of **56 / 72 / 88dp** (1/2/3 line). Parts: leading (icon/avatar/image),
headline (Body Large), supporting text (Body Medium, `on-surface-variant`),
trailing (icon/text/switch/checkbox). Section headers use Title Small.

## Dialogs
Corner **extra-large (28)**, `surface-container-high`, level-3 shadow, width
280–560dp, 24dp padding. Parts: optional hero icon, headline (Headline Small),
body (Body Medium, `on-surface-variant`), text-button actions bottom-right.
**Full-screen dialog** on Compact for complex forms. Scrim at 32%.

## Sheets
- **Bottom sheet** — top corners **extra-large (28)**, surface-container-low;
  modal (with scrim, level-1) or standard; 32dp-wide drag handle
  (`on-surface-variant`) centered at top.
- **Side sheet** — docks to the trailing edge for supplementary content; leading
  vertical corners **large (16)**, surface-container-low; standard or modal.

## Menus
Min width **112**, corner **extra-small (4)**, `surface-container` + level-2.
Items 48dp tall, Label Large, optional leading icon + trailing shortcut.

## Snackbar
Single line min **48dp**, corner **extra-small (4)**, `inverse-surface` /
`inverse-on-surface`, optional action in `inverse-primary`. One at a time, bottom
of screen, auto-dismiss.

## Tabs
**48dp** tall. Primary (with icon) or secondary. Active tab = `primary` label +
a 3dp `primary` active indicator under it; inactive = `on-surface-variant`.
Indicator slides between tabs on change.

## Progress indicators
- **Linear** — 4dp track (`secondary-container`) + `primary` bar; determinate or
  indeterminate.
- **Circular** — `primary` arc, optional track.
- **Loading indicator (Expressive)** — a small morphing-shape indicator for
  short (<5s) loads and pull-to-refresh; replaces most indeterminate spinners.

## Other
- **Badge** — `error`/`on-error`, full shape; small **6dp dot** or numeric (16dp,
  Label Small).
- **Tooltip** — plain (one line, inverse-surface) or rich (surface-container).
- **Divider** — 1dp `outline-variant`; full-width or inset.
- **Search** — search bar (resting, full shape, surface-container-high) expanding
  into a search view (full-screen results on Compact).
- **Carousel (Expressive)** — multi-browse / hero layouts with dynamically sized
  items that resize as they scroll.
- **Date picker** (modal) — `surface-container-high`, corner **extra-large (28)**,
  width ~328dp. Header: supporting label ("Select date", **label-medium** /
  `on-surface-variant`) + selected date as **headline-large** / `on-surface` with
  an edit icon, then a divider. Month/year nav buttons + arrows in
  `on-surface-variant`. Calendar = 7 columns, **40dp** circular day cells, weekday
  labels in **body-small** / `on-surface`. **Today** = 1dp `primary` outline ring;
  **selected** day = `primary` fill + `on-primary`. Cancel/OK text buttons.
- **Time picker** (dial + input) — `surface-container-high`, corner 28. Big
  hour/minute **display fields** (~96×80dp, **display-medium/large**): the active
  field = `primary-container` / `on-primary-container`, inactive =
  `surface-container-highest` / `on-surface`. Vertical **AM/PM toggle**
  (`outline` border; selected = `tertiary-container` / `on-tertiary-container`).
  **Clock dial** = 256dp `surface-container-highest`; numbers `on-surface`; hand +
  center dot `primary`; the selected number sits in a `primary` circle with
  `on-primary` text. (CSS: `.md-date-picker`, `.md-time-picker`, `.md-clock`.)
