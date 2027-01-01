<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/cover-dark.png">
  <img alt="TORRES. — One WCAG AAA foundation, four visual worlds: Alpine Survey, Mediterranean Monograph, Lab Instrument, and Diorama." src=".github/readme/cover-light.png">
</picture>

# TORRES.

Gabriel Torres Gamez's design system collection: one shared engineering and accessibility foundation, paired with distinct visual worlds tailored to each site and tool.

Rather than forcing an outdoor route planner, a bilingual editorial archive, a personal desktop OS, and a cozy multiplayer island into one compromised palette, `TORRES.` keeps the **mechanics** unified (4-theme WCAG AAA contrast, color-blind-safe chart pairs, spacing, elevation, motion, warnings, bilingual typography) while giving each domain its own unmistakable visual language.

## Systems

| System | Live site(s) | Palette (Light / Dark / Accent) | Typography | Character |
| --- | --- | --- | --- | --- |
| [**Alpine Survey**](systems/alpine-survey/DESIGN.md) | [dryline.ch](https://dryline.ch) | Mineral chalk `#f5f6f2` / Alpine slate `#101519` / Survey Cobalt `#1545c2` (`#6ea2ff` dark) | Schibsted Grotesk + IBM Plex Mono (data only) | Swisstopo × Zürich civic cartography; sharp `2px` corners, flat outdoor-legible UI, high danger-vs-accent separation |
| [**Helvetia Rail**](systems/helvetia-rail/DESIGN.md) | Alternative for [dryline.ch](https://dryline.ch) & Swiss transit tools | Enamel white `#f7f8f8` / Station carbon `#111417` / SBB Signal Crimson `#a60d18` (`#ff736e` dark) | Archivo + Chivo Mono (data only) | SBB CFF FFS wayfinding × Müller-Brockmann; strict `0px` geometry, InterRegio Blue rain/data series (`#1b4b9c` / `#7ab2ff`) |
| [**Mediterranean Monograph**](systems/mediterranean-monograph/DESIGN.md) | [fuet.ch](https://fuet.ch), [arc.fuet.ch](https://arc.fuet.ch) | Unbleached linen `#f4f1eb` / Prussian Midnight `#0e1622` / Rioja Oxblood `#8f1d38` (`#ee6b86` dark) | Source Serif 4 + Source Sans 3 + Source Code Pro | Zürich × Barcelona architectural print; double hairline rules, asymmetric marginalia, italic `ed.` / `№` wordmarks |
| [**Lab Instrument**](systems/lab-instrument/DESIGN.md) | [torres.swiss](https://torres.swiss) | Anodized putty `#ecefe9` + white plate `#f8faf6` / Gunmetal pine `#0f1513` / Signal Viridian `#0b6e55` (`#2fd1a3` dark) | B612 + B612 Mono | Post-Brauncore technical workstation; `4px` machined corners, desktop coordinate grid, hatched active window chrome |
| [**Diorama**](systems/diorama/DESIGN.md) | [sofa.fuet.ch](https://sofa.fuet.ch) | Sunlit buttercream `#fff8e7` / Evening lantern `#1d1e27` / Brick-roof red `#b64236` (`#ef7467` dark) | Pixelify Sans + Rubik | Cozy isometric game HUD; `2px` ink outlines, Habbo window title bars, physical `3px` block press, recessed hotbar tray |
| [**Classic**](systems/classic/DESIGN.md) *(archive)* | Original baseline | Cream `#fffefb` / Coffee `#1a1210` / Electric Orange `#ff4f00` | Bricolage Grotesque + system-ui | Preserved original snapshot from earlier iterations |

## In Practice

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/specimens-dark.png">
  <img alt="UI specimens from Alpine Survey, Mediterranean Monograph, Lab Instrument, and Diorama showing route cards, editorial marginalia, floating workstation windows, and game HUD dialogs." src=".github/readme/specimens-light.png">
</picture>

## Repository Structure

```text
TORRES./
├── README.md                          # This catalog
├── FOUNDATION.md                      # Hard invariants + shared defaults & override rule
├── foundation/
│   └── foundation.css                 # Shared spacing, motion, type scale, focus & reduced-motion CSS
├── LICENSE                            # MIT License (code, tokens, documentation)
├── NOTICE                             # Mark reservations and SIL OFL 1.1 font attributions
├── .github/readme/                    # Light/dark README cover & specimen renders (plus HTML sources)
├── skills/
│   └── design-world/                  # Standalone skill for designing non-AI visual worlds on demand
│       ├── SKILL.md                   # 6-phase workflow & WCAG/CVD thresholds
│       └── references/                # Anti-AI playbook, provenance archetypes & SIL OFL font bank
└── systems/
    ├── alpine-survey/                 # dryline.ch
    │   ├── DESIGN.md                  # Self-contained agent spec (lintable)
    │   ├── tokens.css                 # 4 themes, radii, shadows, @font-face
    │   ├── fonts/                     # Self-hosted woff2 (latin + latin-ext)
    │   ├── licenses/                  # SIL OFL 1.1 license texts
    │   └── assets/                    # SVG marks
    ├── helvetia-rail/                 # SBB-inspired Swiss red/blue alternative (dryline.ch)
    │   ├── DESIGN.md
    │   ├── tokens.css
    │   ├── fonts/
    │   ├── licenses/
    │   └── assets/
    ├── mediterranean-monograph/       # fuet.ch & arc.fuet.ch
    │   ├── DESIGN.md
    │   ├── tokens.css
    │   ├── fonts/
    │   ├── licenses/
    │   └── assets/
    ├── lab-instrument/                # torres.swiss
    │   ├── DESIGN.md
    │   ├── tokens.css
    │   ├── fonts/
    │   ├── licenses/
    │   └── assets/
    ├── diorama/                       # sofa.fuet.ch
    │   ├── DESIGN.md
    │   ├── tokens.css
    │   ├── fonts/
    │   ├── licenses/
    │   └── assets/
    └── classic/                       # Archived original kit (tokens, components, previews, assets)
```

## Using a System

### In a site or app

1. Load [`foundation/foundation.css`](foundation/foundation.css) first, then the chosen system's `tokens.css` (plus its self-hosted `fonts/` directory and `licenses/`).
2. Add the inline theme-switching script from [`FOUNDATION.md`](FOUNDATION.md#theme-switching) to `<head>` before stylesheets.
3. Because every system defines the exact same CSS variable names (`--canvas`, `--canvas-soft`, `--ink`, `--accent`, `--chart-2`, `--danger`, `--caution`, `--radius`, `--font-display`, …), shared patterns work across all systems.

### With AI coding agents

Each system ships a standalone `DESIGN.md` following the [`@google/design.md`](https://github.com/google-labs-code/design.md) specification, backed by [`FOUNDATION.md`](FOUNDATION.md) for cross-system invariants. Point your agent at `FOUNDATION.md` plus the relevant `systems/<name>/DESIGN.md`.

Validate every `DESIGN.md` in the collection:

```bash
for f in systems/*/DESIGN.md; do npx @google/design.md lint "$f"; done
```

To invent a fresh, non-AI-looking visual world on demand for any new project, point your agent at [`skills/design-world/SKILL.md`](skills/design-world/SKILL.md).

## License

The code, tokens, and guides are MIT licensed (see [`LICENSE`](LICENSE)). Marks and wordmarks remain reserved, and all bundled fonts keep their SIL Open Font License 1.1 terms (see [`NOTICE`](NOTICE)).
