# Decision-Moment Router (Symptom → Cards)

Faster routing than the theme index when you know the *situation* but not the topic.
Find the row that matches what's in front of you, load those cards, apply the tier-shift.
For exhaustive topic browsing use `index.md`; for runnable playbooks use `procedures.md`.

> **Stripped corpus (42 cards).** Many topics no longer have a card because the default advice is already in your training — data stores, sharding, consistency models, SLOs/observability, threat modeling, secrets, deployment, API/versioning, CAP, layered/SOA, circuit breakers, diagrams. For those, **reason directly from your own knowledge**; the cards below exist only where there's a non-obvious threshold, a distinctive technique, or an agent-first enforcement move worth loading. Restore any cut card from `_build/cut_cards/` if you want its depth.

---

## Starting a new system / "how should I structure this?"
Before anything else — establish tier, then drivers.
→ `identifying-characteristics`, `recast-drivers` (eliciting drivers), `the-role-of-a-software-architect`, `tradeoff-analysis`
Anti-pattern guard: `microservice-all-the-things-pitfall` (don't over-build), `frozen-caveman-antipattern` (is the risk still real?).

## Choosing or comparing an architecture style
→ `isomorphism` (match domain coupling shape), `modular-monolith-architecture`, `service-based-architecture`, `microservices-architecture`, `eda-style` (event-driven)
Comparison: `microservices-vs-service-based-architecture` (the 4–12-services default and when MS earns its cost).

## "Should I split this into services / go distributed?"
Default monolith; make distribution earn it.
→ `microservices-vs-service-based-architecture`, `identifying-microservices` (80% co-orchestration → merge), `microservice-all-the-things-pitfall`

## Services need to talk — picking communication style
→ `reqreply-async` ("does the originating txn have to wait?"), `events-vs-messages`, `orchestration-vs-choreography`, `eda-style`, `kafka-vs-standard-messaging` (>10k msg/s → Kafka)

## Data, transactions & consistency
→ `distributed-transactions-using-sagas` (state machines, no cross-boundary locks), `compensating-updates` (gate on terminal state), `event-driven-architecture-anemic-events`
Domain seam (same word, two meanings): `bounded-context-mapping`, `strategic-vs-tactical-ddd`.

## Caching / read performance
→ `caching` (replicated vs distributed; ~100 MB threshold).

## A change rippled further than expected (coupling smell)
→ `domain-vs-technical-partitioning`, `managing-code-reuse-in-microservices`, `elephant-migration-antipattern` (migrate components, not classes)
Domain seam smell: `bounded-context-mapping`.

## Scaling / performance / load (messaging throughput)
→ `multi-broker` (ceil(peak/11000)), `microservices-aggregation-pattern` (fanout >10 → aggregator), `producer-control-flow-pattern` (≤50% threshold), `thread-delegate` (ordering scoped to a context key)

## Reliability, resilience & failure handling
→ `preventing-data-loss-when-using-messaging` (the 4-part recipe), `compensating-updates`, `thread-delegate`, `ambulance-pattern` (dedicated priority queue, not header priority)

## Defining or measuring a quality attribute (-ility)
→ `identifying-characteristics`, `fitness-functions`

## Recording / governing / committing a decision
→ `adrs`, `arch-as-code` (executable rules an agent can't forget), `fitness-functions`
Hard-to-reverse decision → run `procedures.md` §2 (trade-off) + §4 (ADR).

## Assessing risk on a design
→ `risk-storming-for-architects`, `a-framework-for-stressor-analysis`, `residuality-theory`

## Reviewing an existing design (run the anti-pattern scan)
→ `microservice-all-the-things-pitfall`, `frozen-caveman-antipattern`, `elephant-migration-antipattern`, `swarm-of-gnats-event-antipattern`
Plus the agent-specific failure modes in `SKILL.md` → *Review mode*.

## Refactoring, migrating, or replacing architecture
→ `elephant-migration-antipattern`, `sacrificial-architecture`, `microservices-vs-service-based-architecture`

## Designing an event / message schema
→ `event-driven-architecture-anemic-events` (three-question test), `events-vs-messages`, `swarm-of-gnats-event-antipattern` (one event per outcome)

## Identifying / naming components & services
→ `identifying-components` (actor-action, avoid entity trap), `service-taxonomy` (annotate entry points → grep is the inventory), `identifying-microservices`

## Stuck / requirements unclear / over-specified
→ `recast-drivers` (ask "why" iteratively), `tradeoff-analysis`
