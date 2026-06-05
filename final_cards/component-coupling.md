# Component Coupling

**Theme:** Coupling & Modularity
**Tier:** All tiers

## Principle
Component coupling measures the extent to which modules know about each other's existence, contracts, or internals. There are three types — afferent (fan-in: who depends on you), efferent (fan-out: who you depend on), and temporal (implicit ordering or transactional dependencies with no visible static link) — and four levels ranging from pathological (tightest) through external and control to data coupling (loosest). Every "-ility" — modularity, reliability, scalability — degrades as coupling tightens.

## When to apply
Reach for this analysis whenever you add a dependency between two modules, change an interface or data schema, introduce a shared database or protocol, or diagnose why a "safe" internal change broke something unexpected. Also apply it before extracting a service: if temporal coupling exists, splitting will not decouple the system, it will only hide the coupling.

## Example
A REST-based microservice system illustrates external coupling: services B, C, and D all call service A over REST. When service A switches its endpoints to SOAP, every consumer breaks simultaneously — and the author of A likely does not know all callers. Adding an integration hub (ESB, Apache Camel, Spring Integration) inserts an abstraction layer that absorbs the protocol change, shielding consumers. Contrast this with pathological temporal coupling: component B's internal business-rule rearrangement silently breaks component C with zero static dependency shown in any dependency-analysis tool (NDepend, JDepend, XRay), making the failure nearly invisible until a regression test catches it — if one exists.

## Trade-off
Looser coupling improves independent deployability and change isolation but adds indirection (adapters, integration hubs, separate operation endpoints) that increases the number of moving parts, surface area to read, and latency. Data coupling is the loosest static form, yet a silent schema change still propagates breakage to every consumer of that shared context. Temporal coupling is the most insidious trade-off: it looks free on a dependency graph but imposes ordering or transactional constraints that become operational landmines. Addressing control coupling by splitting a "save-with-flag" operation into discrete insert/update/delete operations is low-cost but multiplies the API surface.

## Heuristic
Treat coupling level as a first-class architectural measurement, not a code-quality nicety.

- **Small (homelab/local):** Single-process, so pathological and temporal coupling are survivable — but still name your internal boundaries and avoid shared mutable state so future extraction is possible.
- **Medium (POC/internal/small-audience):** Eliminate pathological coupling entirely; tolerate data coupling inside a service boundary; flag external coupling at service edges and add a thin adapter so protocol changes do not ripple.
- **Big (enterprise):** All four levels must be explicitly tracked and governed. Insert integration hubs at external-coupling points. Enforce control-coupling elimination (no operation-flag parameters) via API review gates. Audit temporal coupling before any service decomposition initiative.

## Agent-build note
Pathological and temporal coupling are particularly dangerous for an agent builder because dependency-analysis tools will report zero static coupling, giving a false green signal. Encode coupling constraints as enforced mechanisms, not conventions: add lint rules or fitness functions (run via Bash in CI) that ban operation-flag parameters, forbid cross-module internal imports, and verify schema-change backward-compatibility. Because agents recover intent by reading the repo, annotate every integration-hub entry point and every temporal dependency with inline rationale (or an ADR) — this doubles as agent context in future sessions. Keep module boundaries narrow enough that a change fits in one context window (favor high afferent / low efferent design), and place coupling-level metrics (fan-in, fan-out counts) in CLAUDE.md so the agent can reason about blast radius before making a sweeping refactor.
