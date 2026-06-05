# Microservices Communication Protocols

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle

Within a microservices architecture, no single inter-service protocol is universally correct — REST via API gateway, request-reply messaging, and gRPC each trade off stamp coupling (passing more data than a caller needs), bandwidth, security surface, latency, and documentation tooling in different ways. Match the protocol to the direction of traffic (north-south vs east-west) and the granularity of data actually needed.

## When to apply

Apply this decision framework any time a service needs data from another service. The specific triggers: (1) a service only needs a subset of another service's data contract, signalling a stamp-coupling risk; (2) you are choosing whether to expose inner-service calls through a public API gateway; (3) latency is a hard constraint between already tightly coupled services; (4) you need fire-and-forget asynchronous communication.

## Example

A wish-list service needs only a customer's name but must call the customer-profile service that owns it. Via REST through the API gateway, the wishlist receives the full profile payload (name, address, billing, shipping) — full stamp coupling plus wasted bandwidth. Adding a field-selector query parameter (`?fields=name`) reduces bandwidth but leaves the contract unchanged. Creating a dedicated `/customer-name` endpoint fixes both problems but violates REST principles (attribute-as-resource), leaks internal east-west calls into the public gateway, and pollutes the API surface with dozens of narrow endpoints that confuse consumers. Request-reply messaging solves this cleanly: the wishlist posts to a request queue (all profile instances listen, giving implicit load balancing), profile returns only the name on a reply queue, the contract stays private, and north-south REST endpoints remain uncontaminated. gRPC-LB (gRPC with load-balancing policy) is the alternative when sub-millisecond latency matters — it uses an HTTP/2 persistent socket over protobuf, is the fastest option available, but requires an explicit load balancer (e.g., Traefik) and tightly couples the services via a shared stub.

## Trade-off

| Protocol | Stamp coupling / bandwidth | Load balancing | Contract visibility | Latency | Documentation |
|---|---|---|---|---|---|
| REST via gateway | High (mitigatable with new endpoints at cost of REST purity) | Built-in via gateway | Public — pollutes API surface | Moderate | Auto-generated (OpenAPI) |
| Request-reply messaging | Low — private, minimal contract | Implicit via competing consumers | Private east-west only | Moderate + async overhead | Manual, no auto-tooling |
| gRPC-LB | Low — private, protobuf contract | Requires explicit load balancer | Private east-west only | Lowest (direct socket) | Manual, no auto-tooling |

Request-reply and gRPC both bypass the API gateway, potentially skipping cross-cutting concerns (auth, auditing, metrics) implemented there. gRPC additionally tightens service coupling through the shared client stub.

## Heuristic

**North-south (UI/external → gateway → service):** always REST via API gateway, regardless of tier.

**East-west (service → service), partial data needed:**
- Small: REST is acceptable because operational simplicity outweighs stamp-coupling cost at low scale; a field-selector parameter is usually sufficient.
- Medium: prefer request-reply messaging to keep the public API clean and eliminate bandwidth waste as call volume grows.
- Big: request-reply messaging as the default east-west protocol; escalate to gRPC-LB only when services are already tightly coupled in a workflow and latency is a documented constraint.

**East-west, full data needed or fire-and-forget async:** REST (if already fetching the full contract anyway) or messaging respectively, at all tiers.

## Agent-build note

An AI coding agent is acutely exposed to stamp-coupling drift: it will generate the shortest path to "works," which is typically a REST call returning the full payload. Encode the rule in enforced guardrails rather than documentation. In `CLAUDE.md`, declare the canonical protocol per traffic direction and per service boundary. Add a fitness-function gate (runnable via Bash in CI) that statically checks whether any east-west REST endpoint is registered on the public API gateway router — a grep on route definitions against a known internal-service-ID list is sufficient. For request-reply messaging, keep queue names and payload schemas in a single greppable contract file (e.g., `contracts/messaging-contracts.ts` with TypeScript types) so the agent can find and verify the contract with a single search rather than tracing runtime behavior across services. For gRPC, commit `.proto` files to the repo root; the agent navigates by file search, so a consistent location eliminates ambiguity about which stub version is authoritative. Because the agent forgets cross-session context, any decision to bypass the API gateway for east-west calls should be recorded as an inline ADR comment at the call site noting the security trade-off and what cross-cutting concerns are handled elsewhere.
