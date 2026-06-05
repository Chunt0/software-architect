# Modularity and Architectural Styles

**Theme:** Architecture Styles
**Tier:** All tiers

## Principle
Every architectural style carries an inherent modularity rating — a ceiling on how independently testable, deployable, and maintainable its parts can ever be. Choosing a style is therefore an implicit choice about how much modularity the system can achieve. Modularity (how the software is organized into parts) and granularity (how large those parts are) are distinct axes and must be reasoned about separately.

## When to apply
Reach for this when selecting or justifying an architectural style for a new system, or when a current system is failing on maintainability, testability, deployability, or fault isolation and you need to diagnose whether the style itself is the ceiling.

## Example
A service-based architecture rates 3/5 for modularity: its domain services (coarse-grained, one per subdomain) give clear deployment boundaries but can't achieve function-level isolation. A microservices architecture rates 5/5 because each service has a bounded context (a single-purpose deployment boundary) and typically pairs with micro front-ends, pushing modularity all the way to the UI. An event-driven architecture rates 4/5 — event processors are separately deployed and dynamically decoupled, but granularity is variable (a processor can be a tiny function or an entire domain service), and contract coupling still exists even when runtime coupling does not.

## Trade-off
Higher modularity scores come with higher operational and coordination overhead. Microservices give maximum modularity but introduce distributed-systems complexity (network fallacies, distributed transactions, contract versioning). Modular monolith and microkernel both score 2/5 — single deployment unit limits deployability and fault isolation, but eliminates that distributed overhead entirely. Space-based architecture scores 3/5 despite being distributed because it is technically partitioned (data readers, writers, and pumps are separate artifacts), meaning a domain change touches multiple artifact types and slows cohesive reasoning. The modularity ceiling you pick is also a complexity floor you must manage.

## Heuristic
Match the modularity level to the volatility and scale of the system, not to trend or aspiration.

- **Small (homelab/local):** Modular monolith (2/5). Domain partitioning via packages or modules is sufficient; single deployment unit keeps operational burden at zero.
- **Medium (POC/internal/small-audience):** Service-based architecture (3/5) or microkernel (2/5) for plug-in extensibility. Coarse-grained domain services give independent deployability without the full cost of microservices coordination.
- **Big (enterprise):** Microservices (5/5) or event-driven (4/5) where independent deployability, fine-grained scaling, and fault isolation justify the overhead. Never default to microservices; earn the 5/5 rating by having the operational maturity to sustain it.

## Agent-build note
An AI coding agent is acutely sensitive to the blast radius of a change: the more files it must touch to reason about a single domain change, the more likely it is to miss a dependency or introduce drift. This maps directly to modularity and granularity. Prefer styles that co-locate a domain's logic in as few directories/modules as possible (high cohesion, strong locality). For agent-built systems, encode the domain boundary in the directory structure and enforce it with an import-boundary lint rule (e.g., a fitness function run via Bash in CI that fails if a module imports across domain lines). Document the chosen style and its modularity rationale in CLAUDE.md so the agent can re-derive partitioning decisions in future sessions without re-reading the full codebase. Avoid space-based architecture in agent-built systems: its technical partitioning scatters a single domain's logic across data-reader, data-writer, and data-pump artifacts — exactly the multi-file, multi-artifact reasoning pattern where agents are weakest.
