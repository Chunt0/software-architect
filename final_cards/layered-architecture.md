# Layered Architecture

**Theme:** Architecture Styles
**Tier:** All tiers

## Principle

Layered (N-tiered) architecture is a monolithic (single-deployment-unit) style that groups functionality by technical category — presentation, business/services, persistence — rather than by domain. Requests flow top-to-bottom through layers that are either closed (must be traversed) or open (may be bypassed), making change isolation strongest when changes track a single technical layer.

## When to apply

Reach for it when: (1) budget and time are the primary constraints and speed-to-working-software beats every other concern; (2) the dominant change pattern is technical — the UI changes constantly while the backend stays fixed, or business rules churn while the UI is stable; or (3) the codebase is small enough that the monolith's maintainability costs have not yet materialized.

## Example

An agent builds an internal admin dashboard: React frontend, Express business-logic layer, shared-utilities layer (open), Postgres persistence layer (closed). Most sprints touch only the UI layer to add columns and filters; the persistence schema is stable. That concentrated-change pattern maps cleanly onto a layered topology. If the team later needs to add an expiration-date feature to wishlist items, every layer must change — presentation, business rules, persistence — signaling that the change pattern has shifted from technical to domain-based and the architecture is starting to fight the work.

## Trade-off

Strengths: low cost, universal familiarity, excellent isolation when changes stay within one technical layer.

Weaknesses: poor agility — getting any cross-layer change out is slow. Monolithic deployment means zero independent scalability, no fault isolation, and low elasticity. Maintainability, testability, deployability, scalability, elasticity, and fault tolerance all rate as weak (one or two stars out of five). Avoid when changes are predominantly domain-based (touching all layers together), when fast iteration cadence is required, or when any service needs to scale or fail independently.

## Heuristic

**Small:** Acceptable — the simplicity and low overhead are real wins; accept the agility penalty knowingly.

**Medium:** Use only if the change profile is provably technical-layer-dominated and you expect no significant scaling or fault-tolerance requirements; switch to modular monolith the moment cross-layer domain changes become the norm.

**Big:** Avoid as a greenfield choice. Legacy layered systems at this scale become change bottlenecks; plan migration toward a style with better deployability (service-based, modular monolith, or microservices).

Open shared-utility layers (mark them explicitly) to prevent accidental coupling through irrelevant layers. Treat unexplained layer-skipping requests in code review as an early warning that the architecture no longer fits the change pattern.

## Agent-build note

An agent benefits from the layered style's locality: each layer is a bounded module, so a change to the business layer requires reading only business-layer files. Enforce layer boundaries with a lint rule or import-graph fitness function run via Bash (e.g., `dependency-cruiser` or `eslint-plugin-import` with zone configs) — without enforced gates, the agent will silently violate closure because it cannot remember cross-session conventions. Document the open/closed designation of each layer in `CLAUDE.md` so the agent recovers that invariant at the start of every session. For domain-based changes that span all layers, a subagent fan-out (one subagent per layer) can parallelize the work while keeping each subagent's context window bounded to one layer.
