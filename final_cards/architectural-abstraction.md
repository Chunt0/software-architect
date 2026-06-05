# Architectural Abstraction

**Theme:** Coupling & Modularity
**Tier:** All tiers

## Principle
Architectural abstraction is the deliberate act of controlling change by decoupling systems, applications, or services from each other's details. It operates across five levels — location, name, implementation, access, and contract transparency — and the communication protocol you choose determines which levels you actually achieve.

## When to apply
Apply when a service must be replaceable (language swap, provider change, protocol migration) without forcing changes on callers; when a downstream contract is unstable or caller and provider teams/components evolve independently; or when you are choosing between messaging, REST, an adapter layer, or a message bus (ESB/integration hub) and need to reason about what coupling you are accepting.

## Example
A pricing service at a fixed IP, written in Java, accepting AMQP with `productId + quantity`. A caller using plain messaging cannot decouple access (it must speak AMQP) or contract (it must pass the exact fields). Adding an adapter between caller and service yields all five levels: the adapter handles protocol translation (REST in, AMQP out) and supplements missing fields (omitted quantity defaults to 1). An AI-agent-built system hits this concretely when it auto-generates a new microservice in a different language — if only messaging is in place, every existing caller still needs updates to match any protocol drift; with an adapter or message bus, the agent can rewrite the service without touching callers at all.

## Trade-off
Higher abstraction levels come at real cost: adapters and message buses (ESBs, Camel, Mule, Spring Integration) introduce an additional runtime hop, operational complexity, and a new failure point. Contract decoupling via an adapter requires that adapter to encode business rules (e.g., "default quantity = 1"), which becomes hidden logic that must be maintained. Plain REST or basic messaging is simpler and sufficient when callers and services are co-evolved or co-deployed; paying for five levels of abstraction on a service that will never change language or protocol is over-engineering.

## Heuristic
Match the protocol to the abstraction level you actually need:

- **Small (homelab/local):** REST or basic messaging gives you the first three levels (location, name, implementation) at near-zero overhead. Access and contract decoupling are rarely worth the complexity; skip adapters and message buses entirely.
- **Medium (POC/internal/small-audience):** Add an adapter only at service boundaries that are genuinely unstable — different team ownership, external SLA, or planned language migration. Do not add a full message bus.
- **Big (enterprise):** Use a message bus or adapter layer at integration seams between bounded contexts or external systems where access decoupling and contract decoupling are expected requirements. Apply all five levels with discipline only where the cost of coupling a change exceeds the cost of the intermediary.

## Agent-build note
An AI coding agent benefits strongly from the first three abstraction levels (location, name, implementation transparency) because they limit how many files must be read and changed when a service is rewritten — keeping blast radius small. Enforce these via typed client interfaces, service registries, or reverse proxies rather than conventions: the agent will not remember "we agreed callers never hardcode IPs." For access and contract decoupling, prefer adapter code the agent can grep and test (a concrete adapter class or transformation function) over implicit message-bus routing rules buried in XML/DSL configs, which are hard for the agent to reason about. Document any contract transformation logic in CLAUDE.md or as inline comments with explicit rationale, since the agent recovers intent by reading the repo and must not silently break a default-value rule. A Bash-run fitness gate (e.g., a contract-compatibility test that fails CI if the pricing service signature changes without a matching adapter update) is worth adding at Medium tier and above.
