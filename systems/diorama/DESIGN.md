---
version: "1.0"
name: TORRES. — Diorama
description: >-
  Cozy isometric game HUD and menu system for sofa.fuet.ch (Sofa Lobby) and
  playful browser rooms. Sunlit buttercream panels and brick-roof red pulled
  directly from the island world, Pixelify Sans titles at crisp 20px/24px steps
  over Rubik UI controls, 2px dark-ink outlines, Habbo-style window title bars,
  recessed inventory trays, physical 3px block-press buttons, and double
  white+ink focus rings.

colors:
  # Base values are the `light` theme (sunlit buttercream HUD). Every role also
  # has `-dark`, `-hc-light` and `-hc-dark` values.
  primary: "#b64236"
  accent: "{colors.primary}"
  on-accent: "#ffffff"
  link: "#a6362b"
  ink: "#2a2a33"
  ink-muted: "#595854"
  canvas: "#fff8e7"
  canvas-soft: "#efe5cc"
  surface-raised: "#ffffff"
  hairline: "#d6ccb6"
  border: "#2a2a33"
  selection: "#f6c84a"
  chart-2: "#1e6da3"
  danger: "#fce2df"
  danger-line: "#b64236"
  caution: "#fdf0c2"
  caution-line: "#825e00"

  # dark (evening lantern slate — companion pages & night HUD)
  accent-dark: "#ef7467"
  on-accent-dark: "#1d1e27"
  link-dark: "#ef7467"
  ink-dark: "#fff8e7"
  ink-muted-dark: "#c4beaf"
  canvas-dark: "#1d1e27"
  canvas-soft-dark: "#282936"
  surface-raised-dark: "{colors.canvas-soft-dark}"
  hairline-dark: "#3e4052"
  border-dark: "#9f9ba8"
  selection-dark: "#5e4710"
  chart-2-dark: "#74bce8"
  danger-dark: "#4b2020"
  danger-line-dark: "#f58b82"
  caution-dark: "#3c3112"
  caution-line-dark: "#e8c454"

  # hc-light (WCAG AAA)
  accent-hc-light: "#822017"
  on-accent-hc-light: "#ffffff"
  link-hc-light: "#822017"
  ink-hc-light: "#1a1a22"
  ink-muted-hc-light: "#3f3e3b"
  canvas-hc-light: "#fffcf4"
  canvas-soft-hc-light: "#efe6cf"
  surface-raised-hc-light: "#ffffff"
  hairline-hc-light: "#666259"
  border-hc-light: "#1a1a22"
  selection-hc-light: "#f6c84a"
  chart-2-hc-light: "#134d78"
  danger-hc-light: "#fce2df"
  danger-line-hc-light: "#822017"
  caution-hc-light: "#fdf0c2"
  caution-line-hc-light: "#573f00"

  # hc-dark (WCAG AAA)
  accent-hc-dark: "#ff9e94"
  on-accent-hc-dark: "#111218"
  link-hc-dark: "#ff9e94"
  ink-hc-dark: "#ffffff"
  ink-muted-hc-dark: "#d6d0c3"
  canvas-hc-dark: "#111218"
  canvas-soft-hc-dark: "#1b1c26"
  surface-raised-hc-dark: "{colors.canvas-soft-hc-dark}"
  hairline-hc-dark: "#7e7b8a"
  border-hc-dark: "#e0dbd0"
  selection-hc-dark: "#4f3b0c"
  chart-2-hc-dark: "#9cd4f7"
  danger-hc-dark: "#3d1414"
  danger-line-hc-dark: "#ffada6"
  caution-hc-dark: "#2b2109"
  caution-line-hc-dark: "#f5d268"

  # World reference tokens (canvas / speech / active highlights)
  gold: "#f6c84a"
  gold-soft: "#fff1c2"
  meadow: "#8fcf5a"
  sea: "#4a9fd8"

typography:
  hero:
    fontFamily: "'Pixelify Sans Variable', system-ui, sans-serif"
    fontSize: 3rem
    fontWeight: 700
    lineHeight: 1.05
  display:
    fontFamily: "'Pixelify Sans Variable', system-ui, sans-serif"
    fontSize: 1.5rem
    fontWeight: 700
    lineHeight: 1.15
  section:
    fontFamily: "'Pixelify Sans Variable', system-ui, sans-serif"
    fontSize: 1.25rem
    fontWeight: 700
    lineHeight: 1.2
  title:
    fontFamily: "'Pixelify Sans Variable', system-ui, sans-serif"
    fontSize: 1.25rem
    fontWeight: 700
    lineHeight: 1.2
  heading-sm:
    fontFamily: "'Rubik Variable', system-ui, sans-serif"
    fontSize: 1rem
    fontWeight: 600
    lineHeight: 1.3
  wordmark:
    fontFamily: "'Pixelify Sans Variable', system-ui, sans-serif"
    fontSize: 1.25rem
    fontWeight: 700
    lineHeight: 1.1
  body:
    fontFamily: "'Rubik Variable', system-ui, sans-serif"
    fontSize: 1rem
    fontWeight: 400
    lineHeight: 1.55
  excerpt:
    fontFamily: "'Rubik Variable', system-ui, sans-serif"
    fontSize: 0.9375rem
    fontWeight: 400
    lineHeight: 1.48
  button:
    fontFamily: "'Rubik Variable', system-ui, sans-serif"
    fontSize: 0.9375rem
    fontWeight: 600
    lineHeight: 1.2
  meta:
    fontFamily: "'Rubik Variable', system-ui, sans-serif"
    fontSize: 0.875rem
    fontWeight: 400
    lineHeight: 1.45
  meta-small:
    fontFamily: "'Rubik Variable', system-ui, sans-serif"
    fontSize: 0.8125rem
    fontWeight: 500
    lineHeight: 1.35
  label:
    fontFamily: "'Rubik Variable', system-ui, sans-serif"
    fontSize: 0.8125rem
    fontWeight: 600
    lineHeight: 1.3
  code:
    fontFamily: "ui-monospace, 'SF Mono', Menlo, Consolas, monospace"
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
  panel-y: 1rem
  panel-x: 1.125rem
  code-inline-y: 0.1em
  code-inline-x: 0.3em

rounded:
  sm: 6px
  md: 8px

components:
  wordmark:
    textColor: "{colors.on-accent}"
    typography: "{typography.wordmark}"
  link:
    textColor: "{colors.link}"
  button-primary:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.on-accent}"
    typography: "{typography.button}"
    rounded: "{rounded.sm}"
    padding: 0.75rem 1rem
  button-secondary:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.sm}"
    height: 3rem
  window:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: "{spacing.4}"
  window-bar:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.canvas}"
    typography: "{typography.title}"
  panel-tray:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: "{spacing.2}"
  warning-danger:
    backgroundColor: "{colors.danger}"
    textColor: "{colors.ink}"
    typography: "{typography.meta-small}"
    rounded: "{rounded.sm}"
  warning-caution:
    backgroundColor: "{colors.caution}"
    textColor: "{colors.ink}"
    typography: "{typography.meta-small}"
    rounded: "{rounded.sm}"
---

# TORRES. — Diorama

## Overview

Diorama is the cozy isometric game HUD and menu language in the `TORRES.` collection, built for **`sofa.fuet.ch` (`SofaLobby`)** and playful browser rooms. It follows every Hard Invariant in [`FOUNDATION.md`](../../FOUNDATION.md) while explicitly declaring its Game HUD overrides below.

- **Cultural provenance:** Classic early-2000s Habbo Hotel room windows, handheld diorama games, and chunky ink-outlined wooden toy blocks.
- **World-derived palette:** Every UI color comes directly from the isometric island—sunlit buttercream paper (`#fff8e7`), brick-roof red (`#b64236`), deep comic ink (`#2a2a33`), sunlit gold (`#f6c84a`), meadow green (`#8fcf5a`), and sea blue (`#4a9fd8`).
- **Tactile unity with the canvas:** Menus and HUD controls share the island's `2px` dark-ink borders and physical block depth so dialogs feel built from the same hand as the game world.

## Overrides

Declared per [`FOUNDATION.md` — Contract Tiers & Override Rule](../../FOUNDATION.md#contract-tiers--override-rule):

1. **Border width (`2px` instead of `1px`):** All HUD panels, window bars, inputs, and buttons use `2px solid var(--border)` to match the `2px` ink outlines on the isometric canvas. Preserves ≥ 3:1 control edge contrast across all four themes (13.6:1 in `light`).
2. **Physical block shadows on buttons & panels (`0 3px 0` / `0 5px 0`):** Buttons carry a hard `0 3px 0 var(--border)` bottom lip that physically depresses (`translateY(2px); box-shadow: 0 1px 0`) on `:active`, and floating dialogs carry `0 5px 0 var(--border)`. Earned by the voxel block geometry; reduced-motion disables the press displacement cleanly.
3. **Double focus ring (`white` + `ink`):** Overrides the single accent focus ring with `outline: 2px solid #ffffff; outline-offset: 0; box-shadow: 0 0 0 5px var(--ink)` so keyboard focus remains unmistakably visible over colorful grass, sea, sand, and red roofs.
4. **Live-canvas theme locking:** The interactive game view keeps `light` (or `hc-light` when `prefers-contrast: more`) because the canvas itself renders golden hour, dusk, and night; companion pages (such as `/privacy/`) still support the full 4-theme switcher including `dark` (evening lantern slate) and `hc-dark`.
5. **Touch-first target height (`3rem` / 48px):** Sets `--control-height: 3rem` for effortless taps on phones and tablets.

## Colors

Four themes sharing the universal `TORRES.` token contract (`light`, `dark`, `hc-light`, `hc-dark`). Every pair passes WCAG AA in brand themes and WCAG AAA (`≥ 7:1` text) in high-contrast themes.

| Role | light | dark | hc-light | hc-dark | Use |
| --- | --- | --- | --- | --- | --- |
| `accent` (`primary`) | #b64236 | #ef7467 | #822017 | #ff9e94 | Brick-roof red: main Sofa Lobby header bar, primary CTA (`Create island`, `Done`, `Chat`), active build tool |
| `on-accent` | #ffffff | #1d1e27 | #ffffff | #111218 | Text and icons on `accent` fills (5.1:1 AA in light, 8.2:1 AAA in hc-light) |
| `link` | #a6362b | #ef7467 | #822017 | #ff9e94 | Running-text links (always underlined) |
| `ink` | #2a2a33 | #fff8e7 | #1a1a22 | #ffffff | Primary text, comic outlines, secondary dialog title bars |
| `ink-muted` | #595854 | #c4beaf | #3f3e3b | #d6d0c3 | Hints, secondary captions, weather temperature |
| `canvas` | #fff8e7 | #1d1e27 | #fffcf4 | #111218 | Sunlit buttercream panel ground (light) / Evening lantern slate (dark) |
| `canvas-soft` | #efe5cc | #282936 | #efe6cf | #1b1c26 | Recessed hotbar tray, character summary strip, code/quote panels |
| `surface-raised` | #ffffff | #282936 | #ffffff | #1b1c26 | Input fields, unselected choice tiles, speech bubbles |
| `hairline` | #d6ccb6 | #3e4052 | #666259 | #7e7b8a | Inner field bevels, subtle dividers |
| `border` | #2a2a33 | #9f9ba8 | #1a1a22 | #e0dbd0 | `2px` panel/button outlines and hard block shadows |
| `selection` | #f6c84a | #5e4710 | #f6c84a | #4f3b0c | Text selection and golden active highlight |
| `chart-2` | #1e6da3 | #74bce8 | #134d78 | #9cd4f7 | Cerulean sea: comparison series if charts are used |
| `danger` | #fce2df | #4b2020 | #fce2df | #3d1414 | Error/blocker banner background |
| `danger-line` | #b64236 | #f58b82 | #822017 | #ffada6 | Error icon & left stripe |
| `caution` | #fdf0c2 | #3c3112 | #fdf0c2 | #2b2109 | Caution banner background |
| `caution-line` | #825e00 | #e8c454 | #573f00 | #f5d268 | Caution icon & left stripe |

## Typography

Two self-hosted SIL OFL 1.1 variable fonts (`latin` + `latin-ext` subsets included):

- **Pixelify Sans Variable** (`--font-display`, weights 400–700): Logo, Habbo window title bars, `#island-title` badge, and short dialog section headings (`Create an island`, `Your character`). **Always set at crisp `20px` (`1.25rem`), `24px` (`1.5rem`), or `32px+` steps**—avoid odd fractional pixel sizes like `17px` where pixel strokes alias unevenly.
- **Rubik Variable** (`--font-sans`, weights 300–900, normal + italic): Friendly, slightly squarish humanist sans matching the voxel block corners—used for buttons, inputs, hints, speech bubbles, HUD labels, and companion pages.
- **System mono** (`--font-mono`): Save codes, debug info, and technical fields.

## Layout

Follows the shared quarter-rem scale in `foundation/foundation.css`, with `--control-height: 3rem` (48px minimum hit targets) across all interactive HUD elements.

- **Dialog windows (`.diorama-panel`):** Structured in two clear zones—a colored `win-bar` header strip (brick-red `--accent` for the primary brand screen `#start`; deep `--ink` for secondary dialogs like `#character`, `Weather`, and `Menu`) plus a padded buttercream body.
- **In-game HUD:** Top island title chip (`#island-title`) + menu button, floating left/right `56px` tool buttons with crisp `2px` drawn SVG icons, and a bottom recessed inventory tray (`.diorama-tray`) holding block/item slots.

## Elevation & Depth

Uses crisp hard ink offsets instead of blurred drop shadows so UI elevation matches the sharp isometric shadows on the island:

- `--elevation-2` (buttons, choice tiles, HUD chips, speech bubbles): `0 3px 0 var(--border)`.
- `--elevation-3` (floating dialogs, modals, recessed hotbar tray): `0 5px 0 var(--border)`.
- `--backdrop`: `rgb(42 42 51 / 0.45)` (light) / `rgb(0 0 0 / 0.65)` (dark).

## Shapes

- **Voxel-friendly radii:** `--radius: 8px` on dialog windows and inventory trays; `--radius-sm: 6px` on buttons, inputs, choice cards, and HUD tools; `4px` on compact window close buttons (`×`). Tighter than soft `14px` web cards so panels echo the island's cubes.
- **Marks (`assets/`):** `sofa-mark.svg` — a `32×32` isometric-inspired pixel sofa icon in brick-red and golden cushion tones with `2px` ink outlines.

## Components

- **Window & Title Bar (`.diorama-panel`, `.diorama-bar`):** `2px solid var(--border)`, `8px` corners, `0 5px 0 var(--border)` shadow. Header strip uses `--accent` (`#b64236`) for the main brand window or `--ink` (`#2a2a33`) for secondary dialogs, with a `24px` square buttercream `×` close button.
- **Block Button (`.diorama-btn`):** `2px solid var(--border)`, `6px` corners, `0 3px 0 var(--border)` shadow. Primary buttons add a subtle `inset 0 2px 0 rgb(255 255 255 / 0.22)` top highlight and depress `translateY(2px)` with `0 1px 0` shadow on `:active`.
- **Choice Tile (`.diorama-choice`):** White `--surface-raised` at rest; selected state fills with warm golden cream (`#fff1c2`) and a `2px` inner `--gold` (`#f6c84a`) highlight ring.
- **Recessed Inventory Tray (`.diorama-tray`):** `--canvas-soft` (`#efe5cc`) container with `inset 0 2px 0 rgb(42 42 51 / 0.14)` inner top shadow and `0 4px 0 var(--border)` bottom lip, seating individual `40px–48px` item slots cleanly above the ocean canvas.

## Do's and Don'ts

**Do**

- Set `Pixelify Sans` strictly at crisp `20px` (`1.25rem`), `24px` (`1.5rem`), or larger multiples.
- Keep brick-red (`#b64236`) for the primary brand header and main CTAs, and use `--ink` (`#2a2a33`) for secondary dialog headers so red stays intentional.
- Use `2px` drawn SVG icons matching the canvas stroke weight—never emoji in tool buttons.
- Preserve the double `white` + `ink` `:focus-visible` ring on every interactive control over the game canvas.

**Don't**

- Don't shift brick-red `#b64236` toward bright electric orange (`#ff4f00`)—it breaks AA white-text contrast and clashes with the sandy beaches.
- Don't apply glassmorphism blur, soft gradients, or `system-ui` headings over the pixel/isometric island.
- Don't apply `Diorama` hard shadows or `2px` borders to non-game sites (`dryline.ch`, `fuet.ch`, `torres.swiss`).
