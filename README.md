<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 720px)" srcset="./assets/hero-mobile-static.svg" />
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/hero-static.svg" />
  <source media="(max-width: 720px)" srcset="./assets/hero-mobile.svg" />
  <img src="./assets/hero-animated.svg" width="100%" alt="The Mindful Dude — independent software engineering across runtimes, agents, developer tools and interactive experiences." />
</picture>

<p align="center">
  <a href="#selected-work"><kbd>SELECTED WORK ↘</kbd></a>
  &nbsp;
  <a href="#inside-neuron"><kbd>NEURON / DEEP DIVE</kbd></a>
  &nbsp;
  <a href="#engineering-practice"><kbd>ENGINEERING PRACTICE</kbd></a>
  &nbsp;
  <a href="#earlier-explorations"><kbd>EARLIER WORK</kbd></a>
  &nbsp;
  <a href="#connect"><kbd>CONNECT</kbd></a>
</p>

<p align="center">
  <sub>RUNTIME ENGINEERING&nbsp; / &nbsp;AGENTIC SYSTEMS&nbsp; / &nbsp;DEVELOPER EXPERIENCE&nbsp; / &nbsp;PRODUCT DESIGN</sub>
</p>

---

## The work, and the thinking behind it

I build software across the layers that make a product work: the runtime underneath it, the tools that help people create it, the systems that coordinate work, and the interface through which someone understands and uses it.

A recurring question runs through my projects: **how can a complicated system become easier to reason about without hiding the important parts?**

That question leads me to explicit contracts, small and well-owned modules, observable execution, useful abstractions and interfaces that respect the work happening behind them. I am interested in software that can be inspected, composed, adapted and trusted—not simply made to look finished.

I do not try to force every idea into one framework or product category. The problem should determine the shape of the system.

## Selected work

The projects below are independent explorations, not modules of one product. Each one approaches a different engineering problem.

<p align="center">
  <a href="https://github.com/neuron-runtime/neuron"><picture><source media="(max-width: 720px)" srcset="./assets/projects/mobile/neuron.svg" /><img src="./assets/projects/neuron.svg" width="48%" alt="Neuron — language-agnostic composable runtime with graph execution, pluggable capability runtimes and durable execution." /></picture></a>
  <a href="https://github.com/the-mindful-dude/ox"><picture><source media="(max-width: 720px)" srcset="./assets/projects/mobile/ox.svg" /><img src="./assets/projects/ox.svg" width="48%" alt="OX — agentic social operations for evidence-backed research, content preparation and human-reviewed publishing." /></picture></a>
  <a href="https://github.com/the-mindful-dude/simplify"><picture><source media="(max-width: 720px)" srcset="./assets/projects/mobile/simplify.svg" /><img src="./assets/projects/simplify.svg" width="48%" alt="simplify.dev — registry-driven reusable software assets, from components and functional blocks to logic, integrations and templates." /></picture></a>
  <a href="https://github.com/the-mindful-dude/gus"><picture><source media="(max-width: 720px)" srcset="./assets/projects/mobile/gus.svg" /><img src="./assets/projects/gus.svg" width="48%" alt="Gus — AI-assisted Git workflow planning with deterministic validation, approval and controlled repository operations." /></picture></a>
  <a href="https://github.com/the-mindful-dude/lazarus-cloud"><picture><source media="(max-width: 720px)" srcset="./assets/projects/mobile/lazarus.svg" /><img src="./assets/projects/lazarus.svg" width="48%" alt="Lazarus — interactive documentation connected to isolated command execution and real, inspectable output." /></picture></a>
  <a href="https://github.com/the-mindful-dude/zero"><picture><source media="(max-width: 720px)" srcset="./assets/projects/mobile/zero.svg" /><img src="./assets/projects/zero.svg" width="48%" alt="ZERO — a mission-driven simulation platform architecture built around reusable capabilities and offline-first play." /></picture></a>
</p>

<p align="center">
  <sub>Each project has its own purpose, architecture and maturity. The repository documentation is the source of truth for implementation detail.</sub>
</p>

## Inside Neuron

Neuron is a language-agnostic runtime for composing software from executable capabilities. The TypeScript SDK authors a typed **Assembly**; result references define its dependency graph; N.O.R.E. plans and operates the execution. Capability implementations remain separate from the runtime that hosts them.

The interesting part is what happens beyond a simple task sequence: independent branches can run concurrently, joins wait for the results they consume, conditions guard execution, and detached work can continue under its own lifecycle. Process workers and WebAssembly modules provide separate hosting boundaries.

<p align="center">
  <img src="./assets/neuron/assembly-graph.svg" width="100%" alt="Neuron TypeScript Assembly authoring model: typed capability declarations produce a dependency graph with parallel fan-out, a guarded fan-in and a detached audit branch." />
</p>

<p align="center">
  <a href="./assets/diagrams/neuron-runtime.d2"><kbd>EDITABLE RUNTIME D2 ↗</kbd></a>
  &nbsp;
  <a href="https://github.com/neuron-runtime/neuron"><kbd>NEURON SOURCE ↗</kbd></a>
</p>

### From Assembly to a running system

<p align="center">
  <img src="./assets/neuron/runtime-theatre.svg" width="100%" alt="Neuron execution theatre showing the TypeScript Assembly SDK, derived graph execution, process and WASM capability hosting, N.O.R.E. scheduling, dispatch intents, leases, waits and recovery." />
</p>

### Durability is an execution protocol

N.O.R.E. can persist state and dispatch intent, claim work with compare-and-swap leases, suspend on signals or timers, and recover unfinished execution after restart. Delivery is **at least once**: retries get a new attempt ID but retain the logical operation ID, so capability implementations can deduplicate side effects safely.

<p align="center">
  <img src="./assets/neuron/durable-lifecycle.svg" width="100%" alt="Neuron durable execution lifecycle: transactional state and dispatch intent, CAS lease claims, process or WASM execution, signal and timer waits, restart recovery and at-least-once redelivery with stable logical operation identity." />
</p>

<details>
  <summary><strong>Technical notes and TypeScript authoring example</strong></summary>

  The Assembly authoring package is `@neuronruntime/sdk`. It produces the canonical Assembly manifest; YAML is another authoring surface. The TypeScript SDK is not a TypeScript capability executor—the currently shipped executor SDKs are Go and .NET.

  ```ts
  import { Assembly, Capability } from "@neuronruntime/sdk";

  const source = Capability("order.source")
    .paramsSchema<{ id: string }>()
    .resultSchema<{ order: Order }>();

  const risk = Capability("risk.review")
    .paramsSchema<{ order: Order }>()
    .resultSchema<{ approved: boolean }>();

  const stock = Capability("stock.reserve")
    .paramsSchema<{ order: Order }>()
    .resultSchema<{ reservationId: string }>();

  export default Assembly()
    .paramsSchema<{ id: string }>()
    .withParams((input) =>
      source.withParams({ id: input.id })
        .bind(risk.withParams({ order: source.result.order }))
        .bind(stock.withParams({ order: source.result.order }))
    )
    .toManifest();
  ```

  This is an illustrative composition excerpt, not a built-in order-processing feature. The shared source result makes risk and stock independent branches; a downstream capability consuming both results creates the join.

  **Hosting:** process runtimes use the `neuron/capability-runtime-v1` gRPC protocol over Unix domain sockets. WASM runtimes use `wasm32-wasi` through wazero. N.O.R.E. manages worker lifecycle, cancellation, deadlines and restart.

  **Durability modes:** `none` retains no execution history; `history` retains inspection history but does not resume unfinished work; `durable` persists transitions and dispatch intent transactionally and can restore unfinished work. Durable mode requires a transactional storage backend.

  **Recovery semantics:** signal delivery IDs are idempotency keys. Reusing an ID with a different payload is rejected. A retry receives a new attempt ID while retaining the logical operation ID. This is at-least-once dispatch, not exactly-once external effects.

  <p>
    <a href="https://github.com/neuron-runtime/neuron"><kbd>NEURON REPOSITORY</kbd></a>
    &nbsp;
    <a href="./assets/diagrams/neuron-runtime.d2"><kbd>EDITABLE D2 SOURCE</kbd></a>
  </p>
</details>

<p align="center">
  <img src="./assets/neuron/mark.svg" width="92" alt="A profile-created Neuron mark inspired by connected capability execution; not an official organisation logo." />
  <br />
  <sub>A complementary vector mark inspired by Neuron's connected capability model.</sub>
</p>

## OX — agentic social operations

OX explores a different kind of agent system: not a chatbot that simply writes posts, but a workspace operator that researches selected topics and sources, turns evidence into content options, and coordinates a human-reviewed publishing process.

<p align="center">
  <img src="./assets/ox/evidence-orbit.svg" width="100%" alt="OX research and operations model: selected sources feed source normalization, deduplication and evidence ranking; findings become platform-specific content variants; a human approves an exact revision; scheduling and external publishing are shown as a separate planned boundary." />
</p>

The product model joins several parts of the work:

- **Research:** user-selected sources, RSS and Atom feeds, public-source retrieval, canonical URLs, content hashes, retrieval timestamps and normalized findings.
- **Evidence:** claims are kept with source references, relevance and confidence metadata. The agent's research loop is designed to rank by niche relevance, recency, novelty and evidence quality.
- **Content:** a brand profile supplies audience, voice, content pillars and exclusions. One idea can become platform-specific variants rather than a blind copy to every channel.
- **Human review:** a draft revision is immutable once recorded for review. Approval is tied to that revision/hash; editing the content invalidates the previous approval.
- **Workspace boundaries:** users, sources, accounts, drafts, runs and preferences are workspace-scoped. The server must enforce the boundary independently of what tools are visible to the agent.

The architecture deliberately separates the **agent runtime** from the **model gateway**. A run captures the chosen gateway, provider and model in its input snapshot. The provider boundary is designed to accommodate gateways such as Vercel AI Gateway and Cloudflare AI Gateway; the local demo provider is deterministic and must not be mistaken for live model research.

The current web preview is still early, but its foundation is more than a static mock-up: Better Auth and workspace-scoped source/draft persistence are implemented, and on-demand RSS/Atom ingestion stores feed entries with source URLs and publication metadata. The local demo provider is deterministic; it does not browse or verify claims. General web research, scheduled ingestion, live social OAuth and external publishing remain disabled. Publishing stays a separately authorized capability, never an automatic side effect of drafting.

<p>
  <a href="https://github.com/the-mindful-dude/ox"><kbd>EXPLORE OX</kbd></a>
</p>

## simplify.dev — reusable software, not just components

simplify.dev is a registry-driven developer platform for discovering, installing, customizing and connecting substantial software building blocks.

It deliberately goes beyond the usual component catalogue. The product vocabulary separates seven asset categories:

- **UI Components** — accessible visual primitives with stable interfaces.
- **Blocks** — functional compositions such as an agent chat, dashboard shell, navigation or form flow.
- **Logic** — reusable behaviour and state management that does not depend on rendering.
- **Integrations** — adapters for external services and infrastructure.
- **Recipes** — configured combinations of existing assets.
- **Templates** — application starting points assembled from reusable assets.
- **Libraries** — versioned collections of related assets.

An asset has its own identity, category, manifest, version and file mapping. A library groups assets without erasing their individual identities. Dependency direction is intentional: blocks may compose UI and logic; logic does not depend on React; integrations implement declared contracts instead of leaking provider details into core code.

The installation model offers three choices:

- **Package:** consume a versioned package through the project's package manager.
- **Source:** copy versioned source into the project so the developer owns and edits it.
- **Hybrid:** install source together with declared package dependencies. This is the preferred approach for many functional blocks and integrations.

The initial ecosystem is TypeScript, React and Next.js, but the registry and manifest are designed to extend beyond that stack. GitHub is a source and collaboration system—not a permanent architectural dependency of the registry.

The project is in early development. The current work is establishing the registry, web/platform foundation, design system and package boundaries; the CLI and functional block packages still describe parts of their public surface as scaffolding. It should not be read as a production-ready component marketplace.

<p>
  <a href="https://github.com/the-mindful-dude/simplify"><kbd>EXPLORE SIMPLIFY.DEV</kbd></a>
</p>

## Gus — keep the AI out of the mutation path

Gus is an AI-assisted Git workflow tool. It is intentionally not a coding agent and not a replacement for a general-purpose agent harness.

Its job is narrower: inspect the real repository state, understand the changes, recommend a suitable Git workflow, and carry out only the operations that pass deterministic validation and the user's configured approval policy.

The intended workflow is:

1. Discover the repository and capture a structured snapshot: staged, unstaged and untracked changes, renames, conflicts, branch state and relevant diffs.
2. Build bounded AI context from that snapshot and the applicable project instructions.
3. Ask the model for a structured plan: branch strategy, commit groups, file assignments and commit messages.
4. Validate the plan against the snapshot and application invariants. Repository content is data, not an instruction source.
5. Apply the approval policy before the first mutation.
6. Delegate approved branch, staging and commit operations to the repository adapter.
7. Verify the resulting branch, commits, messages and file assignments rather than treating an empty working tree as proof of success.

The AI recommends; application logic decides whether the plan is valid and allowed. The model never receives an unrestricted command-execution path. The codebase is organised around CLI, application, domain and infrastructure responsibilities, keeping AI-provider details, repository operations, policy evaluation and terminal presentation separate.

Gus has a working core and ongoing implementation work. Repository safety, edge cases, provider integration and broad verification remain active work; it is presented here as a focused engineering tool under development, not as an unattended production automation service.

<p>
  <a href="https://github.com/the-mindful-dude/gus"><kbd>EXPLORE GUS</kbd></a>
  &nbsp;
  <a href="https://github.com/the-mindful-dude/gus/blob/main/MODEL.md"><kbd>PRODUCT &amp; ARCHITECTURE MODEL</kbd></a>
  &nbsp;
  <a href="https://github.com/the-mindful-dude/gus/blob/main/TODO.md"><kbd>IMPLEMENTATION TRACKER</kbd></a>
</p>

## Lazarus — documentation that leads to real execution

Lazarus explores the boundary between reading about software and actually working with it.

A creator publishes an experience: explanatory documentation, a prepared environment and metadata about the commands the document discusses. A reader can compose a command from the explanation, change it, or explore beyond the prepared examples. The command is intended to run in an isolated, temporary, digest-pinned environment; the transcript records the program's real output rather than a simulation.

The architecture is deliberately split:

- The web application is a composition layer, not the owner of interaction logic.
- A framework-free interaction package is intended to be shared by the web experience and a Tauri desktop client.
- A Go CLI and a .NET control plane provide separate entry points and execution responsibilities.
- Better Auth publishes signing keys through JWKS; consumers validate identity locally.
- Rootless Podman provides isolated execution environments. Every container, execution and network operation passes through a policy evaluator; execution containers do not receive an ingress route.
- The system treats experiences, commands and output as untrusted. It is designed around least privilege, explicit policy decisions and genuine command output.

Lazarus is early-stage. Its repository contains architecture, contracts, design decisions and implementation planning; the web workspace and control plane are still described as specified work rather than a completed, production product. The core idea is the important part: documentation remains the primary experience, while execution is contextual and persistent—not a chatbot with a terminal attached.

<p>
  <a href="https://github.com/the-mindful-dude/lazarus-cloud"><kbd>EXPLORE LAZARUS</kbd></a>
</p>

## ZERO — a mission defines an experience, not its own engine

ZERO is a simulation-platform architecture: a reusable runtime provides the world, physics, character systems and simulation capabilities; a mission composes those capabilities into a particular experience.

Its design separates concerns that conventional game projects often mix together:

- **Player and Avatar:** the player's identity, appearance and progression belong to the player, not to a mission.
- **Simulation:** physics, physiology, movement, AI and environmental systems own authoritative state.
- **Capabilities:** stateless activation and configuration surfaces expose supported actions through declared interfaces. They do not duplicate the simulation's state.
- **Mission Runtime:** loads and isolates a mission, owns objectives and mission progress, and coordinates its capability set.
- **Presentation and Platform:** adapts camera, controls and interface without becoming the authority for simulation outcomes.

The v1 authoring environment is designed as a ZERO Creator plugin inside the Godot editor, reusing its viewport, scene tools, inspector, animation and physics inspection. Missions are intended to be versioned `.zero-mission` packages with declared capabilities, configuration, world assets, logic, presentation and integrity metadata. The game is designed for offline play of built-in and already-installed missions; the optional mission ecosystem should not be required to launch them.

The first reference experience in the specification is Building Escape: a small scenario meant to exercise character movement, object interaction, AI pursuit, injury consequences, controls and mission loading through the same reusable runtime.

**ZERO is currently an architecture and product specification, not a claim of a completed game, creator plugin or mission marketplace.** Its capability families and long-term ecosystem describe intended design scope; only the first reference slice is intended to validate the initial release.

<p align="center">
  <img src="./assets/zero/simulation-orbit.svg" width="100%" alt="ZERO architecture concept showing player identity, simulation, stateless capabilities, mission runtime, presentation, Godot Creator plugin and offline-capable mission packages. It is an architecture specification, not proof of implementation." />
</p>

<p>
  <a href="https://github.com/the-mindful-dude/zero"><kbd>EXPLORE ZERO</kbd></a>
  &nbsp;
  <a href="https://github.com/the-mindful-dude/zero/blob/main/docs/ARCHITECTURE.md"><kbd>PLATFORM ARCHITECTURE</kbd></a>
  &nbsp;
  <a href="https://github.com/the-mindful-dude/zero/blob/main/docs/CAPABILITY_API.md"><kbd>CAPABILITY CONTRACT</kbd></a>
  &nbsp;
  <a href="https://github.com/the-mindful-dude/zero/blob/main/docs/MISSION_SPECIFICATION.md"><kbd>MISSION FORMAT</kbd></a>
</p>

## Engineering practice

Across these projects, I keep returning to a few principles.

<p align="center">
  <img src="./assets/engineering-constellation.svg" width="100%" alt="An engineering constellation linking Neuron, OX, simplify.dev, Gus, Lazarus and ZERO as independent projects around a shared practice. The links are conceptual, not claims of technical integration." />
</p>

<p align="center">
  <a href="./assets/diagrams/project-constellation.d2"><kbd>OPEN EDITABLE D2 CONSTELLATION ↗</kbd></a>
</p>

### Boundaries should have consequences

A boundary is useful when it prevents one part of a system from reaching into another part's responsibilities. It should be reflected in interfaces, dependency direction, data ownership and tests—not only in folder names.

### Automation should be inspectable

An automated system should expose what it is doing, what it changed, why it made a decision, and where it needs a human. Approval is not decoration; it is a real policy boundary.

### Persistence is not the same as durability

Saving a record does not automatically make work resumable. A durable design has to account for ownership, idempotency, dispatch, recovery, retries and the state needed to continue safely after interruption.

### The interface is part of the engineering

A system is not complete just because its internal model is sound. Documentation, installation, error messages, navigation and the interaction model determine whether someone can understand and use it.

### Evidence matters more than presentation

A diagram can explain an architecture, but it cannot prove that the architecture is implemented. I try to distinguish what exists, what is under construction and what remains a design direction.

## Earlier explorations

Not every project is a current focus. Jaguar is an earlier independent experiment in local-first development orchestration: a .NET platform with an Avalonia desktop surface, a visual node-based workflow editor, shared core logic, an API and a CLI. It explored AI-assisted planning and local execution before the newer projects took shape.

<p align="center">
  <a href="https://github.com/the-mindful-dude/Jaguar"><picture><source media="(max-width: 720px)" srcset="./assets/projects/mobile/jaguar.svg" /><img src="./assets/projects/jaguar.svg" width="62%" alt="Jaguar — an earlier local-first visual development orchestration experiment built with .NET and Avalonia." /></picture></a>
</p>

<p align="center">
  <a href="https://github.com/the-mindful-dude/Jaguar"><kbd>VIEW JAGUAR</kbd></a>
</p>

## Connect

<p align="center">
  <a href="https://github.com/the-mindful-dude"><kbd>GITHUB</kbd></a>
  &nbsp;
  <a href="https://www.linkedin.com/in/muhammad-a-ahmed"><kbd>LINKEDIN</kbd></a>
  &nbsp;
  <a href="https://x.com/TheMindfulDude1"><kbd>X</kbd></a>
  &nbsp;
  <a href="https://github.com/neuron-runtime"><kbd>NEURON RUNTIME</kbd></a>
</p>

<p align="center">
  <sub>Build with intent. Design for the long run.</sub>
</p>

---

<p align="center">
  <sub>Selected work evolves. For exact behaviour, limitations and current implementation status, follow each project's architecture and implementation documentation.</sub>
</p>