# Microservices vs Event-Driven Architecture

**Theme:** Architecture Styles
**Tier:** All tiers

## Principle

Microservices and event-driven architecture (EDA) are distinct styles that can overlap but are not interchangeable. The three characteristics that separate them are service granularity, data granularity, and bounded context (a service's exclusive ownership of its own data). EDA constrains none of these; microservices enforces all three.

## When to apply

Reach for this card when choosing between — or combining — the two styles: a service emits and consumes events (EDA pattern), but it also owns fine-grained domain logic and a private data store (microservices pattern). The deciding question is whether the system *requires* the constraints: if change control, independent scalability, and fault isolation demand that each deployment unit own its data and do exactly one thing, that is microservices. If the dominant need is asynchronous decoupling and the size/ownership of processors can vary, that is EDA. Hybrids (event-driven microservices) are common and valid.

## Example

An order-processing system uses asynchronous messaging between services (EDA communication style), but each service — OrderService, PaymentService, InventoryService — is a fine-grained single-purpose unit that owns its own database schema (microservices constraints). Replacing those three services with a single "OrderSubsystem" event processor sharing a monolithic database is still valid EDA but is no longer microservices, because service granularity is coarse and there are no bounded contexts. Conversely, a fraud-detection pipeline with a large rule-engine processor and a shared analytics database is a clean EDA choice — forcing it into fine-grained microservices with split data would add unnecessary complexity without benefit.

## Trade-off

Microservices give you strong change control, independent deployability, and per-service scalability at the cost of data distribution complexity (distributed transactions, sagas, eventual consistency). EDA gives you flexible granularity and data topology — a single shared database is allowed — at the cost of weaker ownership boundaries and harder reasoning about data consistency across processors. Hybrids inherit both benefits and both costs; introduce them intentionally, not by accident.

| Dimension | EDA | Microservices |
|---|---|---|
| Service granularity | Unconstrained (coarse to fine) | Constrained to fine-grained, single-purpose |
| Data granularity | Any (shared → per-processor) | Constrained: each service owns its data |
| Bounded context | Optional | Required |

## Heuristic

**Small (homelab/local):** Use neither in pure form. A modular monolith or simple service-based architecture (a few coarse services sharing a DB) is sufficient; forcing microservices constraints adds overhead with no payoff.

**Medium (POC/internal/small-audience):** Default to EDA if async decoupling is the core need, accepting a shared or domain-partitioned database. Adopt microservices constraints only where a specific service boundary genuinely requires independent deployability or data isolation.

**Big (enterprise):** Choose based on the dominant driver. If independent scalability and change control across many teams are critical, apply full microservices constraints (fine-grained services, bounded contexts). Overlay EDA communication (events/queues) where asynchronous decoupling adds value — this hybrid is the common enterprise pattern. Name the hybrid explicitly so its constraints are understood.

## Agent-build note

An AI coding agent is the sole builder here, which makes invisible architectural constraints dangerous. Because the agent forgets conventions across sessions, the distinction between "we decided this is microservices" and "we decided this is EDA" must be made machine-checkable, not just documented. Concretely:

- Encode the chosen style in `CLAUDE.md` with explicit rules: "Each service owns exactly one schema; cross-schema queries are forbidden" or "Event processors may share the domain database; no bounded-context enforcement."
- Use fitness functions run via Bash in CI: a schema-ownership check (e.g., grep for cross-service direct DB imports) enforces the microservices bounded-context constraint without relying on the agent remembering it.
- Favor EDA with coarser processors at Small/Medium tiers — fewer files to navigate, fewer seams for the agent to track. The agent's weakness at sprawling distributed reasoning is a real cost; microservices' many fine-grained services multiply that cost.
- When generating new services, give the agent a naming convention + directory layout that makes granularity greppable (e.g., `services/order/` owning `db/order/` makes boundary violations immediately visible in a file-tree search).
- If the system is a hybrid, add a comment block at the top of each service file stating which style it conforms to (`# style: microservices` vs `# style: eda-processor`) so the agent can pattern-match intent without re-reading architecture docs.
