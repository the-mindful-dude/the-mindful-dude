# Profile visual system

The profile uses a graphite and silver visual language with restrained, project-specific accents. The hero is intentionally preserved as the primary identity visual; the selected-work layout remains a responsive set of linked SVG project cards.

## Visual direction

- Graphite canvas and silver typography establish the shared visual system.
- Violet is reserved for Neuron and selected system-level emphasis.
- Project visuals use semantic accents: Neuron violet/ice, OX sea-glass teal, simplify.dev apricot, Gus aged brass, Lazarus mineral teal, ZERO simulation amber, Jaguar muted green.
- Visuals should depict the product's actual interface, artifact or environment. Avoid generic orbit motifs, decorative signal paths, and animated lines without an explicit semantic meaning.
- Animation is used only when it communicates an actual state change. The project card illustrations are static and readable at desktop and mobile sizes.
- Navigation and project actions use larger, high-contrast charcoal/lilac for-the-badge SVG controls so they remain distinct from the README canvas.

## Assets

- Hero files remain the responsive personal identity artwork, with static reduced-motion alternatives.
- `projects/*.svg` and `projects/mobile/*.svg` are the linked project cards. Each card now depicts a recognizable product surface: Assembly editor, OX operations workspace, software asset registry, Git inspection terminal, documentation plus isolated shell, ZERO simulation scene and Jaguar workflow editor.
- `neuron/assembly-graph.svg` pairs a TypeScript authoring view with the dependency graph derived from result references.
- `neuron/runtime-theatre.svg` depicts the runtime inspector, N.O.R.E. scheduler, process/WASM hosts and execution log.
- `neuron/durable-lifecycle.svg` shows the persisted dispatch, fenced lease, execution/wait and restart recovery protocol.
- `ox/evidence-orbit.svg` is retained at its existing path but now depicts an OX operations workspace: automations, monitors, run trace and human action gate.
- `zero/simulation-orbit.svg` is retained at its existing path but now depicts a Godot-style mission-authoring viewport and the separation between runtime-owned systems and mission-owned configuration.
- `engineering-constellation.svg` now presents five engineering principles as an editorial panel, not a network diagram.
- `diagrams/neuron-runtime.d2` is editable source for the semantic Assembly/runtime/durability model. Edges represent actual dependencies or state transitions; there are no animated pulses.
- `diagrams/project-constellation.d2` is retained as a filename for compatibility but now describes the five independent engineering principles without claiming project integration.

## Accessibility and responsive behavior

- Every SVG has a title and description; README image references have meaningful alt text.
- Project cards are linked images inside responsive `picture` elements, not tables.
- SVG text remains selectable only in the source; the README descriptions remain real Markdown text.
- Motion respects reduced-motion preferences in the hero assets. Product diagrams are static to preserve clarity.
- These visuals are explanatory concepts, not evidence that a planned feature is implemented. Follow each repository's architecture and implementation documentation for status.
