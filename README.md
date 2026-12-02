<picture>
  <source media="(max-width: 720px)" srcset="./assets/hero-mobile.svg" />
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/hero-static.svg" />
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
  <a href="https://github.com/neuron-runtime/neuron"><img src="./assets/projects/neuron.svg" width="48%" alt="Neuron — language-agnostic composable runtime with graph execution, pluggable capability runtimes and durable execution." /></a>
  <a href="https://github.com/the-mindful-dude/ox"><img src="./assets/projects/ox.svg" width="48%" alt="OX — agentic social operations for evidence-backed research, content preparation and human-reviewed publishing." /></a>
  <a href="https://github.com/the-mindful-dude/simplify"><img src="./assets/projects/simplify.svg" width="48%" alt="simplify.dev — registry-driven reusable software assets, from components and functional blocks to logic, integrations and templates." /></a>
  <a href="https://github.com/the-mindful-dude/gus"><img src="./assets/projects/gus.svg" width="48%" alt="Gus — AI-assisted Git workflow planning with deterministic validation, approval and controlled repository operations." /></a>
  <a href="https://github.com/the-mindful-dude/lazarus-cloud"><img src="./assets/projects/lazarus.svg" width="48%" alt="Lazarus — interactive documentation connected to isolated command execution and real, inspectable output." /></a>
  <a href="https://github.com/the-mindful-dude/zero"><img src="./assets/projects/zero.svg" width="48%" alt="ZERO — a mission-driven simulation platform architecture built around reusable capabilities and offline-first play." /></a>
</p>

<p align="center">
  <sub>Each project has its own purpose, architecture and maturity. The repository documentation is the source of truth for implementation detail.</sub>
</p>

## Inside Neuron

Neuron is the project that most directly explores my interest in runtime architecture.

It is a language-agnostic runtime for composing and operating software from executable capabilities. An **Assembly** defines the capabilities in a system and the relationships between them. A **Capability** declares a contract. A **Capability Runtime** supplies the machinery that executes it. The runtime can schedule and connect those capabilities without needing to understand their business logic.

That distinction is fundamental: composition describes what connects; capability implementations decide what the work means; runtime providers decide how the work is hosted.

### A system, not a linear workflow

<p align="center">
  <img src="./assets/neuron/runtime-theatre.svg" width="100%" alt="Neuron execution theatre: a TypeScript Assembly SDK excerpt defines typed capabilities; a graph fans out from a source into parallel risk and inventory branches, joins at a guarded fulfilment operation and detaches an audit child. Below, build and module resolution lead to the N.O.R.E. runtime, provider execution, persisted dispatch intents, CAS leases, signal and timer waits, recovery and at-least-once resumption." />
</p>

The visual above brings several parts of Neuron together. It is a conceptual walkthrough of the documented execution model, not a claim that every example capability shown is shipped as a built-in.

### Author an Assembly in TypeScript

The TypeScript authoring surface is `@neuronruntime/sdk`. Its job is to describe the composition and produce the canonical Assembly manifest. YAML is also a first-class authoring surface; another language can participate by producing that same manifest.

The TypeScript SDK is the **Assembly authoring SDK**. It is distinct from a capability executor SDK. Neuron currently ships executor SDKs for Go and .NET; there is no TypeScript capability executor SDK.

An Assembly's identity—its name and version—belongs in `neuron.config.*`, not in the composition source. Result references express dependencies, so the compiler can derive the execution graph from the data that one capability needs from another.

<details>
  <summary><strong>Open the TypeScript Assembly SDK walkthrough</strong></summary>

  A typical project begins with `neuron.config.json`, an `assembly.ts` entry point and the SDK dependency. The assembly declares typed inputs and results, then composes capabilities by referencing the results they consume.

  ```ts
  import { Assembly, Capability } from "@neuronruntime/sdk";

  const order = Capability("order.source")
    .paramsSchema<{ id: string }>()
    .resultSchema<{ order: Order }>();

  const risk = Capability("risk.review")
    .paramsSchema<{ order: Order }>()
    .resultSchema<{ approved: boolean }>();

  const stock = Capability("stock.reserve")
    .paramsSchema<{ order: Order }>()
    .resultSchema<{ reservationId: string }>();

  const fulfilment = Capability("fulfilment.dispatch")
    .paramsSchema<{
      approved: boolean;
      reservationId: string;
    }>();

  export default Assembly()
    .paramsSchema<{ id: string }>()
    .withParams((input) =>
      order.withParams({ id: input.id })
        .bind(risk.withParams({ order: order.result.order }))
        .bind(stock.withParams({ order: order.result.order }))
        .bind(fulfilment.withParams({
          approved: risk.result.approved,
          reservationId: stock.result.reservationId
        }))
    )
    .toManifest();
  ```

  This is an illustrative composition excerpt: `Order` is an application-defined type and the capability names represent an example system. The important detail is the dependency shape. Risk and stock both consume the source result, so those branches can run concurrently. Fulfilment consumes both branch results, so it forms a fan-in join.

  <p>
    <a href="https://github.com/neuron-runtime/neuron/blob/main/docs/GETTING_STARTED.md"><kbd>GETTING STARTED</kbd></a>
    &nbsp;
    <a href="https://github.com/neuron-runtime/neuron/blob/main/packages/assembly-sdks/typescript/README.md"><kbd>TYPESCRIPT SDK REFERENCE</kbd></a>
  </p>
</details>

### What the runtime actually does

An Assembly is more expressive than a sequence of tasks:

- **Derived fan-out:** independent capabilities that reference the same result become parallel branches. No separate `Parallel()` helper is required.
- **Fan-in joins:** a capability can consume results from multiple upstream capabilities. The runtime waits for the required inputs before scheduling the join.
- **Conditional bindings:** a binding can carry a CEL condition and a diagnostic message. The compiler preserves the condition; the runtime evaluates it as part of execution.
- **Detached execution:** a capability can use `execution.mode: "detach"`. It and its downstream scope become a separately tracked child execution that may outlive the parent. The parent does not wait for that child to finish.
- **Timeouts and retries:** capability runtime configuration can bound an invocation and define fixed or exponential backoff. Runtime policy remains separate from the business input sent to a capability.

The system therefore models relationships and execution semantics, not just a diagram that happens to run from left to right.

### Capability hosting is a separate boundary

Neuron keeps the logical capability independent from the process that executes it. The runtime resolves a declared capability-runtime artifact, verifies and installs it, then freezes its exact identity into the registered Assembly.

There are two first-class external hosting boundaries:

- **Process runtime:** long-lived worker processes use the `neuron/capability-runtime-v1` gRPC protocol over a Unix domain socket. N.O.R.E. owns worker startup, handshake, health checks, worker reuse, cancellation, deadlines, shutdown and restart.
- **WebAssembly runtime:** `wasm32-wasi` modules run through the embedded wazero runtime. The JSON-over-stdio protocol keeps the module boundary language-neutral; each invocation receives a fresh module instance while compiled modules can be cached and reused.

Neuron also provides in-process built-ins: `neuron:core:set`, `neuron:core:http`, `neuron:core:command` and `neuron:core:filesystem`. These are not generic escape hatches. The HTTP runtime applies address and redirect protections; command execution passes an executable and arguments separately rather than invoking a shell, confines the working directory and environment, and terminates the process group on cancellation; filesystem access is read-only and root-confined.

The runtime boundary is a protocol and a lifecycle contract—not a commitment to one implementation language.

### Durability is part of execution semantics

N.O.R.E. distinguishes execution history from the ability to resume unfinished work. Its deployment-level durability policy has three modes:

- **None:** no execution or event history is retained beyond live in-memory observation.
- **History:** history is retained for inspection, but unfinished work is not resumed after restore. This is the default.
- **Durable:** execution transitions and dispatch intent are persisted transactionally; unfinished work can be restored and resumed from its last committed state. This mode requires a transactional storage backend.

The durable path is more than saving a snapshot. When work becomes ready, the engine records a dispatch intent. Consumers claim work through a compare-and-swap operation with an owner and lease expiry. The instance-scoped reconciler publishes ready work; failed publication leaves the intent discoverable for another pass.

A capability may suspend on a **signal** or **timer** rather than complete. The wait, deadline and delivery metadata are persisted. A signal delivery has a caller-supplied `deliveryId` that acts as an idempotency key; replaying the same delivery does not create another transition, while reusing the identifier with a different payload is rejected. Durable instances poll due timers and deadlines and reconcile ready dispatch intents. On recovery, Neuron restores the pinned Assembly artifact, completed work, joins, detached executions and outstanding waits.

A resumed or retried call receives a **new attempt ID** while retaining the **logical operation ID**. Capability implementations must deduplicate side effects using the logical operation ID together with the delivery ID—not the attempt ID. This is an **at-least-once dispatch guarantee**, not a promise of exactly-once external effects.

Live state transitions are also observable: N.O.R.E. exposes WebSocket event streaming and an SSE alternative, with persisted event history used to reconcile gaps between live delivery and asynchronous persistence.

<p align="center">
  <a href="https://github.com/neuron-runtime/neuron"><kbd>NEURON REPOSITORY</kbd></a>
  &nbsp;
  <a href="https://github.com/neuron-runtime/neuron/blob/main/docs/ARCHITECTURE.md"><kbd>FULL ARCHITECTURE</kbd></a>
  &nbsp;
  <a href="https://github.com/neuron-runtime/neuron/blob/main/docs/MODULES.md"><kbd>MODULES &amp; RUNTIMES</kbd></a>
  &nbsp;
  <a href="./assets/diagrams/neuron-runtime.d2"><kbd>EDITABLE D2 SOURCE</kbd></a>
</p>

<p align="center">
  <img src="./assets/neuron/mark.svg" width="106" alt="A profile-created Neuron mark: a central execution point with branching capability connections." />
  <br />
  <sub>A complementary vector mark created for this profile, inspired by Neuron's connected capability model; it is not presented as a reproduction of the official organisation logo.</sub>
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

The architecture deliberately separates the **agent runtime** from the **model gateway**. A run captures the chosen gateway, provider and model in its input snapshot. Vercel AI Gateway and Cloudflare AI Gateway adapters are part of the current integration design; the local demo provider is deterministic and must not be mistaken for live model research.

The current implementation is still early. Workspace/authentication and persisted research/content structures are being built, and RSS/Atom ingestion is part of the working foundation. The demo execution path is not a live research model. External social OAuth, scheduled background execution and real external publishing are not enabled. Publishing remains a separately authorized capability, never an automatic side effect of drafting.

<p>
  <a href="https://github.com/the-mindful-dude/ox"><kbd>EXPLORE OX</kbd></a>
  &nbsp;
  <a href="https://github.com/the-mindful-dude/ox/blob/main/docs/AGENT-RUNTIME.md"><kbd>AGENT RUNTIME</kbd></a>
  &nbsp;
  <a href="https://github.com/the-mindful-dude/ox/blob/main/docs/SECURITY.md"><kbd>SECURITY MODEL</kbd></a>
  &nbsp;
  <a href="https://github.com/the-mindful-dude/ox/blob/main/docs/DATA-MODEL.md"><kbd>DATA MODEL</kbd></a>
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
  &nbsp;
  <a href="https://github.com/the-mindful-dude/simplify/blob/main/docs/architecture/product-scope.md"><kbd>PRODUCT SCOPE</kbd></a>
  &nbsp;
  <a href="https://github.com/the-mindful-dude/simplify/blob/main/docs/architecture/ADR-020-cocoa-burnt-apricot-design-system.md"><kbd>DESIGN SYSTEM DECISION</kbd></a>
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
  &nbsp;
  <a href="https://github.com/the-mindful-dude/lazarus-cloud/blob/main/CORE_EXPERIENCE.md"><kbd>INTERACTION DESIGN</kbd></a>
  &nbsp;
  <a href="https://github.com/the-mindful-dude/lazarus-cloud/blob/main/docs/architecture.md"><kbd>ARCHITECTURE</kbd></a>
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
  <a href="https://github.com/the-mindful-dude/Jaguar"><img src="./assets/projects/jaguar.svg" width="62%" alt="Jaguar — an earlier local-first visual development orchestration experiment built with .NET and Avalonia." /></a>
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