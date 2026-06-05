# Decision-Moment Router (Symptom → Cards)

Faster routing than the theme index when you know the *situation* but not the topic.
Find the row that matches what's in front of you, load those cards, apply the tier-shift.
For exhaustive topic browsing use `index.md`; for runnable playbooks use `procedures.md`.

---

## Starting a new system / "how should I structure this?"
Before anything else — establish tier, then drivers.
→ `identifying-characteristics`, `recast-drivers` (eliciting drivers), `what-is-software-architecture`, `the-role-of-a-software-architect`, `tradeoff-analysis`
Anti-pattern guard: `cart-before-the-horse-antipattern` (no style before drivers), `infinity-architecture-antipattern` (no generic solution).

## Choosing or comparing an architecture style
→ `styles-vs-patterns` (make the monolith/distributed cut first), `isomorphism` (match domain coupling shape), `modularity-and-architectural-styles`, `understanding-hybrid-architectures`, `understanding-architecture-style-risks`, `when-should-you-replace-your-architecture`
Style catalog: `layered-architecture`, `modular-monolith-architecture`, `microkernel-architecture`, `service-based-architecture`, `microservices-architecture`, `eda-style` (event-driven), `space-based-architecture`, `service-oriented-architecture`, `reactive-architecture-intro`
Comparisons: `microservices-vs-service-based-architecture`, `microservices-vs-event-driven-architecture`, `service-based-vs-soa`, `agility-and-monolithic-architectures`, `is-soa-dead`

## "Should I split this into services / go distributed?"
Default monolith; make distribution earn it.
→ `challenges-of-distributed-architectures` (nine trade-offs distribution triggers), `microservices-vs-service-based-architecture`, `architectural-quantum-tradeoffs`, `dynamic-quantum-entanglement`, `identifying-microservices` (80% co-orchestration → merge)
Anti-pattern guard: `microservice-all-the-things-pitfall`, `dist-fallacies`.

## Services need to talk — picking communication style
→ `integration-styles` (RPI vs messaging vs shared DB), `rest-vs-messaging` (north-south vs east-west), `reqreply-async`, `events-vs-messages`, `orchestration-vs-choreography`, `microservices-communication-protocols`, `microservices-and-grpc`, `kafka-vs-standard-messaging`, `extensibility-using-pubsub-messaging`

## Data, transactions & consistency
→ `base-eventual`, `cap-theorem-illustrated`, `distributed-transactions-using-sagas`, `compensating-updates`, `transacted-messages`, `cqrs-and-microservices`, `microservices-and-reporting`
Shared-data coupling: `shared-data` (data service ownership), `managing-broad-bounded-contexts`, `integration-styles` (shared DB as smell).

## Caching / read performance
→ `caching` (topology selection), `scalability` (cache before instances), `cqrs-and-microservices`

## A change rippled further than expected (coupling smell)
→ `component-coupling`, `stamp-coupling`, `the-law-of-demeter`, `the-tradeoffs-of-loose-coupling`, `domain-vs-technical-partitioning`, `architectural-modularity`, `architectural-abstraction`, `managing-code-reuse-in-microservices`

## Scaling / performance / load
→ `scalability`, `defining-performance-and-responsiveness`, `defining-deployability`, `space-based-architecture`, `caching`, `microservices-aggregation-pattern`, `multi-broker`, `supervisor-consumer-pattern`, `producer-control-flow-pattern`

## Reliability, resilience & failure handling
→ `circuit-breaker-pattern`, `preventing-data-loss-when-using-messaging`, `workflow-event-pattern`, `channel-monitoring-pattern`, `watch-notification-pattern`, `reactive-architecture-intro`, `compensating-updates`
Messaging ordering / priority / fan-out: `thread-delegate`, `ambulance-pattern`, `transacted-messages`, `embedded-messaging`.

## Defining or measuring a quality attribute (-ility)
→ `identifying-characteristics`, `composite-architecture-characteristics`, `frequently-overlooked-architectural-characteristics`, `defining-testability`, `defining-deployability`, `defining-performance-and-responsiveness`, `scalability`, `fitness-functions`

## Recording / governing / committing a decision
→ `adrs`, `managing-architecture-decisions`, `governance`, `arch-as-code`, `fitness-functions`, `architecture-decisions-overcoming-analysis-paralysis`, `architecture-vs-design`
Hard-to-reverse decision → run `procedures.md` §2 (trade-off) + §4 (ADR).

## Assessing risk on a design
→ `risk-assessment`, `risk-storming-for-architects`, `a-framework-for-stressor-analysis`, `understanding-architecture-style-risks`, `residuality-theory`

## Reviewing an existing design (run the anti-pattern scan)
→ all of **Anti-Patterns** in `index.md`, especially `accidental-complexity-antipattern`, `cart-before-the-horse-antipattern`, `architecture-by-implication-antipattern`, `stovepipe-architecture-antipattern`, `frozen-caveman-antipattern`, `the-out-of-context-scorecard-antipattern`, `elephant-migration-antipattern`, `swarm-of-gnats-event-antipattern`, `infinity-architecture-antipattern`, `microservice-all-the-things-pitfall`
Plus the agent-specific failure modes in `SKILL.md` → *Review mode*.

## Refactoring, migrating, or replacing architecture
→ `when-should-you-replace-your-architecture`, `refactoring` (migration vs adaptation + justification), `elephant-migration-antipattern`, `deferred-data-migration`, `sacrificial-architecture`, `iterative-architecture`

## Diagramming / modeling / identifying components
→ `diagrams`, `logical-physical`, `identifying-components` (actor-action, avoid entity trap), `analyzing-architecture` (component metrics), `service-design-patterns`, `service-taxonomy`, `modeling-distributed-workflows`, `components-and-root-namespaces`, `what-is-a-service`

## Designing an event / message schema
→ `event-driven-architecture-anemic-events` (three-question test), `events-vs-messages`, `microservices-contract-versioning`, `microservices-distributed-logging` (propagate context ID)

## Enterprise scale only `[BIG]`
→ `ea-intro`, `ea-strategies`, `ea-roadmaps`, `ea-frameworks` — suppress at small/medium.

## Stuck / requirements unclear / over-specified
→ `recast-drivers` (ask "why" iteratively), `recast-problem-solving` (problem-solving discipline), `architecture-decisions-overcoming-analysis-paralysis`, `fallacies-of-software-architecture-part-1`
