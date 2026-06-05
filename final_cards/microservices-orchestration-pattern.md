# Microservices Orchestration Pattern

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle
When a single business request requires aggregating data or behavior across multiple microservices, introduce a dedicated orchestrator microservice — a fine-grained, single-purpose, separately deployed service — that owns both the coordination logic and the composite contract (the returned data model). The orchestrator is the endpoint for that request; the API gateway is not.

## When to apply
Reach for this pattern the moment a business request (e.g., "get all data for customer 123") requires calling two or more downstream microservices and assembling their results into a unified response. The trigger is: *who owns the contract and the fanout logic?* If the answer is "the gateway" or "nowhere clearly," apply this pattern.

## Example
A `GetAllCustomerData` request needs demographics, wishlist, and preferences from three separate microservices. Instead of coding that fanout in the API gateway, you deploy a `CustomerDataOrchestrator` microservice. It owns the composite JSON contract, handles parallel vs. sequential calls, manages partial-result timeouts, and is the sole caller of the three downstream services. When the wishlist microservice changes its contract (a breaking change), only the orchestrator changes, and both can be hot-deployed independently. With 10 distinct aggregation requests, you have 10 correspondingly scoped orchestrator microservices — not one monolithic gateway doing everything.

## Trade-off
Dedicated orchestrators isolate ownership and enable independent deployment, but they multiply service count. Each new aggregation request becomes a new deployable unit to version, monitor, and maintain. The gateway alternative seems convenient but couples all orchestration logic and contracts to a shared infrastructure component: a breaking change in any downstream service forces a gateway redeploy, collapsing the independent deployability that microservices exist to provide. Putting orchestration in the gateway is effectively rebuilding an enterprise service bus (ESB) — the anti-pattern microservices architecture was designed to escape.

## Heuristic
- **Small (homelab/local):** Avoid orchestrator microservices entirely — the overhead of separate deployables exceeds the benefit; use a single service with internal function calls instead.
- **Medium (POC/internal/small-audience):** Apply only when two or more real service boundaries exist and the composite contract is genuinely distinct. One orchestrator per aggregation request; resist the urge to generalize into a shared orchestrator.
- **Big (enterprise):** Apply consistently. One dedicated orchestrator microservice per distinct business aggregation request. Never route orchestration logic through the API gateway; the gateway handles only cross-cutting concerns (auth, request-ID generation, service discovery, audit wiretaps, metrics).

## Agent-build note
An AI coding agent is vulnerable to the "just put it in the gateway" temptation because gateways look like a single file to edit — low apparent cost. Counteract this with a fitness function (Bash-run lint or AST check in CI) that asserts gateway code contains no business-logic fanout. Name orchestrator services with a consistent suffix (e.g., `*-orchestrator`) so the agent can `grep -r "orchestrator"` to inventory them across sessions without needing to re-derive the architecture. Capture the one-orchestrator-per-request rule and the list of current orchestrators in `CLAUDE.md` so it survives context resets. Because the agent makes fast sweeping changes, the independently deployable boundary the orchestrator creates is doubly valuable: a change to one orchestrator cannot silently break another, and the blast radius of any agent edit is bounded to that single service and its direct dependencies.
