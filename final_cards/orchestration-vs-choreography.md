# Orchestration vs Choreography

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle
Choreography lets services communicate peer-to-peer like dancers — no central coordinator — while orchestration introduces a dedicated conductor service that explicitly coordinates and aggregates responses from multiple participants. Neither is universally better; the choice is driven by whether you need to gather and combine data from several services into one response or just share a piece of information between two services.

## When to apply
Reach for this decision whenever a request touches more than one service. If the flow only needs a single service to fetch a small piece of data from one other service, choreography is the default. If the flow must gather and aggregate data from two or more services into a single unified response, orchestration is the appropriate pattern.

## Example
A "get wishlist for customer 123" request only needs the wishlist service, which in turn asks the demographics service for the customer name — two services collaborating peer-to-peer (choreography). A "get all data for customer 123" request needs both wishlist and demographics data merged into one payload; a dedicated orchestrator microservice receives the request, fans out calls to both services, aggregates the results, and returns the combined model. The orchestrator is a separately deployed service — in enterprise settings it can also be the API layer itself (e.g., Mule, Apache Camel, Azure Service Bus acting as an ESB).

## Trade-off
Choreography keeps each service small and autonomous with no extra deployment, but it scatters coordination logic across services — a peer-to-peer call chain is hard to trace, change, or reason about as it grows. Orchestration centralizes control and makes the workflow explicit in one place, but it adds a new deployable service (or API-layer coupling), creates a potential bottleneck, and means the orchestrator must know about all participants. Overusing orchestration in a microservices system recreates the centralized-processing anti-pattern of an ESB; overusing choreography makes cross-service workflows invisible and untestable.

## Heuristic
- **Small (homelab/local):** Default to choreography — extra orchestrator services add deployment overhead with little payoff at this scale.
- **Medium (POC/internal/small-audience):** Use choreography for simple data-fetching between two services; introduce a dedicated orchestrator only when you genuinely need to aggregate three or more services into a single response.
- **Big (enterprise/high-scale):** Orchestration is the norm for multi-service aggregation workflows; use an API-layer ESB (Camel, Mule, Azure Service Bus) or a purpose-built orchestrator microservice. Keep choreography for simple bilateral data sharing where no aggregation is required.

## Agent-build note
An agent building this system benefits from making the orchestrator pattern explicit and greppable: name orchestrator services with a consistent suffix (e.g., `*Orchestrator`, `*Coordinator`) and enforce the rule — via a lint gate or Bash fitness function in CI — that no service in the choreography layer directly imports or calls an orchestrator service. Record the choreography/orchestration boundary decision in CLAUDE.md and in an ADR so a future agent session can reconstruct intent without re-reading the entire call graph. Because an agent is weak at tracing sprawling distributed flows, strongly prefer explicit orchestrators over deep peer-to-peer chains when more than two services are involved — the centralized workflow is greppable and testable in one place.
