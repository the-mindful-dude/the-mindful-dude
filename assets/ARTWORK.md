# Profile visual system

The profile uses a graphite and silver visual language with restrained, project-specific accents. The hero remains the primary personal identity visual; selected work is presented through responsive, linked SVG project cards.

## Visual direction

- Graphite canvas and silver typography establish the shared visual system.
- Violet is reserved for Xiron and selected system-level emphasis.
- Project visuals use semantic accents: Xiron violet/ice, OX sea-glass teal, simplify.dev apricot, Gus aged brass, Lazarus mineral teal, ZERO simulation amber, Jaguar muted green.
- Visuals depict a product's actual interface, artifact or environment. Avoid generic orbit motifs, decorative signal paths and animated lines without an explicit semantic meaning.
- Animation is used only when it communicates an actual state change. Project cards remain static and readable at desktop and mobile sizes.
- Navigation and project actions use a consistent, high-contrast charcoal/lilac treatment.

## Assets

- Hero files remain the responsive personal identity artwork, with static reduced-motion alternatives.
- `projects/*.svg` and `projects/mobile/*.svg` are linked project cards. Each card depicts a recognizable product surface: Xiron Assembly editor and execution inspector, OX operations workspace, software asset registry, Git inspection terminal, documentation plus isolated shell, ZERO simulation scene and Jaguar workflow editor.
- `xiron/assembly-graph.svg` pairs the `@xiron/sdk` TypeScript authoring surface with the dependency graph derived from result references.
- `xiron/runtime-theatre.svg` depicts the Xiron project runtime inspector, process and WebAssembly workers, and execution log.
- `xiron/durable-lifecycle.svg` shows persisted dispatch, fenced lease claims, execution or wait, and restart recovery.
- `xiron/mark.svg` is a profile-created visual mark, not an official organization logo.
- `ox/evidence-orbit.svg` depicts an OX operations workspace: automations, monitors, run trace and human action gate.
- `zero/simulation-orbit.svg` depicts a mission-authoring viewport and the separation between runtime-owned systems and mission-owned configuration.
- `engineering-constellation.svg` presents engineering principles as an editorial panel, not a network diagram.
- `diagrams/xiron-runtime.d2` is editable source for the Xiron Assembly, execution and durability model. Edges represent actual dependencies or state transitions; there are no decorative pulses.
- `diagrams/project-constellation.d2` remains a compatibility filename for the five independent engineering principles; it does not claim that the projects are integrated.

## Accessibility and responsive behavior

- Every SVG has a title and description; README image references have meaningful alt text.
- Project cards are linked images inside responsive `picture` elements, not tables.
- Motion respects reduced-motion preferences in the hero assets. Product diagrams use animation only for meaningful execution or state changes.
- These visuals are explanatory concepts, not evidence that a planned feature is implemented. Follow each repository's architecture and implementation documentation for status.
