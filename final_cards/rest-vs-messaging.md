# REST vs. Messaging

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle

The real question is not REST versus messaging but synchronous versus asynchronous communication. Synchronous calls guarantee workflow completeness and straightforward error handling; asynchronous messaging buys responsiveness, performance, and decoupling at the cost of more complex error flows. For north-south traffic (external/UI into the API gateway) prefer REST; for east-west traffic (inter-service) prefer messaging to get private contracts and avoid stamp coupling (sending more data than a consumer needs).

## When to apply

Reach for this decision whenever two services need to exchange data and you must choose the transport. Key triggers: a service dependency could become unavailable and you need the system to stay up; response time is a user-facing concern; a service call returns more payload than the consumer needs (stamp coupling smell); or a business rule mandates that a downstream step must complete before the caller proceeds.

## Example

Order Placement calls Payment synchronously: total round-trip is ~1,700 ms (400 ms order + 50 ms latency + 1,200 ms payment + 50 ms return). The same flow with async messaging returns to the caller in ~425 ms, and Payment processes independently. But when the product owner mandates "payment is required before order confirmation," async breaks the contract — the caller gets a success response before payment is verified. A second example: Wishlist Service needs only product descriptions from Catalog Service. A REST GET on the public catalog endpoint returns the full product record (stamp coupling). Using request-reply messaging over a private queue, the contract carries only the fields Wishlist needs, without polluting the public API gateway with a bespoke endpoint.

## Trade-off

| | Synchronous (REST/blocking) | Asynchronous (Messaging) |
|---|---|---|
| Response time | Cumulative (all hops added) | ~first-hop only (~425 ms vs 1,700 ms in example) |
| Availability | Caller blocked when any dependency is down | Caller unaffected by downstream outage |
| Error handling | Immediate, in-band (expired card surfaces at once) | Out-of-band; requires callbacks, polling, or event-driven notification |
| Workflow completeness | Guaranteed | Not guaranteed without additional coordination |
| Contract surface | Uses public API; stamp coupling risk | Private queue contract; consumer gets only needed fields |
| Complexity | Simple mental model | More infrastructure (broker, queues, reply topics) |

Business rules can override technical preference: if a downstream step is legally or functionally required before responding to the caller, synchronous is the correct choice regardless of performance cost.

## Heuristic

- **Small (homelab/local):** Default REST throughout. Messaging infrastructure (broker, queues) adds operational weight that rarely pays off for a solo local project. Introduce async only when a specific latency or availability requirement demands it.
- **Medium (POC/internal/small-audience):** Use REST for north-south (UI or external callers → API gateway). Use async messaging for east-west (service-to-service) when: (a) a downstream service can be unavailable without stopping the flow, or (b) stamp coupling is visible and hurting you.
- **Big (enterprise):** REST north-south, messaging east-west as the default posture. Use request-reply messaging (pseudo-synchronous) for inter-service queries that need a response but should not share public API contracts. Reserve synchronous inter-service calls only where a business rule explicitly requires completion guarantees.

**Quick test:** Ask "must downstream completion be confirmed before the caller responds?" If yes → sync. If no → async.

## Agent-build note

An AI coding agent is strongly susceptible to the stamp coupling trap: when generating a REST call between services it will naturally reach for the existing public endpoint and bring back the full response object, then destructure the fields it needs — invisible coupling that accumulates silently across sessions. Encode the boundary explicitly: add a `CLAUDE.md` note that east-west calls must use private queue contracts, not the public API gateway. Back this with a fitness-function lint rule (runnable via `bash`) that flags any inter-service HTTP call that binds to a response type wider than the consumer's declared interface. For async flows, wire observability (structured logs with correlation IDs) from the start — an agent recovering intent across sessions must be able to grep for a request's fate across services without holding the full distributed trace in context.
