---
version: "1.0"
name: TORRES. — Helvetia Rail
description: >-
  Swiss Federal Railway (SBB CFF FFS) wayfinding and Josef Müller-Brockmann
  rationalist typography for transit, routing, and civic utility apps. Cool
  enamel white and station carbon neutrals, SBB Signal Red accent paired with
  InterRegio Blue secondary data series, Archivo across headings and UI, Chivo
  Mono strictly for timetables and measurements, strict 0px geometry.

colors:
  # Base values are the `light` theme. Every role also has `-dark`, `-hc-light`
  # and `-hc-dark` values; a theme swaps the whole set, never one token.
  primary: "#a60d18"
  accent: "{colors.primary}"
  on-accent: "#ffffff"
  link: "#a60d18"
  ink: "#111417"
  ink-muted: "#525a62"
  canvas: "#f7f8f8"
  canvas-soft: "#e9ecef"
  surface-raised: "#ffffff"
  hairline: "#cfd6dc"
  border: "#68737d"
  selection: "#fad4d7"
  chart-2: "#1b4b9c"
  danger: "#fce5e6"
  danger-line: "#870a14"
  caution: "#f6ecd0"
  caution-line: "#785800"

  # dark (station carbon)
  accent-dark: "#ff736e"
  on-accent-dark: "#14080a"
  link-dark: "#ff736e"
  ink-dark: "#f5f7f8"
  ink-muted-dark: "#9fa8b2"
  canvas-dark: "#111417"
  canvas-soft-dark: "#1a1f24"
  surface-raised-dark: "{colors.canvas-soft-dark}"
  hairline-dark: "#2a323b"
  border-dark: "#687584"
  selection-dark: "#57181f"
  chart-2-dark: "#7ab2ff"
  danger-dark: "#3e1519"
  danger-line-dark: "#ff858d"
  caution-dark: "#33290e"
  caution-line-dark: "#e6c052"

  # hc-light (WCAG AAA)
  accent-hc-light: "#9e0b16"
  on-accent-hc-light: "#ffffff"
  link-hc-light: "#9e0b16"
  ink-hc-light: "#090b0d"
  ink-muted-hc-light: "#3a4148"
  canvas-hc-light: "#ffffff"
  canvas-soft-hc-light: "#edf0f2"
  surface-raised-hc-light: "{colors.canvas-hc-light}"
  hairline-hc-light: "#68737d"
  border-hc-light: "#3a4148"
  selection-hc-light: "#fad4d7"
  chart-2-hc-light: "#10367a"
  danger-hc-light: "#fce5e6"
  danger-line-hc-light: "#820812"
  caution-hc-light: "#f6ecd0"
  caution-line-hc-light: "#543c00"

  # hc-dark (WCAG AAA)
  accent-hc-dark: "#ff9c98"
  on-accent-hc-dark: "#090b0d"
  link-hc-dark: "#ff9c98"
  ink-hc-dark: "#ffffff"
  ink-muted-hc-dark: "#ccd3da"
  canvas-hc-dark: "#090b0d"
  canvas-soft-hc-dark: "#12161a"
  surface-raised-hc-dark: "{colors.canvas-soft-hc-dark}"
  hairline-hc-dark: "#7b8794"
  border-hc-dark: "#aab5c0"
  selection-hc-dark: "#631821"
  chart-2-hc-dark: "#9cc6ff"
  danger-hc-dark: "#381014"
  danger-line-hc-dark: "#ffadb3"
  caution-hc-dark: "#2b2209"
  caution-line-hc-dark: "#f2cf68"

  # Terminal only (dark in every theme)
  terminal-ground: "#0e1114"
  terminal-bar: "#161b20"
  terminal-rule: "#2a323b"
  terminal-amber: "#f0be67"
  terminal-green: "#7fd4a8"
  terminal-blue: "#7fb2ff"

typography:
  hero:
    fontFamily: "'Archivo Variable', system-ui, sans-serif"
    fontSize: 6rem
    fontWeight: 700
    lineHeight: 0.94
    letterSpacing: -0.03em
  display:
    fontFamily: "'Archivo Variable', system-ui, sans-serif"
    fontSize: 3.5rem
    fontWeight: 700
    lineHeight: 1.06
    letterSpacing: -0.025em
  section:
    fontFamily: "'Archivo Variable', system-ui, sans-serif"
    fontSize: 1.75rem
    fontWeight: 700
    lineHeight: 1.18
    letterSpacing: -0.015em
  title:
    fontFamily: "'Archivo Variable', system-ui, sans-serif"
    fontSize: 1.375rem
    fontWeight: 700
    lineHeight: 1.22
  heading-sm:
    fontFamily: "'Archivo Variable', system-ui, sans-serif"
    fontSize: 1.125rem
    fontWeight: 600
    lineHeight: 1.3
  wordmark:
    fontFamily: "'Archivo Variable', system-ui, sans-serif"
    fontSize: 1.25rem
    fontWeight: 700
    lineHeight: 1
    letterSpacing: 0.03em
  body:
    fontFamily: "'Archivo Variable', system-ui, sans-serif"
    fontSize: 1.125rem
    fontWeight: 400
    lineHeight: 1.6
  excerpt:
    fontFamily: "'Archivo Variable', system-ui, sans-serif"
    fontSize: 1.0625rem
    fontWeight: 400
    lineHeight: 1.5
  button:
    fontFamily: "'Archivo Variable', system-ui, sans-serif"
    fontSize: 1rem
    fontWeight: 600
    lineHeight: 1.3
  meta:
    fontFamily: "'Archivo Variable', system-ui, sans-serif"
    fontSize: 1rem
    fontWeight: 400
    lineHeight: 1.6
  meta-small:
    fontFamily: "'Archivo Variable', system-ui, sans-serif"
    fontSize: 0.9375rem
    fontWeight: 400
    lineHeight: 1.45
  label:
    fontFamily: "'Archivo Variable', system-ui, sans-serif"
    fontSize: 0.8125rem
    fontWeight: 500
    lineHeight: 1.3
  data-mono:
    fontFamily: "'Chivo Mono', ui-monospace, monospace"
    fontSize: 0.875rem
    fontWeight: 500
    lineHeight: 1.35
  code:
    fontFamily: "'Chivo Mono', ui-monospace, monospace"
    fontSize: 0.9em
    fontWeight: 400
    lineHeight: 1.5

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
  sm: 0px
  md: 0px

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
  panel-quote:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: 1.1rem 1.4rem
  panel-code:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.code}"
    rounded: "{rounded.md}"
    padding: 1rem 1.25rem
  dialog:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: "{spacing.6}"
---

# TORRES. — Helvetia Rail

## Overview

Helvetia Rail is the Swiss transit and timetable system in the `TORRES.` collection, sitting alongside **Alpine Survey** for routing, mapping, and civic utility tools (such as testing an alternative Swiss-red visual direction on **`dryline.ch`**). It inherits every accessibility, motion, spacing, and theme-switching invariant from [`FOUNDATION.md`](../../FOUNDATION.md).

- **Cultural provenance:** Swiss Federal Railway (SBB CFF FFS) platform signage, Josef Müller-Brockmann's International Typographic Style, and Hans Hilfiker's station clock discipline.
- **Signal Red × InterRegio Blue data pairing:** Active routes, elevation lines, and primary actions use SBB Signal Crimson (`#a60d18` light / `#ff736e` dark), tuned to stay legible over swisstopo lakes, forests, dark roads, and rain radar overlays (`> 4.5:1` light surfaces, `> 4.0:1` dark roads, `> 3.0:1` over radar). This frees InterRegio Blue (`#1b4b9c` light / `#7ab2ff` dark) as `--chart-2` so rain bars and precipitation radar read naturally as water while keeping strong color-vision separation (`ΔE ≥ 60.4` in brand themes, `≥ 42.0` in HC).
- **Strict zero-radius geometry:** Every control, card, table edge, warning strip, and dialog uses `0px` corners, with flat enamel surfaces and crisp structural rules.

## Colors

Four themes sharing the universal `TORRES.` token contract (`light`, `dark`, `hc-light`, `hc-dark`). Every pair passes WCAG AA in brand themes (including Protanopia `≥ 5.0:1` on `accent`) and WCAG AAA (`≥ 7:1` text) in high-contrast themes.

| Role | light | dark | hc-light | hc-dark | Use |
| --- | --- | --- | --- | --- | --- |
| `accent` (`primary`) | #a60d18 | #ff736e | #9e0b16 | #ff9c98 | SBB Signal Crimson: active routes, elevation profile, selected day, primary CTA, focus ring, top signal bar |
| `on-accent` | #ffffff | #14080a | #ffffff | #090b0d | Text and icons on `accent` fills |
| `link` | #a60d18 | #ff736e | #9e0b16 | #ff9c98 | Running-text links (always underlined; passes 7.3:1 in light and 7.0:1 in dark) |
| `ink` | #111417 | #f5f7f8 | #090b0d | #ffffff | Station carbon (light) / Enamel white (dark) primary text and headings |
| `ink-muted` | #525a62 | #9fa8b2 | #3a4148 | #ccd3da | Secondary text, captions, map attributions |
| `canvas` | #f7f8f8 | #111417 | #ffffff | #090b0d | Enamel white (light) / Station carbon (dark) page ground |
| `canvas-soft` | #e9ecef | #1a1f24 | #edf0f2 | #12161a | Panels, filter bars, tags, code blocks, chart containers |
| `surface-raised` | #ffffff | #1a1f24 | #ffffff | #12161a | Floating map controls, popovers, dialogs |
| `hairline` | #cfd6dc | #2a323b | #68737d | #7b8794 | Decorative 1px dividers, table row rules |
| `border` | #68737d | #687584 | #3a4148 | #aab5c0 | Interactive control edges, axis lines, structural panel seams |
| `selection` | #fad4d7 | #57181f | #fad4d7 | #631821 | Text selection fill |
| `chart-2` | #1b4b9c | #7ab2ff | #10367a | #9cc6ff | InterRegio Blue: precipitation bars, rain radar, comparison series (Machado `ΔE ≥ 42.0` across P/D/T) |
| `danger` | #fce5e6 | #3e1519 | #fce5e6 | #381014 | Blocker/hazard warning background (closed passes, storms) |
| `danger-line` | #870a14 | #ff858d | #820812 | #ffadb3 | Danger left stripe, filled octagon icon, HC perimeter |
| `caution` | #f6ecd0 | #33290e | #f6ecd0 | #2b2209 | Caution warning background (cold passes, wind, traffic) |
| `caution-line` | #785800 | #e6c052 | #543c00 | #f2cf68 | Caution left stripe, triangle icon, HC perimeter |

- **Separating Signal Red accent from Danger warnings:** Because `--accent` and `--danger-line` share the red hue family, never rely on color alone. Interactive controls are solid-filled (`--accent` + `--on-accent`) or bordered (`1px solid var(--border)`), whereas danger warnings are always non-interactive tinted panels (`--danger`) anchored by a filled octagon icon and a `4px` vertical `--danger-line` left stripe.
- **No warm cream, no orange drift:** Keep neutrals strictly cool enamel/carbon (`#f7f8f8` / `#111417`) and keep red disciplined (`#a60d18` light / `#ff736e` dark), never vermilion, terracotta, or orange.

## Typography

Two self-hosted SIL OFL 1.1 font families (`latin` and `latin-ext` subsets included for German/French/Italian/Romansh Swiss place names):

- **Archivo Variable** (`--font-display` and `--font-sans`, weights 100–900, normal + italic): Grotesque rooted in mid-century European signage, used for headings, wordmarks, body prose, **and all UI labels** (`Best start`, `Riding`, `Distance`, `Take with you`, pass names).
- **Chivo Mono** (`--font-mono`, weights 400, 500, 600): Used **strictly for numeric telemetry, timetables, elevations, distances, timestamps, coordinates, and code** (`08:30`, `2224 m`, `218 km`, `0–0.8 mm/h`, `14 / 32 km/h`). Never use monospace as a decorative label costume on ordinary headings or UI buttons.

## Layout

Follows the shared quarter-rem scale in `foundation/foundation.css`.

- Outdoor/touch-first apps (`dryline.ch`) set `--control-height: 3rem` (48px glove-friendly targets).
- An optional `4px` full-width `--accent` signal bar may sit flush at the top edge of the app header to establish the Swiss railway masthead without adding vertical clutter.
- Split-view apps pair a crisp `1px solid var(--border)` sidebar seam with a full-bleed map viewport and bottom-docked chart sharing a `3rem` Y-axis column.
- Reading pages stay in a `40rem` column with generous whitespace and flat grounds.

## Elevation & Depth

Follows the 5-level elevation model in `FOUNDATION.md`.

- `elevation-2`: `0 8px 20px -12px rgb(17 20 23 / 0.28)` (light) / `0 8px 20px -12px rgb(0 0 0 / 0.65)` (dark).
- `elevation-3`: `0 22px 42px -14px rgb(17 20 23 / 0.38)` (light) / `0 22px 42px -14px rgb(0 0 0 / 0.85)` (dark).
- `backdrop`: `rgb(17 20 23 / 0.58)` (light) / `rgb(0 0 0 / 0.72)` (dark).
- Level 1 panels (`--canvas-soft`) use flat color and optional `1px solid var(--hairline)` borders—never drop shadows on cards, buttons, or list items.

## Shapes

- **Strict `0px` corners:** `--radius: 0px` and `--radius-sm: 0px` everywhere (buttons, panels, inputs, warning banners, map controls, dialogs). No pills, no soft rounding, no gradients.
- **Wordmark:** Site name in uppercase `Archivo Variable` 700 (`0.03em` tracking) with a Signal Red full stop (`DRYLINE.`, `TORRES.`)—optionally paired with a muted plain-text subtitle.
- **Marks (`assets/`):** A sharp `32×32` (`rx="0"`) station-carbon square containing the bold initial in enamel white and a Signal Crimson (`#a60d18`) signal bar in the bottom-right corner and top strip.

## Components

- **Primary button:** Solid SBB Signal Red (`--accent`) fill with `--on-accent` text, `0px` corners, no shadow. Hover inverts to `--ink` fill with `--canvas` text.
- **Secondary button:** `--canvas` ground, `1px solid var(--border)`, `--ink` text, `0px` corners. Hover tints to `--canvas-soft`; active toggle inverts to `--ink` / `--canvas`.
- **Day bar (`dryline.ch`):** 5-column strip with day labels and conditions in `Archivo` and selected/best day filled solid in `--accent` with `--on-accent` text.
- **Warnings (`danger` / `caution`):** Flat tinted banner with a crisp `4px` vertical left bar (`--danger-line` / `--caution-line`), filled octagon (`danger`) or triangle (`caution`) icon, and `--ink` text.
- **Charts:** Elevation profile in `--accent` (with subtle 10–12% area fill) paired with rain/precipitation bars in InterRegio Blue (`--chart-2`, solid for certain rain, 30% tinted with `2px` top cap for uncertain range, dotted baseline for chance). Axis ticks and numbers in `Chivo Mono`, labels in `Archivo`.

## Do's and Don'ts

**Do**

- Keep UI labels, navigation, and place names in `Archivo Variable`; reserve `Chivo Mono` strictly for numeric measurements, times, coordinates, and code.
- Use InterRegio Blue (`--chart-2`) for rain bars, radar overlays, and comparison series so it pairs cleanly with Signal Red routes and passes Protanopia/Deuteranopia/Tritanopia checks.
- Keep danger banners strictly non-interactive with their octagon icon and `4px` left stripe so they never read as red buttons.
- Load `foundation/foundation.css` before `systems/helvetia-rail/tokens.css`, and self-host all fonts from `fonts/`.

**Don't**

- Don't add border-radius (`> 0px`), pills, gradients, glassmorphism, or button shadows.
- Don't drift the red toward warm orange/terracotta or warm up the cool enamel/carbon grounds into beige/cream.
- Don't use monospace as a decorative costume on headings, section labels, or buttons.
- Don't load Google Fonts or any third-party font CDN.
