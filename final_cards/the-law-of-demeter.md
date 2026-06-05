# The Law of Demeter (Principle of Least Knowledge)

**Theme:** Coupling & Modularity
**Tier:** All tiers

## Principle

A component or service should have limited knowledge about other components — only those closely related to it. The more a component knows about the broader system, the more coupled it is to that system. Decoupling is achieved not just by delegating *responsibility* but by eliminating *awareness* that a downstream action must happen at all.

## When to apply

Apply this when a component that is not *responsible* for an action is nonetheless the one *initiating* it — i.e., it knows that something needs to happen downstream and fires the call itself. The symptom is a component with a fan-out of calls to services or components that are neither its direct collaborators nor its immediate neighbors. Also apply during any refactor where a single component's import/dependency list keeps growing.

## Example

An `OrderPlacement` component places an order and correctly delegates to `EmailNotification` and `InventoryManagement` — those are its direct neighbors. But `OrderPlacement` also calls `SupplierOrdering` (reorder stock when quantity drops below a threshold) and `ItemPricing` (raise unit price when stock is low). These are strangers — `OrderPlacement` does not own that logic. The Law of Demeter fix: `InventoryManagement` detects the low-stock condition and calls `SupplierOrdering` and `ItemPricing` itself. `OrderPlacement` now has no knowledge that reordering or repricing even exists. Its coupling surface shrinks to two neighbors instead of four.

## Trade-off

Reducing knowledge in one component pushes orchestration responsibility into another — here, `InventoryManagement` gains two additional downstream calls. This can create a "god neighbor" if not watched. The approach also makes the full workflow harder to trace in one place; you must follow the chain across components to understand the end-to-end flow. There is also a risk of over-applying: moving delegation too far introduces indirection that obscures intent without meaningfully reducing coupling. The rule is *close friends and immediate neighbors only* — not *zero outbound calls*.

## Heuristic

**All tiers:** Before a component calls a downstream service, ask: "Is this component responsible for knowing this action must happen, or is that another component's domain?" If the latter, move the call to the owning neighbor.

**Small (homelab/local):** Within a monolith, enforce via package/module boundaries — a module should not import from modules two layers away. A call chain of `A → B → C` is fine; `A` directly calling `C` is a violation.

**Medium (POC/internal):** At service boundaries, the rule becomes more important because remote calls are expensive and versioned. Each service should only hold contracts with its immediate neighbors; transitively required services should be reached through the neighbor, not bypassed.

**Big (enterprise):** Enforce with architectural fitness functions (connascence checks, dependency-graph gates in CI). Strangers appearing in a service's dependency graph should fail the build. Domain ownership maps (context maps in DDD) make "friend vs. stranger" concrete and auditable.

## Agent-build note

An AI coding agent navigates by grep and file reads, not by holding the whole graph in memory. A component that violates the Law of Demeter will have its stranger-calls scattered across its implementation, invisible until the agent searches for them. Enforce the principle structurally: use explicit interface modules at each boundary so that any call to a stranger requires importing a package the agent can be trained to flag (via a lint rule or a Bash fitness gate in CI). In `CLAUDE.md`, document which components are direct neighbors of each service — this acts as session-persistent context the agent can reference when deciding where to place a new call. A subagent tasked with adding a feature to `OrderPlacement` will, without this context, follow the path of least resistance and add a direct call to whatever service holds the data it needs; a fitness function that counts each service's direct dependency fan-out and fails above a threshold is the only reliable guardrail. Keep modules small and locally coherent so a single-file read gives the agent enough context to reason about coupling without needing to load the whole graph.
