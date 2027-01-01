---
name: design-world
description: >-
  Create bespoke, non-AI-looking visual design systems, color/type directions,
  and full-size interactive prototypes on demand for a specific project. Use
  when the user wants to design a new site or app look, explore original visual
  directions, avoid generic AI aesthetics, or craft a custom design system from
  scratch.
---

# Design World Builder

Craft a distinctive, human art-directed visual world tailored to a specific project—never a generic SaaS template and never a warmed-up "Claude orange" clone. Every design earns its palette, typography, and geometry from a real-world physical or cultural reference outside software UI, passes strict contrast and color-vision thresholds, and is proven in a full-size interactive prototype before production code is touched.

## Workflow

Follow these six phases in order. Do not skip Phase 4 (contrast & CVD verification) or Phase 5 (full-size interactive prototype).

### 1. Anchor the World Outside Software UI

Before choosing a single color or font, write a **3-line World Brief**:

1. **Physical/cultural provenance:** Name a concrete non-software artifact that genuinely fits the project (e.g., SBB railway timetables, Spanish tin-glazed *azulejo* street plaques, British Admiralty sea charts, Kunsthalle Zürich exhibition posters, alpine topographic maps, hardware front panels, archival monographs, tabletop isometric dioramas). Never cite "Linear", "Stripe", "Vercel", or "modern SaaS".
2. **Surface mode:** Pick one—`Operate` (apps, tools, dashboards), `Read` (editorial, docs, monographs), `Experience` (portfolios, galleries, showcases), or `Persuade` (landing pages).
3. **Physical use scene:** Who uses it and under what light? (e.g., bright outdoor daylight -> flat cool ground & generous touch targets; dark desk -> calm chassis contrast; cozy game -> tactile ink outlines and physical press feedback).

### 2. Enforce Anti-AI Guardrails

Read [references/anti-ai-playbook.md](./references/anti-ai-playbook.md) before selecting tokens or sketching layouts. Reject **both** AI waves:

- **Wave 1 (SaaS slop):** Indigo/purple accents (`#6366f1`, `#8b5cf6`), gradient hero text, glassmorphism blur cards, neon glow halos, symmetrical 3-column icon-card grids, `Inter` / `Plus Jakarta Sans` / `Space Grotesk`.
- **Wave 2 (Claude / "anti-slop" monoculture):** Warm cream (`#f5f0e8`) + terracotta/orange (`#d97757`, `#f97316`) + brown-charcoal ink, `Instrument Serif` / `Fraunces` / `Bricolage Grotesque` / `Geist`, uppercase eyebrow kickers above headings, fake `SYS:OK` status pills, decorative `01 / 02 / 03` section numbers, monospace used as UI costume, and one-sided accent bars on rounded cards.

If the brief explicitly calls for warm paper or red/orange, separate it cleanly from Wave 2 by pairing **non-brown ink** (e.g., olive-charcoal or Prussian slate), **vermilion/carmine/oxblood** instead of pumpkin/terracotta, and a second structural anchor (e.g., cobalt plaque framing or exposed `0px` railway grids).

### 3. Compose Palette, Typography & Surface Mechanics

Consult [references/archetypes-and-fonts.md](./references/archetypes-and-fonts.md) for proven non-cliché SIL OFL 1.1 pairings, tested archetypes, and provenance prompts.

- **Disciplined semantic palette:** Define **one** signature `--accent` + `--on-accent`, **tinted neutrals** (`--canvas`, `--canvas-soft`, `--surface-raised`, `--ink`, `--ink-muted`, `--hairline`, `--border`), **one** colorblind-safe `--chart-2` for data comparisons, and real semantic `--danger` / `--caution` tokens (never used for marketing).
- **Complete theme coverage:** Design `light` and `dark` together from the start—and include `hc-light` and `hc-dark` (WCAG AAA) when building a full design system. Never invent a color for only one theme.
- **Typography discipline:**
  - Pick 1–2 display/body families + 1 optional monospace family—all **SIL OFL 1.1** and self-hostable (`.woff2`, `latin` + `latin-ext`, zero third-party font CDNs in production).
  - **Strict mono rule:** Monospace is *only* for real measurements, timestamps, coordinates, tabular codes, and source code—never for ordinary UI labels or navigation.
  - Pixel fonts (if used in retro/game HUD worlds) must render at native grid multiples (e.g., `20px`, `24px`) so strokes never alias.
- **Structural texture only:** Keep reading and app grounds flat unless texture is physically structural to the world (e.g., faint workstation coordinate grid, subtle bathymetric contours, or real map tiles). Never layer noisy paper grain over forms or outdoor tools.
- **Icons:** Authored inline SVGs in one consistent stroke weight. Never emoji or Unicode glyphs as UI icons.

### 4. Verify Contrast & Color-Vision Safety Mathematically

Never eyeball contrast or colorblindness. Compute and verify every proposed palette against these exact thresholds before showing prototypes or shipping tokens:

| Check | Brand (`light` / `dark`) | High Contrast (`hc-light` / `hc-dark`) |
| --- | --- | --- |
| Text (`ink`, `ink-muted`, `link`, `accent`, `on-accent`, `chart-2`) | WCAG AA `>= 4.5:1` | WCAG AAA `>= 7.0:1` |
| Accent on canvas under **Protanopia** (Machado 2009) | `>= 4.5:1` | `>= 7.0:1` |
| Controls / hairlines / borders | `>= 3.0:1` (`border`) | `>= 3.0:1` (`hairline` & `border`) |
| Warning lines (`danger-line`, `caution-line`) | `>= 3.0:1` | `>= 4.5:1` |
| Chart pair (`--accent` vs `--chart-2`) across **Protanopia / Deuteranopia / Tritanopia** | `ΔE >= 28` (Machado 2009 linear-RGB -> CIE Lab) | `ΔE >= 28` |

Charts must also **dual-encode** series (solid vs. dashed stroke, distinct point markers, or grouped bars with direct labels) so every comparison stays readable even in grayscale.

### 5. Prove It in a Full-Size Interactive Prototype

Before modifying any application repository or committing system files, build a **full-width (`728px` desktop, fluid mobile) interactive HTML prototype** (never tiny thumbnail cards) so the user can feel real typography, rhythm, and scale:

1. **Real domain content:** Populate it with plausible project-specific data, working filters/tabs/selectors, and a real SVG chart or diagram—never lorem ipsum.
2. **Distinct layout per direction:** When exploring multiple directions, give each world a layout native to its provenance (e.g., an exposed timetable grid vs. an asymmetric editorial spread vs. a telemetry deck), never the same wireframe recolored.
3. **Built-in review controls:** Include `Light` / `Dark` switching plus an inline SVG linear-RGB Machado 2009 `Normal / Deutan / Protan / Tritan` vision simulator toggle.
4. **Visual QA before handoff:** Render screenshots of **every** direction and state, inspect them visually, and fix any text wrap, collision, dead whitespace, clipping, or console error before presenting to the user.

### 6. Ship Clean, Accessible Artifacts

Once the user picks and approves a direction:

- **Hard invariants to preserve:** WCAG AA/AAA contrast across all themes, self-hosted SIL OFL fonts (`licenses/` + attribution), explicit document `lang`, `font-variant-numeric: tabular-nums` on numeric columns, visible keyboard focus on every surface, hover states wrapped in `@media (hover: hover) and (pointer: fine)`, `prefers-reduced-motion` support, and zero emoji icons.
- **Document deliberate quirks:** Whenever the world uses specialized mechanics (e.g., `0px` exposed grids, `2px` ink outlines + physical block press, glove-sized touch targets, hatched title bars), document **what** the quirk is, **why** the world calls for it, and **how** accessibility is preserved.
- **Spec linting:** If outputting a `DESIGN.md`, validate it cleanly with `npx @google/design.md lint DESIGN.md`.
