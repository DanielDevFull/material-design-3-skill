# M3 Typography

15 roles across 5 categories × 3 sizes. Default typeface is **Roboto** (brand =
Roboto Flex / Roboto for display·headline·title; plain = Roboto for body·label).

## Type scale (exact values — sp == px at 1×)

| Role | Weight | Size | Line height | Tracking |
|---|---|---|---|---|
| Display Large | 400 | 57 | 64 | -0.25 |
| Display Medium | 400 | 45 | 52 | 0 |
| Display Small | 400 | 36 | 44 | 0 |
| Headline Large | 400 | 32 | 40 | 0 |
| Headline Medium | 400 | 28 | 36 | 0 |
| Headline Small | 400 | 24 | 32 | 0 |
| Title Large | 400 | 22 | 28 | 0 |
| Title Medium | 500 | 16 | 24 | 0.15 |
| Title Small | 500 | 14 | 20 | 0.1 |
| Body Large | 400 | 16 | 24 | 0.5 |
| Body Medium | 400 | 14 | 20 | 0.25 |
| Body Small | 400 | 12 | 16 | 0.4 |
| Label Large | 500 | 14 | 20 | 0.1 |
| Label Medium | 500 | 12 | 16 | 0.5 |
| Label Small | 500 | 11 | 16 | 0.5 |

Tracking (letter-spacing) is in px; the CSS tokens convert to rem.
Note: **body** roles use *positive* tracking (0.25–0.5px) — this is deliberate
and improves legibility at small sizes. Don't zero it out.

## Which role for what

- **Display** — large, short, expressive hero text. Marketing splashes, big
  numbers/metrics. Rare in dense UI.
- **Headline** — high-emphasis section headers, short and important.
- **Title** — medium-emphasis: app bar title (Title Large), card titles,
  dialog headlines use Headline Small, list/section subheads (Title Small/Medium).
- **Body** — running text, paragraphs, list supporting text. Body Large is the
  default reading size.
- **Label** — UI component text that must stay compact: **button labels =
  Label Large**, chips = Label Large, nav labels = Label Medium, tab labels =
  Title Small, badges/overlines = Label Small.

## Rules of thumb
- Buttons, chips, tabs, nav items use **Label/Title** roles (500 weight), never Body.
- Don't invent in-between sizes. Snap to a role; if you need contrast, jump a role.
- Keep weight tied to the role (most are 400; titles/labels are 500). M3
  Expressive adds optional **emphasized** variants (heavier weight, e.g. 700,
  for moments of emphasis) — use sparingly for hero headlines/CTAs.
- Loading Roboto on the web: include
  `@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700&display=swap');`
  and the Material Symbols font for icons.

## Apply via tokens
Use the `.md-<role>` utility classes from `m3-tokens.css`
(`.md-headline-small`, `.md-body-medium`, `.md-label-large`, …) or reference the
`--md-sys-typescale-*` custom properties directly in component CSS.
