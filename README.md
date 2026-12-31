# TORRES.

Gabriel Torres Gamez's design system collection: one shared engineering and accessibility foundation, paired with distinct visual worlds tailored to each site and tool.

Rather than forcing an outdoor route planner, a bilingual editorial archive, and a personal desktop OS into one compromised palette, `TORRES.` keeps the **mechanics** unified (4-theme WCAG AAA contrast, spacing, elevation, motion, warnings, bilingual typography) while giving each domain its own unmistakable visual language.

## Systems

| System | Built for | Palette (Light / Dark / Accent) | Typography | Character |
| --- | --- | --- | --- | --- |
| [**Alpine Survey**](systems/alpine-survey/DESIGN.md) | `dryline.ch` | Mineral chalk `#f5f6f2` / Alpine slate `#101519` / Survey Cobalt `#1545c2` (`#6ea2ff` dark) | Schibsted Grotesk + IBM Plex Mono (data only) | Swisstopo × Zürich civic cartography; sharp `2px` corners, flat outdoor-legible UI, high danger-vs-accent separation |
| [**Mediterranean Monograph**](systems/mediterranean-monograph/DESIGN.md) | `fuet.ch`, `arc.fuet.ch` | Unbleached linen `#f4f1eb` / Prussian Midnight `#0e1622` / Rioja Oxblood `#8f1d38` (`#ee6b86` dark) | Source Serif 4 + Source Sans 3 + Source Code Pro | Zürich × Barcelona architectural print; double hairline rules, asymmetric marginalia, italic `ed.` / `№` wordmarks |
| [**Lab Instrument**](systems/lab-instrument/DESIGN.md) | `torres.swiss` | Anodized putty `#ecefe9` + white plate `#f8faf6` / Gunmetal pine `#0f1513` / Signal Viridian `#0b6e55` (`#2fd1a3` dark) | B612 + B612 Mono | Post-Brauncore technical workstation; `4px` machined corners, desktop coordinate grid, hatched active window chrome |
| [**Diorama**](systems/diorama/DESIGN.md) | `sofa.fuet.ch` | Sunlit buttercream `#fff8e7` / Evening lantern `#1d1e27` / Brick-roof red `#b64236` (`#ef7467` dark) | Pixelify Sans + Rubik | Cozy isometric game HUD; `2px` ink outlines, Habbo window title bars, physical `3px` block press, recessed hotbar tray |
| [**Classic**](systems/classic/DESIGN.md) *(archive)* | Original baseline | Cream `#fffefb` / Coffee `#1a1210` / Electric Orange `#ff4f00` | Bricolage Grotesque + system-ui | Preserved original snapshot from earlier iterations |

## Repository Structure

```text
TORRES./
├── README.md                          # This index
├── FOUNDATION.md                      # Shared rules: 4 themes, WCAG AAA, spacing, elevation, motion, warnings, copy
├── foundation/
│   └── foundation.css                 # Shared spacing, motion, type scale, focus & reduced-motion CSS
├── LICENSE                            # MIT License (code, tokens, documentation)
├── NOTICE                             # Mark reservations and SIL OFL 1.1 font attributions
└── systems/
    ├── alpine-survey/
    │   ├── DESIGN.md                  # Self-contained agent spec (lintable)
    │   ├── tokens.css                 # 4 themes, radii, shadows, @font-face
    │   ├── fonts/                     # Self-hosted woff2 (latin + latin-ext)
    │   ├── licenses/                  # SIL OFL 1.1 license texts
    │   └── assets/                    # SVG marks
    ├── mediterranean-monograph/
    │   ├── DESIGN.md
    │   ├── tokens.css
    │   ├── fonts/
    │   ├── licenses/
    │   └── assets/
    ├── lab-instrument/
    │   ├── DESIGN.md
    │   ├── tokens.css
    │   ├── fonts/
    │   ├── licenses/
    │   └── assets/
    ├── diorama/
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
3. Because every system defines the exact same CSS variable names (`--canvas`, `--canvas-soft`, `--ink`, `--accent`, `--danger`, `--caution`, `--radius`, `--font-display`, …), shared patterns work across all systems.

### With AI coding agents

Each system ships a standalone `DESIGN.md` following the [`@google/design.md`](https://github.com/google-labs-code/design.md) specification, backed by [`FOUNDATION.md`](FOUNDATION.md) for cross-system invariants. Point your agent at `FOUNDATION.md` plus the relevant `systems/<name>/DESIGN.md`.

Validate every `DESIGN.md` in the collection:

```bash
for f in systems/*/DESIGN.md; do npx @google/design.md lint "$f"; done
```

## License

The code, tokens, and guides are MIT licensed (see [`LICENSE`](LICENSE)). Marks and wordmarks remain reserved, and all bundled fonts keep their SIL Open Font License 1.1 terms (see [`NOTICE`](NOTICE)).
