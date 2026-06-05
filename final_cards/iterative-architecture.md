# Iterative Architecture

**Theme:** Decisions & Governance
**Tier:** All tiers

## Principle
Architecture must continuously evolve as business requirements change; unlike physical buildings, software systems must be malleable. Start with a "naive architecture" (the best design possible given known knowns), then iterate as new requirements emerge — but always plan architectural capabilities upfront, because you cannot let them emerge the way behavior can.

## When to apply
Apply any time the system is growing, migrating, or changing scope: greenfield projects where requirements will evolve during delivery; brownfield systems requiring migration (e.g., monolith-to-microservices); or any moment a new requirement challenges an architectural characteristic (scalability, evolvability, responsiveness) that the current structure cannot support without significant overhaul.

## Example
A team starts a greenfield service with a modular monolith — the naive architecture based on known requirements. Six months in, two domains need independent scaling. Rather than a big-bang rewrite, they iteratively extract those two domains into services, leaving the rest as-is. In a brownfield case, a layered monolith begins a strangler-fig migration to service-based architecture: one bounded context per sprint, each extraction validated before the next begins.

## Trade-off
Iterative architecture requires upfront planning of architectural characteristics (the capabilities the system must have), not just features. Skipping that planning produces fragile increments — you risk building a "roller skate" when you needed a "truck," since a roller skate cannot be incrementally grown into a truck. The competing force is over-engineering: planning too many capabilities speculatively. Distributed styles (microservices, event-driven, space-based) are far more amenable to iterative evolution than monolithic styles (layered, modular monolith), but they carry higher operational complexity from day one.

## Heuristic
Plan architectural characteristics first; iterate everything else.

- **Small (homelab/local):** Start with the simplest architecture that has the right capabilities for the known problem; iterate the design freely. Architectural re-platforming is rarely worth it at this scale.
- **Medium (POC/internal/small-audience):** Use a naive architecture that explicitly names the 2-3 characteristics that matter (e.g., "modifiability and testability"). Revisit and adjust the architecture at each significant scope change; prefer modular monolith as the base for easy future extraction.
- **Big (enterprise):** Treat iterative architecture as a first-class practice. Greenfield: use component-based thinking to evolve the architecture during build. Brownfield: plan decomposition milestones, validate each increment before the next, and prefer distributed styles that support evolutionary change natively.

## Agent-build note
An AI coding agent amplifies the value of iterative architecture and sharpens its risks. Because the agent starts each session with no remembered context, the "naive architecture" and its documented rationale must live in `CLAUDE.md` and ADRs — not in a team's heads. Every planned architectural characteristic should be encoded as a fitness function (a Bash-executable gate in CI) so the agent can verify it has not been violated after an iterative change, without needing to reason about the whole system. For brownfield migrations, scope each extraction to a single bounded context per agent run; bounded, independently verifiable increments limit blast radius and keep the context window manageable. Enforce architectural seams with module/package boundaries and import-lint rules the agent cannot silently bypass. Emergent capabilities (e.g., "we'll add auth later") are especially dangerous in agent-built systems: the agent will not remember the deferred intent, so every required capability must be either present or tracked as an explicit open task in `CLAUDE.md`.
