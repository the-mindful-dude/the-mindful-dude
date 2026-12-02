# Profile visual system

The profile uses a custom silver/chrome visual system with project-specific colour accents. The README itself stays native GitHub Markdown and supported HTML; all visual styling lives inside local SVG assets.

## Brand language

- Graphite canvas and soft silver chrome for the personal identity.
- Violet is reserved for systems, orchestration, and key interaction points.
- Project visuals receive their own secondary accent so the page does not collapse into a single monochrome tone:
  - Neuron: violet and ice silver.
  - OX: violet and sea-glass teal.
  - simplify.dev: cocoa / burnt apricot.
  - Gus: aged brass and pale amber.
  - Lazarus: mineral teal and cyan.
  - ZERO: warm brass and simulation amber.
- No external fonts, raster background services, scripts, inline README styles, or remote images are required.

## Assets

- `hero-animated.svg`, `hero-static.svg`, `hero-mobile.svg`, `hero-mobile-static.svg`: responsive identity mastheads with animated silver chrome and a reduced-motion alternative.
- `neuron/mark.svg`: a new profile illustration inspired by Neuron's capability-graph model. It is a complementary artwork, not a claim to reproduce the official organisation logo exactly.
- `neuron/runtime-theatre.svg`: custom animated architecture and terminal visual: TypeScript Assembly authoring, derived fan-out/fan-in, guarded dispatch, detached execution, build/resolve/freeze, worker hosting, dispatch intent, leases, waits, delivery and recovery.
- `diagrams/neuron-runtime.d2`: editable D2 source for the same conceptual topology, including animated connection pulses.
- `ox/evidence-orbit.svg`: research provenance, platform-specific drafts, revision-bound human approval and the explicit current boundary around external publishing.
- `zero/simulation-orbit.svg`: conceptual simulation ownership and mission composition, clearly labelled as an architecture/specification project.
- `engineering-constellation.svg`: a thematic map of independent projects.
- `projects/*.svg`: landscape project cards for larger displays.
- `projects/mobile/*.svg`: compact, portrait project art selected through `<picture>` on narrow screens.

## Re-rendering D2

Install the D2 CLI, then use:

```bash
d2 assets/diagrams/neuron-runtime.d2 assets/neuron/neuron-runtime-d2.svg
d2 assets/diagrams/project-constellation.d2 assets/engineering-constellation-d2.svg
```

D2 supports animated connections on a single board with `icon.style.animated`, and animated multi-board SVG/GIF exports through `vars.d2-config.animate-interval`. Animation remains an alpha feature in D2's current documentation. The README's main Neuron SVG is an independently authored rendering so it can present the TypeScript console, graph semantics and durability lifecycle together in one controlled composition.

## Accessibility and mobile

- Hero offers a dedicated mobile layout and a static reduced-motion alternative.
- SVGs contain titles and descriptions; README image references contain meaningful alt text.
- Project cards are inline-linked images rather than Markdown layout tables, so they can wrap naturally on narrow screens.
- README text is not embedded in image-only panels; project explanations remain selectable text.
- The diagrams are conceptual visual explanations and must be read alongside the linked authoritative project documentation.
