# Anti-AI Design Playbook

What makes a website look "AI-generated" has evolved through two distinct waves. Avoiding only Wave 1 causes agents to over-correct straight into Wave 2.

## The Two AI Waves to Reject

| Dimension | Wave 1 — Generic SaaS Slop (OpenAI / Tailwind default) | Wave 2 — "Anti-Slop" Monoculture (Claude / Anthropic look) | Human Art-Directed Craft |
| --- | --- | --- | --- |
| **Palette** | Pure `#ffffff` or `#0a0a0a` + indigo/violet (`#6366f1`, `#8b5cf6`) + cyan/pink gradients | Warm cream (`#f5f0e8`) + terracotta/pumpkin orange (`#d97757`, `#f97316`) + brown-charcoal | Anchored in a real physical material: mineral chalk + cobalt, limestone + olive-ink + carmine/azulejo, sea-chart parchment + petrol/brass, concrete + moss/citron |
| **Typography** | `Inter`, `Plus Jakarta Sans`, `Space Grotesk`, `Roboto` | `Instrument Serif`, `Fraunces`, `Bricolage Grotesque`, `Geist`, `JetBrains Mono` | Domain-matched foundry voices: `Archivo` / `Archivo Black`, `Alegreya`, `Schibsted Grotesk`, `Source Serif 4`, `B612`, `Barlow Condensed`, `Chivo Mono` |
| **Layout** | Centered hero + 3 equal rounded icon cards + bento boxes | Editorial hero + uppercase eyebrow kicker + `01 / 02 / 03` section numbers + pill tags | Structure derived from the content: exposed timetable grid, asymmetric print spread with marginalia, instrument deck, poster rail |
| **Monospace** | Rarely used or code-only | Used everywhere as "technical costume" (buttons, labels, badges, headings) | Strictly for real measurements, timestamps, coordinates, IDs, and code (`tabular-nums`) |
| **Micro-ornament** | Glow halos, glassmorphism `backdrop-filter`, gradient text | Fake `SYS:OK` / `LIVE ●` status pills, pulsing green dots, decorative corner brackets, `border-left` accent stripes on rounded cards | Real affordances only: live indicators backed by real state, double rules, plate captions, structural grid lines |
| **Textures** | Mesh gradients & radial spotlights | Heavy CSS noise / paper grain overlaid on everything | Flat reading/app grounds; structural texture *only* when native to the medium (e.g., workstation coordinate desktop, map tiles, subtle bathymetric contours) |

## Hard Craft Bans (Never Ship)

1. **No eyebrow kickers above headings.** Do not stack tiny uppercase tracked labels right above an `<h1>` or `<h2>`. Place metadata beside, below, or inside an explicit header rail or table column.
2. **No decorative section numbers** (`01`, `02`, `03`) unless sequence carries genuine operational meaning (like steps or timetable indices).
3. **No nested cards or symmetrical 3-card icon grids** as default page scaffolding. Separate sections with space first, then a soft surface panel, then a crisp `1px` rule.
4. **No one-sided accent bars on rounded boxes** (`border-left: 3px solid accent` on a rounded card). Use full borders, square/sharp framing, subtle surface tint, or a leading icon/label. (Warning callouts with a sharp vertical stripe + geometric warning icon are the only explicit exception.)
5. **No gradient text, neon halos, or decorative glassmorphism.** Depth comes from typography scale, crisp borders, and restrained elevation levels.
6. **No emoji or Unicode symbols as UI icons.** Draw crisp inline SVGs sharing one stroke weight and visual grid.
7. **No hard offset neobrutalist shadows (`4px 4px 0`)** outside a genuinely committed retro/game/poster world that documents the override explicitly.
8. **No "mixed middle ground."** Never blend two distinct cultural worlds together into a diluted compromise; commit cleanly to one provenance per project.

## How Human Design Experts Differ

- **Non-software references first:** Real designers pull proportion, ink temperature, and border geometry from transit signage, architectural monographs, archival maps, hardware front panels, museum posters, and print catalogs—never from Dribbble SaaS shots.
- **Tinted neutrals, never dead gray or default beige:** Match neutral temperature to the world (cool limestone/slate for civic/Swiss, olive-tinted limestone for Spanish ceramic, green-tinted parchment for sea charts, anodized warm-putty for hardware instruments).
- **One signature accent + one structural partner:** Resist rainbow palettes. Let one strong brand accent carry interaction and focus, supported by one mathematically verified secondary tone (`--chart-2` or framing partner like Azulejo Cobalt) for charts and accents.
- **Restraint on copy and chrome:** Sentence case, calm factual voice, zero hype exclamations, and balanced headings (`text-wrap: balance`).
