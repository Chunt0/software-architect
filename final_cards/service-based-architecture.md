# Service-Based Architecture

**Theme:** Architecture Styles
**Tier:** All tiers

## Principle

Service-based architecture organizes a system into 3–12 coarse-grained domain services (each owning all functionality for one business domain) deployed as separate units, while allowing them to share a single database. It is a pragmatic distributed hybrid: more agile and fault-tolerant than a monolith, but far cheaper and simpler than microservices.

## When to apply

Reach for service-based architecture when the system has well-defined independent domains with low semantic coupling between them, the database is monolithic and breaking it apart is not yet feasible or justified, and cost/operational complexity rules out full microservices. Also use it as a deliberate migration stepping-stone: decompose to domain services first, then selectively push high-elasticity or high-agility domains into microservices later.

## Example

A retail back-end with four domains — customer, order, shipping, analytics — becomes four separately deployed domain services sharing one relational database. Losing the analytics service does not affect order processing (fault isolation). When the order domain later needs sub-second elasticity for peak traffic, it alone migrates to microservices with its own partitioned data, while shipping and analytics stay as domain services. The architecture accommodates a UI split into per-domain micro-frontends (micro front ends) and per-domain databases if granularity is needed, but neither is required.

## Trade-off

Maintainability, testability, deployability, and agility all rate four stars — one below microservices — because coarse-grained services create larger testing scopes and higher deployment risk per release. Cost and simplicity are the win: no mandatory database partitioning, no Kubernetes or DevOps automation required. The hard ceiling is 3–12 services; beyond 12, shared-database change-control breaks down and the style drifts toward microservices territory. High elasticity needs are a disqualifier: coarse-grained services have slow mean-time-to-start (MTTS), making them poorly suited to immediate load spikes. High semantic coupling between domains is also a disqualifier — tight inter-service communication turns it into a distributed big ball of mud.

## Heuristic

- **Small (homelab/local):** Prefer a modular monolith; service-based adds distributed complexity with no payoff at this scale.
- **Medium (POC/internal/small-audience):** This is the sweet spot — adopt it when you have 3–12 identifiable domains, want team-scale agility, and cannot yet justify breaking apart the database.
- **Big (enterprise):** Use service-based as the first decomposition step toward microservices; identify domain boundaries here before deciding which domains need the full microservices treatment. Cap at 12 services or accept microservices overhead.

## Agent-build note

For an agent-only system, service-based architecture aligns well with the agent's context-window constraint: each domain service is a bounded module readable in one grep session. Store the domain-service inventory and the 3–12 cap as a CLAUDE.md invariant so the agent re-learns it on every session. Enforce the boundary in CI with a fitness function (e.g., a Bash gate that counts deployed service units and fails if the count exceeds 12 or if cross-domain imports appear outside the shared-database adapter). Because the agent navigates by search, use a consistent naming convention (`*-service/` directories, a `domain:` tag in each service's package manifest) so domain membership is greppable without reading every file. Shared-database schema changes are the highest blast-radius operation in this style; add a pre-commit hook or MCP tool that flags migrations touching tables owned by more than one domain service.
