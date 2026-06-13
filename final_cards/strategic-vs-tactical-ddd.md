# Strategic vs Tactical DDD

**Theme:** Domain-Driven Design
**Tier:** All tiers

## Principle
Strategic DDD divides the problem space into subdomains — core (your competitive differentiator), supporting (necessary but not differentiating), and generic (commoditized, buy-or-adopt) — and maps each to a bounded context with an explicit context map showing how they integrate. Tactical DDD supplies the in-context building blocks: entities, value objects, aggregates, repositories, and domain services. The two levels work together but demand unequal investment: deep modeling effort belongs in the core domain, and the rest should be handled as lightly as the subdomain warrants.

## When to apply
Apply when the codebase or system design has grown to the point where "everything is equally important" has become the implicit assumption and you are adding accidental complexity in the wrong places. The trigger is: "We are spending as much modeling energy on auth and billing as on the thing that actually makes us different." Do NOT apply when the entire system is a thin wrapper around a well-known generic domain (e.g., a pure CRUD admin panel over a SaaS vendor's API); in that case, no subdomain is core and the DDD apparatus adds overhead with no return.

## Example
A logistics platform has three areas: route optimization (core — proprietary algorithms drive pricing), customer notifications (supporting — needed but templated logic), and identity/auth (generic — any OAuth library solves this). The team invests a full aggregate model with domain events and rich invariants in the route-optimization bounded context. The notification service gets a thin service layer with plain structs. Identity is delegated entirely to a battle-tested library — no custom modeling, no custom repository. When the agent is asked to add a new shipment constraint, almost all of the work and review attention goes into the route-optimization context, not the other two.

## Trade-off
Proper subdomain classification requires early domain knowledge; misclassifying a supporting domain as generic means you will hit the library's limits later and face a painful extraction. The cost of under-investing in the core domain is accumulating anemic models that hide invariants in scattered service logic, making the system fragile at exactly the place that matters most. The cost of over-modeling generic subdomains is wasted cycle time, bespoke abstractions the team must maintain, and — for agent builds — context burned on irrelevant complexity.

## Heuristic
**Small:** Draw the subdomain boundary on paper, pick one open-source library for each generic domain, and write a rich model only for your one core domain. Resist the temptation to model auth or billing at all.
**Medium:** Formalize the context map with a simple diagram in the repo. Enforce the boundary with package/module separation and an import-direction rule. Keep tactical DDD (aggregates, value objects) confined to the core context; use plain data records elsewhere.
**Big:** Treat subdomain classification as a formal governance artifact reviewed at architecture decision checkpoints. Each bounded context is owned by a distinct team; the context map is a contract between teams. Tactical patterns (aggregates, domain events, repositories) are mandated only in core contexts by the ADR process.

## Agent-build note
An agent's session context is finite and expensive; spending it reconstructing generic-subdomain models (auth flows, billing webhooks) on every session is pure waste. Encode subdomain classification machine-readably — a `subdomain: core | supporting | generic` field in each service's CLAUDE.md or manifest — so the agent can grep once to know where to concentrate. For generic subdomains, pin a well-known library and add a CLAUDE.md note forbidding custom domain modeling there; this prevents the agent from helpfully over-engineering a bespoke user-role aggregate when an existing library method suffices. In the core domain, enforce aggregate boundaries via types and schema constraints (not comments), so the agent cannot accidentally reach across an aggregate root to mutate a child entity directly — a mechanical guard that survives context-window resets. Add a CI fitness function that fails if any import from a generic-subdomain package appears inside the core domain's aggregate layer; this keeps the investment gradient correct across sessions.
