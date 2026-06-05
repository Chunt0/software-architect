# Microservice All the Things Pitfall

**Theme:** Anti-Patterns
**Tier:** All tiers

## Principle
Not every portion of an application has to be microservices. Starting a new system — or migrating a legacy one — by decomposing everything into microservices is a pitfall (not merely an anti-pattern): it incurs all the costs and complexity of microservices while delivering their superpowers only to the minority of domains that actually need them.

## When to apply
Reach for this card whenever a greenfield design or migration plan defaults to microservices across the board — especially when the decomposition is being driven by tooling familiarity or cargo-culting rather than a concrete need for the microservices superpowers (high scalability, elasticity, fault tolerance, independent deployability, evolvability). Also applies when fine-grained data modeling is proving painful early in the project.

## Example
An e-commerce platform decomposes into dozens of microservices: admin name-value-pair maintenance, automated warehouse replenishment, backend order fulfillment (pick/pack/ship), and customer-facing features (sign-in, catalog browsing, shopping cart). Only the customer-facing domain actually needs microservices' five-star scalability and fault tolerance. The admin, warehousing, and fulfillment domains gain nothing from decomposition but pay the full price in network latency, infrastructure cost, and distributed-data complexity. The fix: start with a service-based architecture (coarse-grained domain services sharing one database), then selectively decompose only the customer domain into microservices once the boundaries are understood.

## Trade-off
Microservices earn their cost when a domain needs independent scalability, near-zero downtime deployments, or strong fault isolation. For domains that lack those drivers, microservices deliver: higher infrastructure cost, increased operational complexity, added inter-service latency, and the notoriously hard problem of modeling fine-grained distributed data. Service-based architecture (coarse-grained domain services + shared database) sacrifices some independent deployability but is dramatically cheaper, simpler, and avoids the data-fragmentation problem entirely — making it the right default stepping stone before committing to full decomposition.

## Heuristic
Ask per-domain: "Does this domain actually need independent scalability, elasticity, fault isolation, or deployment velocity at microservice granularity?" If no, keep it a coarse-grained domain service.

- **Small (homelab/local):** Never use microservices. A modular monolith or single service-based deployment is always sufficient and far cheaper to operate.
- **Medium (POC/internal/small-audience):** Start with service-based architecture (domain services, shared database). Decompose to microservices only after load or deployment data proves a specific domain needs it.
- **Big (enterprise):** Use the service-based stepping stone to identify which domains require microservices superpowers, then selectively migrate those domains. Treat the resulting hybrid — some domain services, some microservice clusters — as the target, not an intermediate state.

## Agent-build note
This pitfall is sharper for agent-built systems. An agent under context pressure will generate the simplest deployable unit it can reason about locally; a microservices graph spanning many services exceeds what fits in one context window, forcing the agent to reason across distributed state it cannot fully see. Prefer bounded, coarse-grained domain services so a single subagent can read, change, and test one service end-to-end without needing to trace inter-service contracts. Encode the "do you actually need microservices here?" gate in CLAUDE.md as a required decision checklist, and add a fitness function (a Bash-run CI gate, for example a service-count or inter-service-call-count check) that alerts when decomposition exceeds the justified boundary. Without an enforced gate, an agent will naturally proliferate services across sessions because each session lacks memory of the original decomposition rationale — making the pitfall structurally likely unless constrained by architecture guardrails checked into the repo.
