---
version: "1.0"
name: TORRES. — Lab Instrument
description: >-
  Post-Brauncore technical workstation design language for torres.swiss
  (TORRES OS) and developer/instrument showcases. Anodized putty chassis with
  crisp readout plates in light, gunmetal-pine in dark, Signal Viridian accent,
  Airbus cockpit B612 and B612 Mono typography, 4px machined geometry, subtle
  desktop grid, and hatched active window title bars.

colors:
  # Base values are the `light` theme. Every role also has `-dark`, `-hc-light`
  # and `-hc-dark` values; a theme swaps the whole set, never one token.
  primary: "#0b6e55"
  accent: "{colors.primary}"
  on-accent: "#f8faf6"
  link: "#0b6e55"
  ink: "#141a17"
  ink-muted: "#4f5c55"
  canvas: "#ecefe9"
  canvas-soft: "#f8faf6"
  surface-raised: "#f8faf6"
  hairline: "#c0cac3"
  border: "#687870"
  selection: "#c9efe3"
  chart-2: "#8f5b00"
  danger: "#f8dedc"
  danger-line: "#b0241d"
  caution: "#f5e9be"
  caution-line: "#7a5e00"

  # dark (gunmetal pine)
  accent-dark: "#2fd1a3"
  on-accent-dark: "#081511"
  link-dark: "#2fd1a3"
  ink-dark: "#edf2ee"
  ink-muted-dark: "#9fb0a7"
  canvas-dark: "#0f1513"
  canvas-soft-dark: "#17211e"
  surface-raised-dark: "{colors.canvas-soft-dark}"
  hairline-dark: "#293832"
  border-dark: "#657d73"
  selection-dark: "#134a3b"
  chart-2-dark: "#e8a84a"
  danger-dark: "#471e1e"
  danger-line-dark: "#f28880"
  caution-dark: "#342c12"
  caution-line-dark: "#dfbe54"

  # hc-light (WCAG AAA)
  accent-hc-light: "#064f3d"
  on-accent-hc-light: "#ffffff"
  link-hc-light: "#064f3d"
  ink-hc-light: "#0a0e0c"
  ink-muted-hc-light: "#35423c"
  canvas-hc-light: "#f4f7f2"
  canvas-soft-hc-light: "#ffffff"
  surface-raised-hc-light: "#ffffff"
  hairline-hc-light: "#5c6b63"
  border-hc-light: "#35423c"
  selection-hc-light: "#c9efe3"
  chart-2-hc-light: "#6b3d00"
  danger-hc-light: "#f8dedc"
  danger-line-hc-light: "#801510"
  caution-hc-light: "#f5e9be"
  caution-line-hc-light: "#523e00"

  # hc-dark (WCAG AAA)
  accent-hc-dark: "#69f0c8"
  on-accent-hc-dark: "#080c0b"
  link-hc-dark: "#69f0c8"
  ink-hc-dark: "#ffffff"
  ink-muted-hc-dark: "#c2d1c9"
  canvas-hc-dark: "#080c0b"
  canvas-soft-hc-dark: "#111816"
  surface-raised-hc-dark: "{colors.canvas-soft-hc-dark}"
  hairline-hc-dark: "#6e857b"
  border-hc-dark: "#9eb5ab"
  selection-hc-dark: "#134a3b"
  chart-2-hc-dark: "#f5c469"
  danger-hc-dark: "#3b1313"
  danger-line-hc-dark: "#ffaea8"
  caution-hc-dark: "#29200a"
  caution-line-hc-dark: "#f2cf68"

  # Terminal only (dark in every theme)
  terminal-ground: "#0b110f"
  terminal-bar: "#131c19"
  terminal-rule: "#263831"
  terminal-amber: "#eec46c"
  terminal-green: "#52dfa9"
  terminal-blue: "#7eb8f0"

typography:
  hero:
    fontFamily: "'B612', system-ui, sans-serif"
    fontSize: 5.5rem
    fontWeight: 700
    lineHeight: 0.96
    letterSpacing: -0.025em
  display:
    fontFamily: "'B612', system-ui, sans-serif"
    fontSize: 3.25rem
    fontWeight: 700
    lineHeight: 1.08
    letterSpacing: -0.02em
  section:
    fontFamily: "'B612', system-ui, sans-serif"
    fontSize: 1.625rem
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.015em
  title:
    fontFamily: "'B612', system-ui, sans-serif"
    fontSize: 1.3125rem
    fontWeight: 700
    lineHeight: 1.25
  heading-sm:
    fontFamily: "'B612', system-ui, sans-serif"
    fontSize: 1.0625rem
    fontWeight: 700
    lineHeight: 1.3
  wordmark:
    fontFamily: "'B612 Mono', ui-monospace, monospace"
    fontSize: 1.0625rem
    fontWeight: 700
    lineHeight: 1
    letterSpacing: 0.02em
  body:
    fontFamily: "'B612', system-ui, sans-serif"
    fontSize: 1.0625rem
    fontWeight: 400
    lineHeight: 1.62
  excerpt:
    fontFamily: "'B612', system-ui, sans-serif"
    fontSize: 1rem
    fontWeight: 400
    lineHeight: 1.52
  button:
    fontFamily: "'B612', system-ui, sans-serif"
    fontSize: 0.9375rem
    fontWeight: 700
    lineHeight: 1.3
  meta:
    fontFamily: "'B612', system-ui, sans-serif"
    fontSize: 0.9375rem
    fontWeight: 400
    lineHeight: 1.55
  meta-small:
    fontFamily: "'B612', system-ui, sans-serif"
    fontSize: 0.875rem
    fontWeight: 400
    lineHeight: 1.45
  label:
    fontFamily: "'B612', system-ui, sans-serif"
    fontSize: 0.8125rem
    fontWeight: 700
    lineHeight: 1.3
  label-mono:
    fontFamily: "'B612 Mono', ui-monospace, monospace"
    fontSize: 0.75rem
    fontWeight: 400
    lineHeight: 1.3
  code:
    fontFamily: "'B612 Mono', ui-monospace, monospace"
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
  sm: 3px
  md: 4px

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
  window:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: "{spacing.6}"
  window-bar:
    textColor: "{colors.ink-muted}"
    typography: "{typography.label-mono}"
    height: 2.125rem
  window-bar-front:
    textColor: "{colors.ink}"
  terminal:
    backgroundColor: "{colors.terminal-ground}"
    textColor: "{colors.ink-dark}"
    typography: "{typography.code}"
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
---

# TORRES. — Lab Instrument

## Overview

Lab Instrument is the technical workstation system in the `TORRES.` collection, built for **`torres.swiss` (`TORRES OS`)** and interactive engineering showcases. It inherits every accessibility, motion, spacing, and theme-switching invariant from [`FOUNDATION.md`](../../FOUNDATION.md).

- **Cultural provenance:** Classic NeXTSTEP workstations, Bell Labs technical reports, Airbus cockpit displays, and Swiss precision measurement instruments—delivering tactile hardware character *without* Teenage Engineering safety-orange clichés.
- **Inverted daylight plate logic:** In light mode, the desktop chassis sits in anodized putty (`#ecefe9`) while active readout plates and windows lift into crisp instrument white (`#f8faf6`)—creating physical depth without heavy drop shadows.
- **Structural texture only:** A faint `32px` coordinate grid anchors the OS desktop backdrop, and active windows carry a signature 1px horizontal hatched title bar—while content inside every window stays completely clean and flat.

## Colors

Four themes sharing the universal `TORRES.` token contract (`light`, `dark`, `hc-light`, `hc-dark`). Every pair passes WCAG AA in brand themes and WCAG AAA (`≥ 7:1` text) in high-contrast themes.

| Role | light | dark | hc-light | hc-dark | Use |
| --- | --- | --- | --- | --- | --- |
| `accent` (`primary`) | #0b6e55 | #2fd1a3 | #064f3d | #69f0c8 | Signal Viridian / Phosphor Viridian: primary CTA, active desktop icon, focus ring, terminal prompt |
| `on-accent` | #f8faf6 | #081511 | #ffffff | #080c0b | Text and icons on `accent` fills |
| `link` | #0b6e55 | #2fd1a3 | #064f3d | #69f0c8 | Running-text links (always underlined; passes 6.2:1 in light, 9.6:1 in dark) |
| `ink` | #141a17 | #edf2ee | #0a0e0c | #ffffff | Graphite ink (light) / Phosphor white (dark) |
| `ink-muted` | #4f5c55 | #9fb0a7 | #35423c | #c2d1c9 | Inactive window titles, status bar, metadata |
| `canvas` | #ecefe9 | #0f1513 | #f4f7f2 | #080c0b | Anodized putty (light) / Gunmetal pine (dark) chassis ground |
| `canvas-soft` | #f8faf6 | #17211e | #ffffff | #111816 | Crisp readout plates, panels, code blocks |
| `surface-raised` | #f8faf6 | #17211e | #ffffff | #111816 | Floating windows, menus, dialogs |
| `hairline` | #c0cac3 | #293832 | #5c6b63 | #6e857b | Desktop coordinate grid, inactive window borders, panel frames |
| `border` | #687870 | #657d73 | #35423c | #9eb5ab | Active window border, hatched title bar lines, controls |
| `selection` | #c9efe3 | #134a3b | #c9efe3 | #134a3b | Text selection fill |
| `chart-2` | #8f5b00 | #e8a84a | #6b3d00 | #f5c469 | Instrument Amber: charts-only comparison series (CVD-safe vs. Viridian across protan/deutan/tritan) |
| `danger` | #f8dedc | #471e1e | #f8dedc | #3b1313 | Danger warning background |
| `danger-line` | #b0241d | #f28880 | #801510 | #ffaea8 | Danger left stripe, octagon icon, HC perimeter |
| `caution` | #f5e9be | #342c12 | #f5e9be | #29200a | Caution warning background |
| `caution-line` | #7a5e00 | #dfbe54 | #523e00 | #f2cf68 | Caution left stripe, triangle icon, HC perimeter |

## Typography

One matched aerospace superfamily (SIL OFL 1.1, self-hosted from `fonts/`):

- **B612** (`--font-display` and `--font-sans`, weights 400, 700, italic 400): Originally commissioned by Airbus for cockpit display screens—open counters, unmistakable letterforms, crisp technical character across headings and window prose.
- **B612 Mono** (`--font-mono`, weights 400, 700): Wordmark, window filenames (`about.md`, `work.md`), desktop icon labels, terminal, status bar coordinates (`47.37°N 8.54°E`), and code.

## Layout

Follows the shared quarter-rem scale in `foundation/foundation.css`.

- **Desktop surface (`.lab-desktop`):** Carries a faint `32px × 32px` hairline coordinate grid on `--canvas`. On small viewports, floating windows collapse cleanly into a stacked column with `1rem` gaps.
- **Status bar:** Compact bottom bar in `--canvas-soft` bordered by `1px solid var(--hairline)`, displaying live focus state (`front: about.md`) in `B612 Mono`.

## Elevation & Depth

Follows the 5-level elevation model in `FOUNDATION.md`.

- `elevation-2`: `0 6px 16px -8px rgb(20 26 23 / 0.28)` (light) / `0 6px 16px -8px rgb(0 0 0 / 0.65)` (dark).
- `elevation-3`: `0 20px 38px -12px rgb(20 26 23 / 0.38)` (light) / `0 20px 38px -12px rgb(0 0 0 / 0.85)` (dark).
- `backdrop`: `rgb(20 26 23 / 0.58)` (light) / `rgb(0 0 0 / 0.72)` (dark).
- **Front window distinction:** Elevation 3 switches three cues at once—outline (`--hairline` → `--border`), title color (`--ink-muted` → `--ink`), and the signature **1px horizontal hatched title bar** behind the title label.

## Shapes

- **Machined geometry:** `--radius: 4px` on windows, buttons, panels, and dialogs; `--radius-sm: 3px` on compact controls, desktop icon selections, and marks. No pills, no large soft corners, no glowing halos.
- **Wordmark:** Bracketed monospace `B612 Mono` 700 with a Viridian punctuation accent: `[TORRES_OS.]`, `[TORRES_]`.
- **Marks & Icons (`assets/`):**
  - Mark: `32×32` (`rx="3"`) white-plate square framed by `2px` graphite ink, heavy `T` glyph, and a `5×5` Viridian LED-style square indicator in the lower right.
  - Desktop icons (`document.svg`, `folder.svg`, `terminal.svg`): `40×40` grid, `1.6px` crisp round-join strokes using `currentColor` so they adapt automatically across all four themes and active icon fills.

## Components

- **Window (`.lab-window`):** `--surface-raised` fill, `4px` corners, `1px solid var(--hairline)` at elevation 2; `.is-front` activates `1px solid var(--border)`, `--elevation-3`, and the classic horizontal 1px hatched bar pattern (`.lab-window__bar`) with solid `--surface-raised` masks behind the filename and state text.
- **Terminal (`.lab-terminal`):** Always dark (`--terminal-ground: #0b110f`), all text WCAG AAA (`≥ 7:1`), Viridian prompt (`$`), amber command names, mint `"now"` role badge, blue links/organizations.
- **Primary button:** Signal Viridian (`--accent`) fill framed by `1px solid var(--ink)` for crisp hardware tactility, `4px` corners, inverting to `--ink` fill on hover.

## Do's and Don'ts

**Do**

- Use the desktop grid and hatched active window title bar as the system's signature structural texture.
- Keep text inside windows on clean, flat `--surface-raised` plates with zero background pattern.
- Use `B612` and `B612 Mono` exclusively from `fonts/`.

**Don't**

- Don't add decorative fake telemetry pills (`SYS:OK`, `ONLINE`, pulsing status dots) or glowing neon shadows around Viridian elements.
- Don't use orange, coffee-brown, or glowing cyberpunk green (`#00ff00`)—keep Viridian calm and calibrated.
- Don't animate window elevation changes; elevation switches instantly on focus.
