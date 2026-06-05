# Integration Hubs / ESB

**Theme:** Coupling & Modularity
**Tier:** All tiers

## Principle

An integration hub (Enterprise Service Bus, ESB) decouples systems at three levels simultaneously: workflow (which services satisfy a request), protocol (REST vs. AMQP vs. gRPC vs. RMI), and contract (message format and payload shape). Its core value is that each connected system can evolve independently — changing protocol, contract, or location — without forcing changes on any other system.

## When to apply

Reach for an ESB when two or more of these are true: (1) multiple systems must communicate using different protocols or contract formats; (2) one system must orchestrate calls to several others and that orchestration logic would otherwise bleed into the caller; (3) a single protocol/contract change in one service currently causes cascading changes across unrelated services. The "spaghetti symptom" — any change to system B forces changes in A and C — is the canonical trigger.

## Example

Five services (A–E) communicate over messaging, FTP, and REST. System A directly knows every other system's protocol and contract. When B switches from REST back to messaging, A and C must both be updated. After routing everything through an integration hub: B's protocol change is invisible to A and C. A sends only messaging to the hub, which handles FTP to D, REST to E, and translates internally. For contract decoupling: external vendors submit orders in XML with an external SKU (e.g., `184684538`) and a US date (`11/02/18`); the hub looks up the internal product ID (`A432-9.8`), fills in the required quantity from another service, reformats the date to Oracle's `YYYY.MM.DD`, and invokes the legacy EJB/RMI service — none of that mapping logic lives in any single service.

## Trade-off

The hub becomes a single point of failure and a potential performance bottleneck; all inter-service traffic flows through one component. It also concentrates complexity: orchestration, transformation, and protocol-routing logic accumulate in the hub rather than being distributed. This makes the hub itself harder to change and test independently. In microservices architectures the choreography-vs-orchestration debate often leads teams away from a central ESB toward lightweight event brokers (Kafka, RabbitMQ) because those brokers deliberately avoid embedding business logic — the ESB's power (smart routing, message enhancement) is also its liability when that logic needs to change frequently.

## Heuristic

**Small (homelab/local):** Skip the ESB entirely. Direct calls or a lightweight message broker suffice; adding a hub introduces operational overhead that outweighs any decoupling benefit.

**Medium (POC/internal/small-audience):** Introduce an integration hub only when you have a concrete multi-protocol or legacy-contract boundary — for example, bridging a REST frontend to a SOAP or RMI legacy service. Do not add one speculatively.

**Big (enterprise):** An ESB or integration-hub layer is justified — and often necessary — wherever heterogeneous protocols, B2B contract variability, or complex multi-system orchestration exist. Apply it at genuine integration seams; do not let it absorb business logic that belongs inside individual services.

## Agent-build note

For an agent-only codebase, the ESB's three decoupling layers map directly onto agent-build pain points. Protocol and contract coupling are especially dangerous because an agent resolving a change will grep for call sites — if protocol details are scattered across callers rather than isolated in a hub or adapter layer, a single protocol change requires the agent to find and update every caller, risking missed sites. Encode the hub boundary as a typed interface or schema (enforced by a linter or schema-validation gate in CI) so the agent cannot compile a change that violates the contract without an explicit decision. Add a CLAUDE.md note naming the integration hub as the sole point of external protocol translation so the agent doesn't "helpfully" add a direct cross-protocol call during a fast sweep. Fitness functions (e.g., an ArchUnit or custom Bash grep test asserting no service imports another service's protocol adapter directly) make the boundary machine-checkable across sessions where the agent has no memory of the architectural decision.
