---
version: "1.0"
name: TORRES. — Alpine Survey
description: >-
  Swisstopo and Zürich civic cartography for Swiss outdoor and data-driven
  tools. Cool mineral chalk and alpine slate neutrals, one Survey Cobalt accent,
  Schibsted Grotesk across headings and UI, IBM Plex Mono strictly for
  measurements and data, sharp 2px geometry, flat outdoor-legible surfaces.

colors:
  # Base values are the `light` theme. Every role also has `-dark`, `-hc-light`
  # and `-hc-dark` values; a theme swaps the whole set, never one token.
  primary: "#1545c2"
  accent: "{colors.primary}"
  on-accent: "#f5f6f2"
  link: "#1545c2"
  ink: "#13181c"
  ink-muted: "#525d66"
  canvas: "#f5f6f2"
  canvas-soft: "#e9ece5"
  surface-raised: "#ffffff"
  hairline: "#c6cdd1"
  border: "#6f7c85"
  selection: "#d4e2ff"
  chart-2: "#9c5c00"
  danger: "#fae2e1"
  danger-line: "#b52026"
  caution: "#f6ecc4"
  caution-line: "#7d5d00"

  # dark (alpine slate)
  accent-dark: "#6ea2ff"
  on-accent-dark: "#09111f"
  link-dark: "#6ea2ff"
  ink-dark: "#f0f3f0"
  ink-muted-dark: "#9eabb5"
  canvas-dark: "#101519"
  canvas-soft-dark: "#171f25"
  surface-raised-dark: "{colors.canvas-soft-dark}"
  hairline-dark: "#2a3640"
  border-dark: "#6c7d8a"
  selection-dark: "#1b3668"
  chart-2-dark: "#e8ad4a"
  danger-dark: "#471c20"
  danger-line-dark: "#f58a8e"
  caution-dark: "#362c11"
  caution-line-dark: "#e0bc55"

  # hc-light (WCAG AAA)
  accent-hc-light: "#0d2f8f"
  on-accent-hc-light: "#ffffff"
  link-hc-light: "#0d2f8f"
  ink-hc-light: "#0a0e12"
  ink-muted-hc-light: "#39434a"
  canvas-hc-light: "#ffffff"
  canvas-soft-hc-light: "#edf0eb"
  surface-raised-hc-light: "{colors.canvas-hc-light}"
  hairline-hc-light: "#65727b"
  border-hc-light: "#39434a"
  selection-hc-light: "#d4e2ff"
  chart-2-hc-light: "#734200"
  danger-hc-light: "#fae2e1"
  danger-line-hc-light: "#851218"
  caution-hc-light: "#f6ecc4"
  caution-line-hc-light: "#543e00"

  # hc-dark (WCAG AAA)
  accent-hc-dark: "#9cc0ff"
  on-accent-hc-dark: "#090d10"
  link-hc-dark: "#9cc0ff"
  ink-hc-dark: "#ffffff"
  ink-muted-hc-dark: "#c7d2da"
  canvas-hc-dark: "#090d10"
  canvas-soft-hc-dark: "#11181e"
  surface-raised-hc-dark: "{colors.canvas-soft-hc-dark}"
  hairline-hc-dark: "#7b8c99"
  border-hc-dark: "#a8b7c4"
  selection-hc-dark: "#1b3668"
  chart-2-hc-dark: "#f5c66c"
  danger-hc-dark: "#3b1317"
  danger-line-hc-dark: "#ffadb0"
  caution-hc-dark: "#2a210a"
  caution-line-hc-dark: "#f2cf68"

  # Terminal only (dark in every theme)
  terminal-ground: "#0e1317"
  terminal-bar: "#151c22"
  terminal-rule: "#2b3742"
  terminal-amber: "#f0be67"
  terminal-green: "#7fd4a8"
  terminal-blue: "#7fb2ff"

typography:
  hero:
    fontFamily: "'Schibsted Grotesk Variable', system-ui, sans-serif"
    fontSize: 6rem
    fontWeight: 700
    lineHeight: 0.94
    letterSpacing: -0.03em
  display:
    fontFamily: "'Schibsted Grotesk Variable', system-ui, sans-serif"
    fontSize: 3.5rem
    fontWeight: 700
    lineHeight: 1.06
    letterSpacing: -0.025em
  section:
    fontFamily: "'Schibsted Grotesk Variable', system-ui, sans-serif"
    fontSize: 1.75rem
    fontWeight: 650
    lineHeight: 1.2
    letterSpacing: -0.01em
  title:
    fontFamily: "'Schibsted Grotesk Variable', system-ui, sans-serif"
    fontSize: 1.375rem
    fontWeight: 600
    lineHeight: 1.25
  heading-sm:
    fontFamily: "'Schibsted Grotesk Variable', system-ui, sans-serif"
    fontSize: 1.125rem
    fontWeight: 600
    lineHeight: 1.3
  wordmark:
    fontFamily: "'Schibsted Grotesk Variable', system-ui, sans-serif"
    fontSize: 1.25rem
    fontWeight: 700
    lineHeight: 1
    letterSpacing: -0.015em
  body:
    fontFamily: "'Schibsted Grotesk Variable', system-ui, sans-serif"
    fontSize: 1.125rem
    fontWeight: 400
    lineHeight: 1.6
  excerpt:
    fontFamily: "'Schibsted Grotesk Variable', system-ui, sans-serif"
    fontSize: 1.0625rem
    fontWeight: 400
    lineHeight: 1.5
  button:
    fontFamily: "'Schibsted Grotesk Variable', system-ui, sans-serif"
    fontSize: 1rem
    fontWeight: 600
    lineHeight: 1.3
  meta:
    fontFamily: "'Schibsted Grotesk Variable', system-ui, sans-serif"
    fontSize: 1rem
    fontWeight: 400
    lineHeight: 1.6
  meta-small:
    fontFamily: "'Schibsted Grotesk Variable', system-ui, sans-serif"
    fontSize: 0.9375rem
    fontWeight: 400
    lineHeight: 1.45
  label:
    fontFamily: "'Schibsted Grotesk Variable', system-ui, sans-serif"
    fontSize: 0.8125rem
    fontWeight: 500
    lineHeight: 1.3
  data-mono:
    fontFamily: "'IBM Plex Mono', ui-monospace, monospace"
    fontSize: 0.875rem
    fontWeight: 500
    lineHeight: 1.35
  code:
    fontFamily: "'IBM Plex Mono', ui-monospace, monospace"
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
  sm: 2px
  md: 2px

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

# TORRES. — Alpine Survey

## Overview

Alpine Survey is the Swiss cartographic and civic utility system in the `TORRES.` collection, built for outdoor and data-driven tools (sitting alongside **Helvetia Rail**). It inherits every accessibility, motion, spacing, and theme-switching invariant from [`FOUNDATION.md`](../../FOUNDATION.md).

- **Cultural provenance:** Swiss Federal topographic maps (swisstopo), SBB wayfinding manuals, and Zürich rationalist graphic design.
- **Outdoor daylight first:** Cool mineral chalk ground, razor-sharp `2px` architectural geometry, and deep Survey Cobalt (`#1545c2`) that stays unmistakably separated from red hazard warnings (`#b52026`) even in bright sun on a phone screen.
- **Flat functional UI:** Keep app panels and reading grounds completely flat—the topographic map tiles already supply rich visual texture. Reserve subtle grid rules and `+` registration marks strictly for covers and slides.

## Colors

Four themes sharing the universal `TORRES.` token contract (`light`, `dark`, `hc-light`, `hc-dark`). Every pair passes WCAG AA in brand themes and WCAG AAA (`≥ 7:1` text) in high-contrast themes.

| Role | light | dark | hc-light | hc-dark | Use |
| --- | --- | --- | --- | --- | --- |
| `accent` (`primary`) | #1545c2 | #6ea2ff | #0d2f8f | #9cc0ff | Survey Cobalt: active routes, primary CTA, best day, focus ring, slash in wordmark |
| `on-accent` | #f5f6f2 | #09111f | #ffffff | #090d10 | Text and icons on `accent` fills |
| `link` | #1545c2 | #6ea2ff | #0d2f8f | #9cc0ff | Running-text links (always underlined; passes 7.2:1 in light) |
| `ink` | #13181c | #f0f3f0 | #0a0e12 | #ffffff | Primary text, headings, nav links |
| `ink-muted` | #525d66 | #9eabb5 | #39434a | #c7d2da | Secondary text, captions, map attributions |
| `canvas` | #f5f6f2 | #101519 | #ffffff | #090d10 | Mineral chalk (light) / Alpine slate (dark) page ground |
| `canvas-soft` | #e9ece5 | #171f25 | #edf0eb | #11181e | Panels, tags, code blocks, chart containers |
| `surface-raised` | #ffffff | #171f25 | #ffffff | #11181e | Floating map chips, popovers, dialogs |
| `hairline` | #c6cdd1 | #2a3640 | #65727b | #7b8c99 | Decorative 1px dividers, panel outlines |
| `border` | #6f7c85 | #6c7d8a | #39434a | #a8b7c4 | Interactive control edges, axis lines, front window outlines |
| `selection` | #d4e2ff | #1b3668 | #d4e2ff | #1b3668 | Text selection fill |
| `chart-2` | #9c5c00 | #e8ad4a | #734200 | #f5c66c | Contour Ochre: charts-only comparison series (colorblind-safe vs. cobalt) |
| `danger` | #fae2e1 | #471c20 | #fae2e1 | #3b1317 | Blocker/hazard warning background (closed passes, ice, storms) |
| `danger-line` | #b52026 | #f58a8e | #851218 | #ffadb0 | Danger left stripe, octagon icon, HC perimeter |
| `caution` | #f6ecc4 | #362c11 | #f6ecc4 | #2a210a | Caution warning background (wind, traffic, cold) |
| `caution-line` | #7d5d00 | #e0bc55 | #543e00 | #f2cf68 | Caution left stripe, triangle icon, HC perimeter |

- **Zero warm coffee/cream, zero orange accents:** Never drift toward terracotta, electric orange, or Tailwind indigo/purple.
- **Map route contrast:** Route lines draw in `accent` over a pale `canvas` halo so they read cleanly over swisstopo topography in both light and dark modes.

## Typography

Two self-hosted SIL OFL 1.1 font families (`latin` and `latin-ext` subsets included for German/French/Italian Swiss place names):

- **Schibsted Grotesk Variable** (`--font-display` and `--font-sans`, weights 400–900): Used for headings, wordmarks, body prose, **and all UI labels** (`Distance`, `Riding time`, `What to take`, `Rain radar`, pass names).
- **IBM Plex Mono** (`--font-mono`, weights 400, 500, 600): Used **strictly for measurements, numeric telemetry, timestamps, coordinates, and code** (`268 km`, `4h 35m`, `94%`, `2,429 m`, `08:30`, `47°22'N`). Never use monospace as a decorative costume for ordinary UI labels or headings.

## Layout

Follows the shared quarter-rem scale in `foundation/foundation.css`.

- Outdoor/touch-first apps (`dryline.ch`) set `--control-height: 3rem` (48px glove-friendly targets).
- Split-view apps pair a crisp `1px solid var(--hairline)` sidebar panel with a full-bleed map viewport and bottom-docked chart sharing a `3rem` Y-axis column.
- Reading pages stay in a `40rem` column with generous whitespace; never add decorative grid lines behind forms or reading prose.

## Elevation & Depth

Follows the 5-level elevation model in `FOUNDATION.md`.

- `elevation-2`: `0 8px 20px -12px rgb(19 24 28 / 0.28)` (light) / `0 8px 20px -12px rgb(0 0 0 / 0.65)` (dark).
- `elevation-3`: `0 22px 42px -14px rgb(19 24 28 / 0.38)` (light) / `0 22px 42px -14px rgb(0 0 0 / 0.85)` (dark).
- `backdrop`: `rgb(19 24 28 / 0.58)` (light) / `rgb(0 0 0 / 0.72)` (dark).
- Level 1 panels (`--canvas-soft`) may carry a crisp `1px solid var(--hairline)` frame when sitting directly beside interactive data or map controls.

## Shapes

- **Sharp architectural geometry:** `--radius: 2px` and `--radius-sm: 2px` everywhere (buttons, panels, inputs, warning banners, map chips, dialogs). No pills, no large soft `12px` cards, no gradients.
- **Wordmark:** Site name in uppercase Schibsted Grotesk 700, followed by a cobalt slash and short geographic/scope suffix: `DRYLINE / CH`, `TORRES / ZH`.
- **Marks (`assets/`):** A crisp `32×32` (`rx="2"`) dark-ink square containing the bold initial in `--canvas` and a small Survey Cobalt survey-benchmark square in the bottom-right corner.

## Components

- **Primary button:** Solid Survey Cobalt (`--accent`) fill with `--on-accent` text, `2px` corners, no shadow. Hover inverts to `--ink` fill with `--canvas` text.
- **Secondary button:** `--canvas` ground, `1px solid var(--border)`, `--ink` text, `2px` corners. Hover tints to `--canvas-soft`.
- **Day bar (`dryline.ch`):** 5-column strip with day names in sans and numeric dryness/temperature in `IBM Plex Mono` (`tabular-nums`). Selected/best day uses `--accent` fill.
- **Warnings (`danger` / `caution`):** Flat tinted banner with a crisp `4px` vertical left bar (`--danger-line` / `--caution-line`), filled octagon or triangle icon, and `--ink` text. Because corners are `2px`, the left bar sits straight and clean.
- **Charts:** Elevation profile in `--accent` (with subtle 10–12% area fill) paired with rain/comparison series in Contour Ochre (`--chart-2`, dashed). Axis ticks in `IBM Plex Mono`, place names in `Schibsted Grotesk`.

## Do's and Don'ts

**Do**

- Keep UI labels and pass names in `Schibsted Grotesk`; reserve `IBM Plex Mono` strictly for numeric measurements, times, coordinates, and code.
- Keep app panels and reading grounds flat so swisstopo map tiles carry the visual richness.
- Load `foundation/foundation.css` before `systems/alpine-survey/tokens.css`, and self-host all fonts from `fonts/`.
- Verify all four themes (`light`, `dark`, `hc-light`, `hc-dark`) whenever adding a surface.

**Don't**

- Don't use monospace as a "technical" label costume on headings, filter chips, or form field labels.
- Don't add background grids or paper textures behind forms, warnings, or maps.
- Don't introduce rounded pills, large radii (`> 4px`), orange accents, purple gradients, or shadows on buttons.
- Don't load Google Fonts or any third-party font CDN.
