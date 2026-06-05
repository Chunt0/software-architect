# Microservices vs. Service-Based Architecture

**Theme:** Architecture Styles
**Tier:** All tiers

## Principle

Service-based architecture (SBA) delivers the core benefits of distributed decomposition — domain isolation, independent deployability, fault containment — at a fraction of the operational cost by keeping services coarse-grained (4–12 per system) and allowing a shared database. Microservices buys finer-grained elasticity and scalability at the price of strict bounded contexts (per-service data ownership), broken databases, DevOps automation, and the highest overall complexity of any architecture style.

## When to apply

Choose this card whenever you must decide between microservices and a domain-oriented distributed style. Trigger signals: the system has clear business domains but no hard per-function scaling requirement; the team (or agent) is migrating off a monolith and wants distributed benefits without restructuring data; cost and operational simplicity are constraints; or elasticity spikes are not sub-second SLA problems. If you see hundreds of services being proposed for a system that needs at most a dozen domains, pull SBA back into the conversation.

## Example

An internal order-management platform has five business domains: customers, orders, inventory, payments, and notifications. Under microservices, each domain fragments into sub-services (e.g., customer-profile, customer-preferences, customer-history) each with its own database, requiring a service mesh, distributed tracing, and automated deployment pipelines just to keep the lights on. Under service-based architecture, each of the five domains is a single deployable unit sharing a common relational database; intra-domain calls stay in-process (no network hop), and the whole system can deploy into the same infrastructure the prior monolith used. (SBA services do start in seconds rather than sub-second, which means elasticity under sudden spikes is weaker — but for this internal platform with no sub-second SLA, that is irrelevant.) Microservices rates 1-star on cost versus 4-star for SBA — the overhead is not theoretical.

## Trade-off

SBA sacrifices elasticity (rated 5-star for microservices vs. lower for SBA), fine-grained scalability (microservices can scale a single function; SBA scales an entire domain), and evolutionary flexibility (adding capability inside a coarse-grained service is easier than a monolith but harder than appending a new micro-service). Mean time to start (MTTS) for SBA services is measured in seconds, making it unsuitable for traffic spikes that must be absorbed in hundreds of milliseconds (e.g., concert ticketing, auction end-state bidding). Microservices pays back in those exact scenarios but demands DevOps automation, container orchestration, database decomposition, and reorganized cross-functional teams — costs that are prohibitive unless the operational scale genuinely warrants them.

## Heuristic

**Small (homelab/local):** Use SBA if you need any distribution at all; microservices is almost certainly over-engineering. One or two domain services sharing a database is the ceiling.

**Medium (POC/internal/small-audience):** Default to SBA. Aim for 4–7 domain services. Reach for microservices only if you have a proven, isolated function with extreme elasticity requirements (e.g., a job-processing worker that spikes 100x).

**Big (enterprise):** Evaluate honestly. If per-function elasticity and sub-second MTTS are real SLA requirements AND the org can fund DevOps automation plus database decomposition, microservices is justified. Otherwise SBA at 7–12 services covers most enterprise needs without the operational tax. Never let "everyone else is doing microservices" be the deciding factor.

## Agent-build note

For an AI coding agent, SBA's 4–12 service ceiling is a significant structural advantage. Microservices' hundreds-of-services topology exceeds practical agent context: reasoning about cross-service contracts, distributed transaction boundaries, and per-service schema migrations across hundreds of files strains the finite context window and produces brittle, hard-to-verify changes. SBA's coarse-grained services map to bounded directory trees (one top-level folder per domain), making grep-based navigation reliable and keeping a single logical change local to few files.

Concrete Claude Code implications:
- **CLAUDE.md**: Document the chosen service count ceiling and the shared-database boundary explicitly. The agent will re-read this each session; without it, drift toward further decomposition is likely.
- **Enforced seams over conventions**: Use module-level `import` restrictions (enforced by lint rules run as a Bash fitness gate in CI) to prevent cross-domain direct coupling — don't rely on the agent remembering an architectural convention across sessions.
- **Shared-database guard**: If SBA is chosen, add a schema-ownership annotation (e.g., a comment block or a registry file mapping table → domain) and a fitness function that asserts no domain service queries outside its annotated tables. Run this as a pre-commit hook so the agent receives immediate feedback.
- **Migration path**: If the system later needs to split a service, the coarse-grained SBA service is far easier for an agent to decompose in a single focused session than untangling a shared database mid-microservices migration would be.
