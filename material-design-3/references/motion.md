# M3 Motion

M3 motion has two systems: the **easing + duration** tokens (M3 baseline, maps
cleanly to CSS) and **motion physics / springs** (M3 Expressive, 2025). On the
web, use easing+duration for CSS transitions and reserve springs for JS-driven
animation where you need natural overshoot.

## Easing tokens (cubic-bezier)

| Token | cubic-bezier | Use for |
|---|---|---|
| linear | `0, 0, 1, 1` | continuous, mechanical (e.g. progress) |
| standard | `0.2, 0, 0, 1` | small, simple, in-place changes |
| standard-accelerate | `0.3, 0, 1, 1` | element leaving the screen |
| standard-decelerate | `0, 0, 0, 1` | element entering the screen |
| **emphasized** | `0.2, 0, 0, 1` | the default for most transitions — expressive begin & end |
| emphasized-accelerate | `0.3, 0, 0.8, 0.15` | emphasized element exiting |
| emphasized-decelerate | `0.05, 0.7, 0.1, 1` | emphasized element entering |

`emphasized` is technically a two-part curve in the spec; `0.2, 0, 0, 1` is the
recommended single-bezier approximation and is what the tokens use. Reach for
**emphasized** family by default — it's what gives M3 its signature feel.
Asymmetry matters: things should *decelerate* in (slow to a stop) and
*accelerate* out (speed up to leave).

## Duration tokens (ms)

| Group | Values | Use for |
|---|---|---|
| short1–4 | 50 / 100 / 150 / 200 | small utility transitions: state layers, icons, selection, switches |
| medium1–4 | 250 / 300 / 350 / 400 | entering/exiting elements, expanding cards, larger in-place changes |
| long1–4 | 450 / 500 / 550 / 600 | large surfaces entering/exiting, full-screen transitions |
| extra-long1–4 | 700 / 800 / 900 / 1000 | very large/ambient motion (rare) |

Rule of thumb: the **larger the area** that moves and the **farther** it
travels, the longer the duration. Small controls = short; full-screen = long.
Most component transitions land in short4 (200ms) to medium2 (300ms).

## Pairing easing + duration (common recipes)
- State layer hover/press: `short2 (100ms)` + `standard`.
- Switch thumb, selection, FAB shape morph: `short4 (200ms)` + `emphasized`.
- Card expand, menu/chip open: `medium2 (300ms)` + `emphasized`.
- Dialog/bottom-sheet enter: `medium4 (400ms)` + `emphasized-decelerate`;
  exit: `short4 (200ms)` + `emphasized-accelerate`.
- Page/shared-axis transition: `long1 (450ms)` + `emphasized`.

## Transition patterns
- **Container transform** — an element morphs into the surface it opens (card →
  detail page, FAB → sheet). The seam is the shared container; corners and size
  interpolate.
- **Shared axis** — related steps move together along X (forward/back), Y, or Z
  (zoom). Outgoing fades+shifts out; incoming fades+shifts in.
- **Fade through** — for unrelated content swaps: outgoing fades out (to 0) then
  incoming fades in, no spatial link.
- **Fade** — simple appear/dismiss of elements on top (dialogs, menus).

## Motion physics / springs (M3 Expressive)
M3 Expressive replaces *fixed easing + duration* with **spring-based physics**.
A spring feels alive because it doesn't stop dead at the target — it slightly
overshoots and settles. Springs are defined by three properties:
- **Stiffness** — how fast it resolves. Higher = quicker, more energetic.
- **Damping ratio** — how fast the bounce decays. `1` = critically damped (no
  bounce); `<1` = overshoot/oscillation; the lower, the bouncier.
- **Initial velocity** — starting speed (matters for gesture hand-off).

There are two **token families**, each in **fast / default / slow**:
- **Spatial springs** — for anything that *moves, resizes, reorients, or
  morphs* (position, size, shape). Configured with **overshoot/bounce** — this
  is the signature expressive feel. Use for FAB menu, button-group resize,
  shape morph, sheets, container transform, nav indicator.
- **Effects springs** — for **color and opacity**, where overshoot looks wrong.
  Damping ≈ 1, **no overshoot**. Use for fades, state-layer/color changes.

Pick speed by the element's size/importance: **fast** for small controls,
**default** for most components, **slow** for large surfaces.

Two **motion schemes**:
- **Expressive** (recommended default) — lower damping → noticeable bounce; feels
  energetic and alive.
- **Standard** — higher damping → subdued, minimal bounce; feels functional.

### Springs on the web — use CSS `linear()`
`cubic-bezier()` mathematically **cannot exceed 1**, so it can't overshoot — it
can't make a real spring. The modern CSS **`linear()`** easing function *can*
(values >1 = overshoot), so it reproduces M3 springs faithfully in pure CSS.
Ready-made spring tokens live in `m3-tokens.css`:
- `--md-sys-motion-spring-spatial-fast | -default | -slow` (with matching
  `*-duration` tokens) — bouncy, for spatial props.
- `--md-sys-motion-spring-spatial-standard` — calmer, minimal overshoot.
- `--md-sys-motion-spring-effects-*` (cubic-bezier, no overshoot) — for fades.

```css
/* spatial: a FAB menu opening, with overshoot */
.fab-action { transition: transform var(--md-sys-motion-spring-spatial-default-duration)
                          var(--md-sys-motion-spring-spatial-default); }
/* effects: a color/opacity change, no overshoot */
.chip { transition: background var(--md-sys-motion-spring-effects-default-duration)
                    var(--md-sys-motion-spring-effects-default); }
```
For complex gesture-driven springs, a JS lib (Motion One / Framer Motion
`type:"spring"`) or native Compose `MotionScheme` gives true physics; for
component transitions the `linear()` tokens are enough and dependency-free.

## Choreography (how multiple things move together)
Motion should read as one coordinated system, not independent twitches:
- **Stagger** entering elements by ~30–60ms so a list/grid cascades in instead
  of popping at once (see `.md-stagger` in `m3-components.css`).
- **Parent leads, children follow.** The container moves first; contents settle
  slightly after.
- **Asymmetry:** enter slow/decelerated (or springy), exit fast/accelerated.
- **Motion expresses hierarchy:** bigger, more important elements get more
  pronounced motion; minor ones are quick and quiet. Don't animate everything
  equally.

## Ready-to-use motion classes (`m3-components.css`)
`.md-enter` / `.md-stagger` (spring entrance + cascade), `.md-press` (spring
scale on press), `.md-lift` (hover rise), `.md-ripple` (touch ripple). Dialog
and FAB already spring/morph. All wrapped by a `prefers-reduced-motion` guard.

## Accessibility
Always honor reduced motion (the bundled CSS already includes this guard):
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important; transition-duration: 0.01ms !important;
  }
}
```
