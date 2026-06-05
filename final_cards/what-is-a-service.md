# What is a Service?

**Theme:** Architecture Styles
**Tier:** All tiers

## Principle
A service is a separately deployed unit of software that performs a business or infrastructure function. The word "service" is overloaded: its granularity, data ownership, communication pattern, and formal name all shift depending on the architectural style in use. Calling something a "microservice" when you mean a "domain service" or "event processor" is a precision failure that obscures design intent.

## When to apply
Reach for this card whenever a system design conversation uses the word "service" without qualification — especially when choosing between microservices, service-based, event-driven, or space-based architecture. Also applies when debating service granularity (coarse vs. fine), data ownership, or inter-service communication frequency.

## Example
A ticketing system illustrates the spectrum. In microservices architecture, each service (a "microservice") is a single-purpose function — ticket creation owns its own table, ticket search owns its own table. In service-based architecture, a single coarse-grained "domain service" (e.g., an OrderProcessingService) handles all order logic and shares a central database with four to twelve peer domain services. In event-driven architecture, the same logic would live in an "event processor" that responds to an incoming event and fires subsequent events — granularity can range from a tiny function to a major subsystem. In space-based architecture, a "processing unit" carries the same logic but adds an in-memory data grid (e.g., Hazelcast) and writes to the database only through asynchronous data pumps, with units spinning up and tearing down under load.

## Trade-off
Fine-grained microservices maximize independent deployability and fault isolation but produce frequent inter-service chatter, data coordination overhead, and high operational count. Coarse-grained domain services (service-based) reduce network calls and simplify data access but create larger blast radii on deployment and share data in ways that couple teams. Event processors decouple producers from consumers but make end-to-end tracing and debugging harder. Processing units in space-based architecture deliver extreme elasticity but introduce in-memory grid complexity and the operational cost of managing replicated caches and data pumps.

## Heuristic
- **Small (homelab/local):** Use a single deployable unit or, at most, two to three coarse-grained domain services sharing one database. The overhead of true microservices or space-based processing units is not justified.
- **Medium (POC/internal/small audience):** Default to service-based architecture — four to twelve domain services, shared database. Only introduce event processors if asynchronous decoupling is a hard requirement.
- **Big (enterprise):** Match the service type to the architectural style explicitly. Microservices for high-frequency, fine-grained independent deployment needs; event processors for async workflows; processing units for elasticity-critical systems. Never let "service" be unqualified in design documents — always state the style and its formal service name.

## Agent-build note
An AI agent navigates a codebase by grep and file reads, not by holding a mental map. Overloaded vocabulary is a direct tax: if files are named `UserService`, `OrderService`, and `PaymentService` without style context, the agent cannot infer data ownership, communication pattern, or granularity from the name alone. Encode the service taxonomy in enforced structure: use top-level directory names that match the architectural style's formal term (`microservices/`, `domain-services/`, `event-processors/`), and add a short CLAUDE.md entry that states the chosen style and its service type. For granularity and data-ownership invariants, write fitness functions (e.g., a Bash CI gate that verifies no domain-service directory imports from another domain-service's internal package) rather than relying on convention. When spinning up subagents for parallel work, align agent boundaries to service boundaries — one subagent per processing unit or domain service — to keep each agent's context window locally bounded.
