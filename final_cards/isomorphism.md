# Domain-to-Architecture Isomorphism

**Theme:** Architecture Styles
**Tier:** All tiers

## Principle

Selecting an architecture by matching architectural characteristics (non-functional requirements) alone is necessary but insufficient — the shape of the chosen architecture must also match the shape of the problem domain. Domain-to-architecture isomorphism (Greek: *isos* = equal, *morphe* = form) asks: how closely does the structure and coupling topology of the architecture mirror the structure and coupling topology of the problem?

## When to apply

Apply this check every time you commit to or validate an architecture style — at greenfield design, at first signs of architectural pain (e.g. a distributed monolith emerging, teams constantly stepping on each other), or whenever the business domain shifts meaningfully. The trigger pattern: you have identified candidate architectures via characteristics matching but have not yet verified that the domain's coupling shape fits.

## Example

A system requires high agility, fast deployability, and aggressive scalability. Characteristics matching points confidently to microservices. But the domain has high functional cohesion — nearly every business request spans all functions together. The microservices shape (single-purpose functions, each owning its own data, deployed independently) is a square peg in a round hole: all services must coordinate on every call, producing a distributed monolith and an epic failure. Service-based architecture (well-defined independent domains deployed as separate coarse-grained units) better contains that cohesion within a single service boundary while still preserving agility and evolvability. Separately, a "Where's My Fluffy?" lost-pet app has low budget, low complexity, and is fundamentally an integration problem (Google Maps, PayPal, Instagram, Google Ads). The domain shape is a low-cost core with pluggable external adapters — a direct match for microkernel (plugin) architecture, where each integration is a plugin and the core can use a simple layered structure.

## Trade-off

Matching shape costs you option value: you may discard a technically superior architecture (better scalability ceiling, finer-grained deployability) because it is the wrong shape for today's domain. Conversely, ignoring shape to chase characteristics produces coupling failures that are expensive to unwind — you pay coordination tax on every feature. The extra step is also not a one-time gate: business domains drift, coupling patterns change as a product matures, so shape-fit must be re-evaluated continuously. There is also a discovery cost: identifying the true shape of a domain (especially hidden coupling like high functional cohesion) requires domain knowledge that may not surface from requirements alone.

## Heuristic

**All tiers:** Before finalizing an architecture style, explicitly draw (or describe) the coupling topology of your domain and compare it to the known shape of the candidate architecture.

**Small (homelab/local):** Prefer monolithic shapes (layered or modular monolith) by default; their shapes fit small, low-budget, low-team-count domains. Distributed shapes are almost always a mismatch here — cost and simplicity dominate.

**Medium (POC/internal/small-audience):** Match on both characteristics and domain partitioning granularity. If the domain has coarse-grained, well-separated domains, service-based is the right distributed shape before jumping to microservices. If the domain is integration-heavy with swappable external dependencies, consider microkernel.

**Big (enterprise):** Characteristics matching is table stakes. Invest in explicit domain coupling analysis (e.g. bounded context mapping via DDD) before selecting a distributed shape. Microservices shape requires genuinely independent, low-cohesion functions owning their own data; high cross-function cohesion is a disqualifier. Continuously measure shape-fit as the system evolves.

## Agent-build note

An AI coding agent is the sole builder and has no persistent memory of the domain's coupling topology across sessions. Record the domain shape analysis — the coupling topology and the shape-fit rationale — in `CLAUDE.md` as a first-class architectural decision, not just in an ADR that the agent may never retrieve. Use a fitness function (e.g. a Bash-run dependency-graph check or module-boundary lint rule enforced in CI) to detect when the implemented coupling topology drifts from the chosen architecture's shape — the agent cannot reason about accumulated drift across sessions. For monolithic shapes (layered, modular monolith, microkernel) this is straightforward: enforce module boundaries with static analysis (e.g. ArchUnit, Dependency Cruiser). For distributed shapes, a coupling-surface test (contract tests + import boundary checks per service) makes the shape invariant machine-verifiable rather than convention-dependent, which is critical when the agent makes fast sweeping changes across the codebase.
