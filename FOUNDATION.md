# TORRES. Foundation

Every design system in `systems/` has its own visual world—palette, typography, corner geometry, wordmark, and surface character—so each site fits its real domain instead of looking homogenized.

This file defines the **shared engineering, accessibility, layout, and interaction contract** across `TORRES.`, split into **Hard Invariants** (never overridden) and **Shared Defaults** (explicitly overridable when a system's medium requires it). A site loads [`foundation/foundation.css`](foundation/foundation.css) alongside its chosen `systems/<name>/tokens.css`.

## Contract Tiers & Override Rule

### Hard Invariants *(never overridden)*

Every system in `TORRES.` must preserve these without exception:

- **Accessibility & contrast:** Brand themes pass WCAG AA (`≥ 4.5:1` body/links, `≥ 3:1` controls/borders); high-contrast themes (`hc-light`, `hc-dark`) pass WCAG AAA (`≥ 7:1` text, `≥ 3:1` hairlines/borders, `≥ 4.5:1` warning lines); keyboard focus is visibly indicated on every background; hover styles sit behind `@media (hover: hover) and (pointer: fine)`; `prefers-reduced-motion` disables scaling/intros.
- **Shared token interface:** Every system defines the same semantic CSS custom property names across all four themes (`light`, `dark`, `hc-light`, `hc-dark`).
- **Self-hosted independence:** Load no third-party font CDNs or tracking; every bundled font carries its license in `licenses/` and attribution in `NOTICE`.
- **Content & semantics:** Explicit `lang` (`de`/`en`), tabular numerals on numeric columns, no emoji-as-icons, and warning tokens reserved strictly for real `danger`/`caution` states.

### Shared Defaults *(overridable by any system)*

Surface mechanics below—`1px` borders, flat shadowless buttons, single outer focus ring, `2.75rem` control height, `40rem` reading column, and theme-switcher UI—are **shared defaults**, not rigid laws.

When a system's domain genuinely calls for a different mechanic (e.g., glove touch targets on an outdoor app, hatched window chrome on a desktop OS, or `2px` ink outlines + hard block press + double focus ring on a game HUD):

1. Declare the override explicitly under an **`Overrides`** section in `systems/<name>/DESIGN.md`—stating **what** changed, **why** the world requires it, and **how** accessibility is preserved.
2. Scope the CSS override inside `systems/<name>/tokens.css` (which loads after `foundation/foundation.css`), leaving all other systems untouched.

## Shared Token Contract

Every system exposes the exact same CSS custom property names across four themes (`light`, `dark`, `hc-light`, `hc-dark`), so patterns and components stay portable across systems:

| Token | Role |
| --- | --- |
| `--accent` | The single brand accent: primary fills, active marks, focus ring, caret, key numbers, hover underlines |
| `--on-accent` | Text and icons on an `--accent` fill |
| `--link` | Running-text links (always underlined; may darken from `--accent` if needed for body contrast) |
| `--ink` | Primary text, headings, nav links, list titles |
| `--ink-muted` | Secondary text: dates, authors, captions, metadata |
| `--canvas` | Page ground (elevation 0) |
| `--canvas-soft` | In-flow panels: quotes, asides, code blocks, inline code (elevation 1) |
| `--surface-raised` | Floating surfaces: windows, menus, popovers, dialogs (elevation 2–4) |
| `--hairline` | Decorative 1px rules and dividers, outline of raised surfaces |
| `--border` | Edges of interactive controls, axis lines, outline of the front surface |
| `--selection` | Text selection background, with `--ink` on top |
| `--chart-2` | Charts only: colorblind-safe comparison series paired with `--accent` |
| `--danger` / `--danger-line` | Blocker/hazard warnings only (paired with a filled octagon icon) |
| `--caution` / `--caution-line` | Important non-blocking checks only (paired with a filled triangle icon) |
| `--backdrop` | Dimming veil behind modal dialogs (elevation 4) |

## Contrast & High-Contrast Themes

Every system ships four themes: `light`, `dark`, `hc-light`, and `hc-dark`.

- **Brand themes (`light`, `dark`):** Body text, muted text, links, and `on-accent` pass **WCAG AA (≥ 4.5:1)** on every surface they sit on; borders, control edges, and warning lines pass **≥ 3:1**.
- **High-contrast themes (`hc-light`, `hc-dark`):** Meet **WCAG AAA**.
  - All text (`ink`, `ink-muted`, `link`, `accent`, `on-accent`, `ink` on `selection`) reaches **≥ 7:1** on `canvas`, `canvas-soft`, and `surface-raised`.
  - `hairline` and `border` reach **≥ 3:1**; `danger-line` and `caution-line` reach **≥ 4.5:1**.
  - Every surface above elevation 0—including level 1 panels and warning banners—gets a 1px perimeter outline so shade and shadow never carry meaning alone.
- **Four values always:** Never add a color for one theme only; every color token gets all four theme values verified.

## Theme Switching

The visitor's pick wins. On `auto`, the theme follows `prefers-color-scheme` and `prefers-contrast: more` live. Place this inline script in `<head>` before stylesheets so the page never flashes the wrong theme:

```html
<script>
  (function () {
    var root = document.documentElement;
    var dark = matchMedia('(prefers-color-scheme: dark)');
    var more = matchMedia('(prefers-contrast: more)');
    function applyTheme() {
      var choice = 'auto'; // auto | light | dark | hc
      try { choice = localStorage.getItem('theme') || 'auto'; } catch (e) {}
      var scheme = choice === 'light' || choice === 'dark' ? choice : dark.matches ? 'dark' : 'light';
      var hc = choice === 'hc' || (choice === 'auto' && more.matches);
      root.dataset.theme = hc ? 'hc-' + scheme : scheme;
      root.style.colorScheme = scheme;
    }
    applyTheme();
    dark.addEventListener('change', applyTheme);
    more.addEventListener('change', applyTheme);
    window.applyTheme = applyTheme;
  })();
</script>
```

- Provide a native `<select aria-label="Theme">` with options `auto` ("Auto"), `light` ("Light"), `dark` ("Dark"), `hc` ("High contrast"), hidden until JS runs.
- A showcase that is dark by design omits the select and locks `scheme = 'dark'`, while still honoring `prefers-contrast: more` → `hc-dark`.
- Without JavaScript, the page renders `light`.

## Spacing & Layout

One quarter-rem spacing scale shared by all systems (`foundation/foundation.css`):

| Token | Value | Primary use |
| --- | --- | --- |
| `--space-1` | `0.25rem` | Micro-gaps in compact app controls, chevrons, tight key-value rows |
| `--space-2` | `0.5rem` | Icon-to-label, caption-to-image |
| `--space-3` | `0.75rem` | Inside components, heading-to-meta, white diagram plate padding |
| `--space-4` | `1rem` | Code block vertical padding, masthead padding |
| `--space-5` | `1.25rem` | Default gap between stacked blocks, paragraphs, list items |
| `--space-6` | `1.5rem` | Inside windows, dialogs, elevation 2–4 surfaces |
| `--space-8` | `2rem` | Max fluid page gutter (`clamp(1.25rem, 5vw, 2rem)`), group separation |
| `--space-10` | `2.5rem` | Between list entries, footer padding |
| `--space-12` | `3rem` | Between major page sections |
| `--space-16` | `4rem` | Below page titles at widest viewports, above footers |

- Separate with **space first**, then a `--canvas-soft` panel, then a 1px `--hairline`, in that order.
- Keep running prose in a **40rem** column (~65–75 characters per line), with `text-wrap: pretty` on paragraphs and `text-wrap: balance` on headings.
- Use `font-variant-numeric: tabular-nums` on columns of numbers, timestamps, elevations, and years.
- `--control-height` defaults to `2.75rem` (44px) on reading sites; touch-first or outdoor apps (like `dryline.ch`) override it to `3rem` (48px).
- Self-host all fonts (SIL OFL 1.1) and load nothing from external font services.

## Elevation & Depth

Five strict levels. Never mix properties from two levels, and never put shadows on buttons, list items, mastheads, or hover states.

| Level | Name | Surface | Outline | Shadow | Use |
| --- | --- | --- | --- | --- | --- |
| 0 | Ground | `--canvas` | none | none | Page, reading column, lists |
| 1 | Panel | `--canvas-soft` | system rule (1px `--hairline` in HC) | none | Quotes, asides, code blocks, inline code |
| 2 | Raised | `--surface-raised` | 1px `--hairline` | `--elevation-2` | Floating at rest: background window, menu, popover, sticky bar |
| 3 | Front | `--surface-raised` | 1px `--border` | `--elevation-3` | The single active window or foreground floating surface |
| 4 | Modal | `--surface-raised` | 1px `--border` | `--elevation-3` | Blocking dialog over `--backdrop` veil |

## Interactive States & Motion

Motion is short, physical, and restrained:

- **Curves:** `--ease-out: cubic-bezier(0.23, 1, 0.32, 1)` for entrances and responses; `--ease-in-out: cubic-bezier(0.77, 0, 0.175, 1)` only for elements traveling across the screen (250ms). Never use `ease-in` on UI entrances.
- **Press:** Buttons scale to `0.97` on `:active` (compact icon buttons `0.95`) in `140ms var(--ease-out)`.
- **Open & close:** Open fades in and scales from `0.96 → 1` in `180ms var(--ease-out)` from its trigger origin; close fades out to `0.97` in `120ms`. Opening is slightly slower than closing.
- **Instant paths:** Keyboard actions, navigation, search, sidebars, maximize/restore, and elevation level changes are instant.
- **Focus:** One focus ring everywhere: `2px solid var(--accent)`, `outline-offset: 3px`.
- **Hover:** Always wrap hover styles in `@media (hover: hover) and (pointer: fine)`.
- **Reduced motion:** Under `@media (prefers-reduced-motion: reduce)`, disable intros, scaling, press transforms, and smooth scrolling; retain plain opacity fades.

## Warnings, Charts & Terminals

- **Warnings:** Two levels only—`danger` (filled octagon + `--danger-line` left stripe) for blockers/hazards, and `caution` (filled triangle + `--caution-line` left stripe) for important checks. Text and links inside stay in `--ink`. Never use warning tokens for marketing banners or decoration.
- **Charts:** Primary series in `--accent`, comparison series in `--chart-2` (always chosen to stay separable under common color-vision deficiencies), everything else in `--border`. Single series uses `--ink`. Labels stay in `--ink` / `--ink-muted`. No gradients, no 3D, no library default palettes.
- **Terminals:** Always dark in every theme, with all terminal text meeting WCAG AAA (≥ 7:1) on `--terminal-ground`. Semantic colors (`--terminal-amber`, `--terminal-green`, `--terminal-blue`) carry meaning only inside a terminal, never on pages or slides.

## Content & Voice

- **Plain, calm, reader first.** No emoji, no exclamation-mark marketing, no decorative status badges, no eyebrows/kickers above headings.
- **Sentence case everywhere** at normal tracking (only wordmarks may use uppercase).
- **First person on personal sites** ("Hi, I'm Gabo."); **plain second person in tools** ("you", never "I").
- **Bilingual DE / EN:** Always set `lang="de"` or `lang="en"` on every document and cross-language quote so hyphenation and screen readers work accurately.

## Presentations & Documents

- **Slides (1920 × 1080):** Every web type size doubles (`hero` 192px, `display` 112px, `section` 56px, `title` 44px, `body` 36px, `meta` 32px, `label` 26px); margins `128px`, block gap `40px`. At 1280 × 720, scale by two-thirds. One idea and at most one accent highlight per slide. Never mix light and dark within one deck.
- **Documents:** Light theme, 40rem reading column, `section` and `title` headings, `body` prose, tabular figures in tables, explicit `lang`.
