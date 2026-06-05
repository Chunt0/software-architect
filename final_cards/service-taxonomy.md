# Service Taxonomy & Domains

**Theme:** Components & Modeling
**Tier:** All tiers

## Principle

The microservices architecture pattern has no built-in classification system; explicitly naming each service's *type* (taxonomy) and *ownership group* (domain) makes a large service graph navigable, governable, and testable. Encode both in identity annotations (marker metadata attached to a service's entry-point class) so the classification is machine-readable rather than living only in diagrams or docs.

## When to apply

Apply taxonomy annotations from the first service. Introduce domain groupings — and split the single API layer into federated domain-specific API layers — once the ecosystem exceeds roughly 8–9 services, or earlier if multiple concerns (customer, shipping, payment) are already visible. The trigger is the moment a single API layer or a flat service list becomes a "big ball of mud" where finding the right service requires reading every service.

## Example

An e-commerce backend has 25 microservices. Without taxonomy, the API layer holds every REST endpoint and any developer (or agent) must scan all 25 services to answer "which service handles refunds?" With taxonomy annotations, every service entry point is tagged: `@FunctionalService` for business-logic services, `@OrchestrationService` for the "get all customer data" aggregator that fans out to 10 downstream services, `@GatewayService` for the wrapper fronting a third-party payment processor, `@InfrastructureService` for audit and logging (private, no public API route), and `@AggregationService` for the read-model service that consumes a data-pump queue and answers "how many orders does customer X have?" Domain annotations (`@CustomerDomain`, `@ShippingDomain`, `@PaymentDomain`, etc.) sit on the same entry-point class. The single API proxy is then split into five federated API layers — one per domain — each owning only its domain's endpoints, eliminating both a single point of failure and a sprawling undifferentiated endpoint list.

## Trade-off

Federated API layers eliminate a single-point-of-failure and improve scalability isolation per domain, but add operational surface (5 gateways to deploy and monitor instead of 1). Identity annotations are zero-cost at runtime but require discipline to keep in sync with the actual role a service plays; a mis-tagged service is quietly misleading. Taxonomy also introduces a naming decision upfront — the five base types (functional, orchestration, infrastructure, aggregation, gateway) cover most cases but the team must agree on edge cases (e.g., a service that is both an orchestrator and a gateway). Domains that are drawn too broadly replicate the "big ball of mud" at a higher level; drawn too finely they become an extra coordination tax.

## Heuristic

**Small (homelab/local, < 8 services):** Use taxonomy annotations from day one — zero cost, high navigability payoff — but skip domain splitting; a single API layer is fine at this scale.

**Medium (POC/internal/small-audience, 8–20 services):** Apply both taxonomy and domain annotations; split the API layer into federated domain APIs as soon as two distinct business capabilities (e.g., ordering vs. payments) are clearly separable.

**Big (enterprise, 20+ services):** Federated domain API layers and full taxonomy are non-negotiable. Add a programmatic inventory (CI-time annotation scan) that produces a service registry mapping every service to its type and domain; treat a missing or invalid annotation as a build failure.

## Agent-build note

An agent navigates a codebase by grep and search, not organizational memory. Identity annotations on entry-point classes make `grep -r @FunctionalService` or `grep -r @PaymentDomain` an instant authoritative inventory — no docs to consult, no convention to remember. Store the five taxonomy annotation definitions and the domain annotation definitions in a canonical location (e.g., `src/annotations/` or documented in `CLAUDE.md`) so a new session can discover them without re-deriving the classification scheme. Enforce coverage with a Bash fitness gate in CI: `grep -rL '@FunctionalService\|@OrchestrationService\|@InfrastructureService\|@AggregationService\|@GatewayService' src/services/*/EntryPoint.*` should return an empty list, blocking a merge if any service entry point is untagged. Domain annotations enable subagent fan-out by domain: an agent tasked with "audit all payment services" can grep `@PaymentDomain` and operate only on that bounded set, keeping context window usage proportional to the domain rather than the whole graph. Add the taxonomy key and the list of current domains to `CLAUDE.md` so it survives session resets.
