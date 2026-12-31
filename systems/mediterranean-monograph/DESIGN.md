---
version: "1.0"
name: TORRES. — Mediterranean Monograph
description: >-
  Zürich precision meets Barcelona architectural print for fuet.ch, arc.fuet.ch,
  long-form writing, and presentations. Unbleached linen and Prussian Midnight
  neutrals, one Rioja Oxblood accent, Adobe Source Serif 4 / Source Sans 3 /
  Source Code Pro, double hairline rules, asymmetric marginalia, flat surfaces.

colors:
  # Base values are the `light` theme. Every role also has `-dark`, `-hc-light`
  # and `-hc-dark` values; a theme swaps the whole set, never one token.
  primary: "#8f1d38"
  accent: "{colors.primary}"
  on-accent: "#faf8f3"
  link: "#8f1d38"
  ink: "#141d2b"
  ink-muted: "#58606d"
  canvas: "#f4f1eb"
  canvas-soft: "#eae4da"
  surface-raised: "#faf8f3"
  hairline: "#cbc3b6"
  border: "#7d786f"
  selection: "#f3d7de"
  chart-2: "#225588"
  danger: "#fae0e0"
  danger-line: "#a81d1d"
  caution: "#f7ebbf"
  caution-line: "#7a5c00"

  # dark (Prussian Midnight)
  accent-dark: "#ee6b86"
  on-accent-dark: "#18090f"
  link-dark: "#ee6b86"
  ink-dark: "#f3f0ea"
  ink-muted-dark: "#a8b4c4"
  canvas-dark: "#0e1622"
  canvas-soft-dark: "#162233"
  surface-raised-dark: "{colors.canvas-soft-dark}"
  hairline-dark: "#293a52"
  border-dark: "#6f829c"
  selection-dark: "#591b2c"
  chart-2-dark: "#6eb5ea"
  danger-dark: "#471c24"
  danger-line-dark: "#f58a8a"
  caution-dark: "#352c14"
  caution-line-dark: "#dfbd5a"

  # hc-light (WCAG AAA)
  accent-hc-light: "#6e1128"
  on-accent-hc-light: "#ffffff"
  link-hc-light: "#6e1128"
  ink-hc-light: "#0b111a"
  ink-muted-hc-light: "#3d4550"
  canvas-hc-light: "#fcfbf8"
  canvas-soft-hc-light: "#ece6dc"
  surface-raised-hc-light: "#ffffff"
  hairline-hc-light: "#6e6a62"
  border-hc-light: "#47443f"
  selection-hc-light: "#f3d7de"
  chart-2-hc-light: "#163d66"
  danger-hc-light: "#fae0e0"
  danger-line-hc-light: "#7d1111"
  caution-hc-light: "#f7ebbf"
  caution-line-hc-light: "#523d00"

  # hc-dark (WCAG AAA)
  accent-hc-dark: "#ff99ae"
  on-accent-hc-dark: "#080d14"
  link-hc-dark: "#ff99ae"
  ink-hc-dark: "#ffffff"
  ink-muted-hc-dark: "#c6cfdc"
  canvas-hc-dark: "#080d14"
  canvas-soft-hc-dark: "#111a27"
  surface-raised-hc-dark: "{colors.canvas-soft-hc-dark}"
  hairline-hc-dark: "#73859e"
  border-hc-dark: "#a6b5ca"
  selection-hc-dark: "#591b2c"
  chart-2-hc-dark: "#96cdf5"
  danger-hc-dark: "#3b131b"
  danger-line-hc-dark: "#ffadad"
  caution-hc-dark: "#29200b"
  caution-line-hc-dark: "#f2cf68"

  # Terminal only (dark in every theme)
  terminal-ground: "#0c131e"
  terminal-bar: "#131d2d"
  terminal-rule: "#283850"
  terminal-amber: "#f0c26e"
  terminal-green: "#9ad1a3"
  terminal-blue: "#8bc2f0"

typography:
  hero:
    fontFamily: "'Source Serif 4 Variable', Georgia, serif"
    fontSize: 6rem
    fontWeight: 600
    lineHeight: 0.94
    letterSpacing: -0.02em
  display:
    fontFamily: "'Source Serif 4 Variable', Georgia, serif"
    fontSize: 3.5rem
    fontWeight: 600
    lineHeight: 1.06
    letterSpacing: -0.015em
  section:
    fontFamily: "'Source Serif 4 Variable', Georgia, serif"
    fontSize: 1.75rem
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.01em
  title:
    fontFamily: "'Source Serif 4 Variable', Georgia, serif"
    fontSize: 1.375rem
    fontWeight: 600
    lineHeight: 1.25
  heading-sm:
    fontFamily: "'Source Serif 4 Variable', Georgia, serif"
    fontSize: 1.125rem
    fontWeight: 600
    lineHeight: 1.3
  wordmark:
    fontFamily: "'Source Serif 4 Variable', Georgia, serif"
    fontSize: 1.3125rem
    fontWeight: 700
    lineHeight: 1
    letterSpacing: 0.05em
  body:
    fontFamily: "'Source Sans 3 Variable', system-ui, sans-serif"
    fontSize: 1.125rem
    fontWeight: 400
    lineHeight: 1.62
  excerpt:
    fontFamily: "'Source Sans 3 Variable', system-ui, sans-serif"
    fontSize: 1.0625rem
    fontWeight: 400
    lineHeight: 1.52
  button:
    fontFamily: "'Source Sans 3 Variable', system-ui, sans-serif"
    fontSize: 1rem
    fontWeight: 600
    lineHeight: 1.3
  meta:
    fontFamily: "'Source Sans 3 Variable', system-ui, sans-serif"
    fontSize: 1rem
    fontWeight: 400
    lineHeight: 1.55
  meta-small:
    fontFamily: "'Source Sans 3 Variable', system-ui, sans-serif"
    fontSize: 0.9375rem
    fontWeight: 400
    lineHeight: 1.45
  label:
    fontFamily: "'Source Sans 3 Variable', system-ui, sans-serif"
    fontSize: 0.8125rem
    fontWeight: 600
    lineHeight: 1.3
  code:
    fontFamily: "'Source Code Pro Variable', ui-monospace, monospace"
    fontSize: 0.88em
    fontWeight: 400
    lineHeight: 1.55

spacing:
  "1": 0.25rem
  "2": 0.5rem
  "3": 0.75rem
  "4": 1rem
  "5": 1.25rem
  "6": 1.5rem
  "8": 2rem
  "10": 2.5rem
  "12": 3rem
  "16": 4rem
  panel-y: 1.1rem
  panel-x: 1.4rem
  code-inline-y: 0.1em
  code-inline-x: 0.3em

rounded:
  sm: 2px
  md: 3px

components:
  wordmark:
    textColor: "{colors.ink}"
    typography: "{typography.wordmark}"
  link:
    textColor: "{colors.link}"
  button-primary:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.on-accent}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 0.75rem 1.25rem
  button-primary-hover:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.canvas}"
  button-secondary:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    height: 2.75rem
  panel-quote:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: 0px
    padding: 1.1rem 1.4rem
  panel-code:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.code}"
    rounded: "{rounded.md}"
    padding: 1rem 1.25rem
  warning-danger:
    backgroundColor: "{colors.danger}"
    textColor: "{colors.ink}"
    typography: "{typography.meta-small}"
    rounded: "{rounded.md}"
  warning-caution:
    backgroundColor: "{colors.caution}"
    textColor: "{colors.ink}"
    typography: "{typography.meta-small}"
    rounded: "{rounded.md}"
  dialog:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: "{spacing.6}"
---

# TORRES. — Mediterranean Monograph

## Overview

Mediterranean Monograph is the editorial and publishing system in the `TORRES.` collection, built for **`fuet.ch`**, **`arc.fuet.ch`**, long-form technical essays, architecture guides, and talks. It inherits every accessibility, motion, spacing, and theme-switching invariant from [`FOUNDATION.md`](../../FOUNDATION.md).

- **Cultural provenance:** European architectural monographs and bilingual periodicals—Lars Müller Publishers (Zürich) meets Actar (Barcelona).
- **Editorial texture without noise:** Grounds stay flat and calm (unbleached archival linen in light, Prussian Midnight in dark). Tactile print character comes from typography, double hairline rules (`3px double`), framed plates, and real side marginalia—never fake paper-grain filters.
- **Anti-monoculture guardrail:** Keep ink in **Prussian blue-ink** (`#141d2b` / `#0e1622`) and accents in **Rioja Oxblood** (`#8f1d38` / `#ee6b86`). Never substitute orange/terracotta or warm espresso charcoal.

## Colors

Four themes sharing the universal `TORRES.` token contract (`light`, `dark`, `hc-light`, `hc-dark`). Every pair passes WCAG AA in brand themes and WCAG AAA (`≥ 7:1` text) in high-contrast themes.

| Role | light | dark | hc-light | hc-dark | Use |
| --- | --- | --- | --- | --- | --- |
| `accent` (`primary`) | #8f1d38 | #ee6b86 | #6e1128 | #ff99ae | Rioja Oxblood / Rose-Carmine: primary CTA, italic wordmark suffix, marginalia index, key slide numeral |
| `on-accent` | #faf8f3 | #18090f | #ffffff | #080d14 | Text and icons on `accent` fills |
| `link` | #8f1d38 | #ee6b86 | #6e1128 | #ff99ae | Running-text links (always underlined; passes 7.7:1 in light) |
| `ink` | #141d2b | #f3f0ea | #0b111a | #ffffff | Prussian Ink (light) / Bone (dark) for body text and headings |
| `ink-muted` | #58606d | #a8b4c4 | #3d4550 | #c6cfdc | Bylines, marginalia body, captions, table headers |
| `canvas` | #f4f1eb | #0e1622 | #fcfbf8 | #080d14 | Unbleached linen (light) / Prussian Midnight (dark) page ground |
| `canvas-soft` | #eae4da | #162233 | #ece6dc | #111a27 | Quote plates, code blocks, inline code |
| `surface-raised` | #faf8f3 | #162233 | #ffffff | #111a27 | Floating popovers, menus, dialogs |
| `hairline` | #cbc3b6 | #293a52 | #6e6a62 | #73859e | 1px rules, table dividers, marginalia divider |
| `border` | #7d786f | #6f829c | #47443f | #a6b5ca | Control edges, framed plates, double rules |
| `selection` | #f3d7de | #591b2c | #f3d7de | #591b2c | Text selection fill |
| `chart-2` | #225588 | #6eb5ea | #163d66 | #96cdf5 | Maritime Blue: charts-only comparison series paired with Oxblood |
| `danger` | #fae0e0 | #471c24 | #fae0e0 | #3b131b | Danger warning background (always icon + stripe distinct from Oxblood) |
| `danger-line` | #a81d1d | #f58a8a | #7d1111 | #ffadad | Danger left stripe, octagon icon, HC perimeter |
| `caution` | #f7ebbf | #352c14 | #f7ebbf | #29200b | Caution warning background |
| `caution-line` | #7a5c00 | #dfbd5a | #523d00 | #f2cf68 | Caution left stripe, triangle icon, HC perimeter |

## Typography

Three self-hosted SIL OFL 1.1 variable fonts from Adobe's matched Source superfamily (`latin` and `latin-ext` subsets included for German/Spanish/Catalan):

- **Source Serif 4 Variable** (`--font-display`, weights 200–900, normal + italic): Headings, display titles, wordmarks, italic pull quotes, marginalia `№` index labels, and hero slide numerals.
- **Source Sans 3 Variable** (`--font-sans`, weights 200–900, normal + italic): Long-form body prose, navigation, tables, bylines, buttons, and UI controls.
- **Source Code Pro Variable** (`--font-mono`, weights 200–900): Code blocks, inline code, SQL/CLI snippets, and tabular data columns.

- **No eyebrow or kicker above headings:** Articles open directly with the `Source Serif 4` `h1`, followed by the byline (`Author · Date · Reading time`) neatly underneath.

## Layout

Follows the shared quarter-rem scale in `foundation/foundation.css`.

- **Asymmetric marginalia layout (desktop):** A `40rem` primary reading column paired with a `10.5rem` (`168px`) right marginalia rail separated by a `1px solid var(--hairline)` left rule—carrying numbered corpus notes (`№ 01`, `№ 02`, `№ 03`), bilingual DE/EN notes, and citations. Collapses cleanly below the article on narrow screens.
- **Header & Slide framing:** Mastheads and presentation slides carry a signature `3px double var(--ink)` book rule (`4px double` on slides).

## Elevation & Depth

Follows the 5-level elevation model in `FOUNDATION.md`.

- `elevation-2`: `0 8px 20px -12px rgb(20 29 43 / 0.28)` (light) / `0 8px 20px -12px rgb(0 0 0 / 0.65)` (dark).
- `elevation-3`: `0 22px 42px -14px rgb(20 29 43 / 0.38)` (light) / `0 22px 42px -14px rgb(0 0 0 / 0.85)` (dark).
- `backdrop`: `rgb(20 29 43 / 0.6)` (light) / `rgb(0 0 0 / 0.72)` (dark).

## Shapes

- **Print-plate geometry:** `0px` sharp corners on quote plates, presentation slides, framed architectural diagrams, and tables; restrained `3px` (`--radius`) on buttons and dialogs, `2px` (`--radius-sm`) on compact inputs and inline code. No pills, no large soft corners.
- **Wordmark:** Uppercase `Source Serif 4` 700 (`letter-spacing: 0.05em`) paired with an italic Oxblood editorial suffix: `FUET ed.`, `ARC ed.`, `TORRES №`.
- **Marks (`assets/`):** A sharp `32×32` (`rx="0"`) `2px`-framed Prussian ink square enclosing the initial and a crisp `2.5px` Rioja Oxblood baseline rule at the bottom.

## Components

- **Quote plate (`.monograph-quote`):** `0px` corners, `--canvas-soft` fill, `1px solid var(--ink)` top rule, `1px solid var(--hairline)` bottom rule, set in italic `Source Serif 4`.
- **Marginalia rail (`.monograph-aside`):** Right-hand companion column with `1px solid var(--hairline)` left rule and italic Oxblood `№ 01 · Label` headers.
- **Data tables:** Full-width with `1px solid var(--border)` header rule, `1px solid var(--hairline)` row dividers, right-aligned `Source Code Pro` numeric columns (`tabular-nums`), and optional highlighted row in `--link`.
- **Primary & Secondary buttons:** `3px` corners; primary uses Rioja Oxblood (`--accent`) fill with `--on-accent` text, inverting to Prussian Ink on hover.

## Do's and Don'ts

**Do**

- Use Prussian Midnight (`#0e1622`) for dark mode—never generic brown/charcoal or pure `#000000`.
- Keep articles opening directly with the `Source Serif 4` title and place author/date metadata underneath or in the marginalia rail.
- Use `Source Serif 4`, `Source Sans 3`, and `Source Code Pro` together as one cohesive self-hosted superfamily.
- Keep editorial grounds flat; let rules, plates, typography, and marginalia create visual richness.

**Don't**

- Don't replace `Source Serif 4` with overused AI serifs (`Instrument Serif`, `Fraunces`, `Playfair Display`) or add `IBM Plex`.
- Don't introduce terracotta, orange, or warm brown dark surfaces.
- Don't put eyebrow kickers above headings or noisy grain overlays behind reading text.
- Don't round architectural plates, slides, or quote panels.
