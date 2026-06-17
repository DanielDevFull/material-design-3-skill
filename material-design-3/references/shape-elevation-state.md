# M3 Shape, Elevation & State Layers

## Shape scale (corner radius)

| Token | Radius | Typical components |
|---|---|---|
| none | 0 | full-bleed elements, edge-to-edge |
| extra-small | 4px | text fields, snackbars, menus |
| small | 8px | chips |
| medium | 12px | cards |
| large | 16px | FAB, extended FAB, side sheet (leading corners), nav drawer |
| extra-large | 28px | dialogs, large FAB, bottom sheet (top corners), date/time pickers |
| full | pill / circle | buttons, icon buttons, switches, nav active indicator, badges, search bar |

**M3 Expressive** extends the scale with intermediate sizes —
`large-increased` (20px), `extra-large-increased` (32px), `extra-extra-large`
(48px) — and a **shape morph** behavior: shapes animate between forms on
interaction (e.g. a button's corners go from full → medium on press; the split
button's trailing affordance changes shape when opened). Replicate this on the
web by transitioning `border-radius` with `emphasized` easing.

Corners can be **symmetric** (all four) or **asymmetric** (e.g. only the top two
on a bottom sheet). Use logical per-corner radii when only some corners round.

## Elevation

M3 has 6 elevation levels. Elevation is expressed by **two means at once**:
1. a **tonal overlay** — the surface tints toward `surface-tint` (primary) /
   steps up the `surface-container-*` tone; and
2. a **shadow** (subtler than Material 2's).

| Level | dp | Tonal surface (practical web mapping) | Used by |
|---|---|---|---|
| 0 | 0 | surface / surface-container-lowest | default, flat cards, text buttons |
| 1 | 1 | surface-container-low | elevated card (resting), elevated button |
| 2 | 3 | surface-container | top app bar (scrolled), menus, hovered elevated card |
| 3 | 6 | surface-container-high | FAB (resting), dialogs, search view, modal bottom sheet |
| 4 | 8 | surface-container-high | FAB (hover/pressed), navigation drawer |
| 5 | 12 | surface-container-highest | highest transient surfaces |

Shadow recipes live in `--md-sys-elevation-level1..5` in `m3-tokens.css`. Each
is a **two-layer** shadow (a tight key shadow at 30% + a soft ambient shadow at
15%) — this is what makes M3 shadows read as M3 and not generic.

**Key principle:** when you raise elevation, *also* step the surface container
tone up — don't just add a shadow to a flat `surface`. In dark mode the tonal
step does most of the work because shadows are nearly invisible on dark UIs.

## State layers

Interaction feedback is a **semi-transparent overlay of the element's content
color** (`on-*`), not a different background color. Opacities:

| State | Opacity |
|---|---|
| Hover | 8% |
| Focus | 10% |
| Pressed | 10% |
| Dragged | 16% |

Tokens: `--md-sys-state-*-opacity`. The `.md-state` scaffold in
`m3-components.css` implements this with a `::before` overlay tinted
`currentColor`. Every interactive element (buttons, list items, chips, nav
items, icon buttons, menu items) should carry a state layer — its absence is an
immediate tell that a UI isn't really M3.

**Disabled** state is conventional, not a state layer: content at **38%**
opacity, container fill at **12%** opacity of `on-surface` (see the
`:disabled` rules in the button styles).

## Ripple
Android renders a touch **ripple** inside the state layer. On the web it's
optional; a radial expand from the pointer using `standard` easing over ~`short4`
(200ms) is a faithful approximation, but the static state layer is the priority.
