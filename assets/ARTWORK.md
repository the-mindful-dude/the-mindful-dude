# Profile artwork

This directory contains the visual assets used by the profile README.

- `hero-animated.svg` — desktop masthead with declarative SVG motion (SMIL), without JavaScript or external resources.
- `hero-static.svg` — reduced-motion fallback with the same desktop composition.
- `hero-mobile.svg` — compact mobile masthead.
- `engineering-map.svg` — static overview of four independent projects.
- `process-loop.svg` — animated engineering heuristic: understand, model, build, validate.
- `neuron-architecture.svg` — custom rendering of the documented Neuron execution model.
- `projects/*.svg` — visual project cards.
- `diagrams/*.d2` — editable D2 sources; connection icons are configured for animation in D2's SVG exporter.

## Editing rules

1. Keep artwork self-contained. Do not add remote fonts, images, scripts, or external stylesheets.
2. Use SVG for crisp vector artwork and GIF/video when motion must be consistent in clients that do not animate SVG images.
3. The README uses `<picture>` to provide a mobile composition and a reduced-motion desktop fallback.
4. The ecosystem map is conceptual; it does not imply technical integration between projects.
5. Keep image alt text meaningful and test at narrow viewport widths.

## Rendering D2 sources

Install the D2 CLI and render a source file with:

```bash
d2 assets/diagrams/engineering-ecosystem.d2 assets/engineering-map.svg
d2 assets/diagrams/neuron-execution.d2 assets/neuron-architecture.svg
```

The committed SVG files are custom-designed README presentations. Re-rendering directly from D2 will produce a D2-native layout and can preserve D2's animated connection icons.
