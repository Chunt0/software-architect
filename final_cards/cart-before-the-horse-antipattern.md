# Cart Before the Horse Anti-Pattern

**Theme:** Anti-Patterns
**Tier:** All tiers

## Principle

Committing to an architecture style before gathering any business requirements or understanding the nature of the system is the cart before the horse anti-pattern. The architecture must be driven by extracted business needs — time constraints, integration complexity, deployment simplicity, data volume — not by trend, familiarity, or reflexive defaults like "microservices, of course." Architectural decisions need a justification, not just a preference.

## When to apply

Reach for this check at the moment any architecture style is named before the system's business drivers have been articulated. Triggers: a stakeholder asks "what architecture should we use?" and an answer comes back without a discovery conversation; an existing greenfield project already has an architecture committed in CLAUDE.md or an ADR before any requirements exist; or a refactoring proposal names a target style (e.g., migrate to microservices) without a characteristics-first comparison against the current style.

## Example

A product owner needs an inventory-management system that monitors orders, optimizes stock using ML, and must be delivered before peak season — six weeks away. The reflexive answer is microservices. But extracting the actual drivers — backend/batch processing, large data volume, heavy integration with four existing systems (ordering, replenishment, reporting dashboard, order archive), and a six-week deadline — reveals that simplicity and integration support matter most. Scoring candidate styles against those characteristics (using a 1–5-star fitness matrix) shows that a microkernel (plug-in architecture) architecture fits better than microservices: the core system holds all ML/analytics logic against a large database, and each external system gets a thin plug-in adapter. Adding a future integration is just a new plug-in — no distributed-systems overhead, and deliverable in the available time.

## Trade-off

Choosing the architecture up front without requirements is fast in the short term and costly everywhere else: rework when the chosen style fights the actual workload, unnecessary operational complexity (e.g., distributed-systems overhead when a monolith would do), and missed simplicity that slows delivery. The cost of the discovery conversation is low; the cost of undoing a mis-fit architecture after implementation has begun is high. The trade-off is a small up-front investment in requirements elicitation against potentially catastrophic downstream re-architecture.

## Heuristic

No architecture decision record (ADR) should name a style before at least the top business drivers (time-to-market, integration topology, data volume, operational constraints) are documented alongside it.

- **Small (homelab/local):** Never skip requirements — even solo projects benefit from a one-paragraph problem statement before picking a style. Default to the simplest fitting option (monolith unless there is a concrete driver for distribution).
- **Medium (POC/internal/small-audience):** Run a lightweight characteristics extraction: list the top three to five fitness criteria from the business need, score two or three candidate styles, pick the highest scorer. Document this in an ADR even if brief.
- **Big (enterprise):** Formal characteristics mapping against a rated style matrix is mandatory before architecture commitment. Time-to-market, integration complexity, scalability, and fault-tolerance must each be scored and justified, with the chosen style winning on the criteria that actually matter for this system.

## Agent-build note

An AI coding agent is especially susceptible to this anti-pattern: with no persistent memory across sessions, it will re-default to whatever style appears most frequently in its training data (microservices) unless the requirements are encoded in durable, grep-visible artifacts. Mitigations specific to Claude Code:

- Record the characteristics extraction and style-selection rationale in `CLAUDE.md` and a `docs/adr/` entry before any scaffold code is generated. The agent reads `CLAUDE.md` at session start; if the "why microkernel, not microservices" reasoning lives there, it cannot be silently overridden.
- Add a fitness gate (a Bash script invoked via a Claude Code hook or CI step) that asserts the chosen style is named in at least one ADR file. If no ADR exists, the gate fails before code generation proceeds.
- When spinning up a subagent to scaffold a new service or module, pass the relevant ADR text explicitly in the subagent prompt so it cannot drift back to a default style. Greppable, consistent naming (e.g., `adr-001-microkernel-rationale.md`) ensures the agent can locate the decision record reliably.
- Never store the architectural style choice only in a comment or README that the agent might skip; encode it in a schema-validated config or a checked fixture that a lint rule or test can verify is present.
