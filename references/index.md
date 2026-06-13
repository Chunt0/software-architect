# Software Architect — Card Index (Router)

Each entry: **card** — one-line heuristic. Load the card file only when its row matches the decision in front of you. `[BIG]` = enterprise-tier only; skip at small/medium.

> **This is a stripped corpus (42 cards).** Cards earn their place by carrying something an AI agent wouldn't already volunteer — a concrete non-obvious threshold, a distinctive named technique, a sharp agent-first enforcement reframe, or a crisp decision trigger. Well-known concepts with sensible-default advice (CAP, layered/SOA, replication/sharding, SLOs, STRIDE, 12-factor, REST vs gRPC, …) were deliberately cut — reason about those from your own knowledge. Cut cards are preserved in `_build/cut_cards/` if you need to restore one. **Cards are a floor, not a ceiling.**


## Anti-Patterns  (4)

- **[Elephant Migration Anti-Pattern](final_cards/elephant-migration-antipattern.md)** — Never extract services without a dependency radar; migrate components (packages/namespaces), not classes, and sequence by coupling density.
- **[Frozen Caveman Anti-Pattern](final_cards/frozen-caveman-antipattern.md)** — Before rejecting an approach, ask: is this risk still real given current infrastructure and scale, or am I pattern-matching to a past incident?
- **[Microservice All the Things Pitfall](final_cards/microservice-all-the-things-pitfall.md)** — Ask per-domain whether it actually needs microservices superpowers; if not, keep it a coarse-grained domain service and defer decomposition until load or deployment data demands it.
- **[Swarm of Gnats Event Anti-Pattern](final_cards/swarm-of-gnats-event-antipattern.md)** — Focus on the outcome of the service's processing — emit one derived event per distinct outcome, not one per internal state mutation.

## Coupling & Modularity  (2)

- **[Domain vs Technical Partitioning](final_cards/domain-vs-technical-partitioning.md)** — Let the dominant change driver govern the partitioning axis: domain changes → domain partitioning; technical-layer replacement → technical partitioning.
- **[Managing Code Reuse in Microservices](final_cards/managing-code-reuse-in-microservices.md)** — Replicate static code, use shared libraries for low-volatility utilities, and use shared services only for high-churn or polyglot logic — each tier up raises the cost of getting this wrong.

## Architecture Styles  (6)

- **[Domain-to-Architecture Isomorphism](final_cards/isomorphism.md)** — Before finalizing an architecture style, draw the coupling topology of your domain and verify it matches the known shape of the candidate architecture — characteristics alone will mislead you.
- **[Event-Driven Architecture](final_cards/eda-style.md)** — If stakeholders say "when X happens, Y and Z should react," use EDA; if they say "user submits and needs an immediate confirmed result," use request-based — never apply EDA to synchronous flows just to appear modern.
- **[Microservices Architecture](final_cards/microservices-architecture.md)** — Small: never. Medium: only if fault isolation or independent deployability is proven necessary. Big: yes, with strict bounded context enforcement and domain-aligned teams.
- **[Microservices vs. Service-Based Architecture](final_cards/microservices-vs-service-based-architecture.md)** — Default to service-based (4–12 coarse-grained domain services, shared DB) unless per-function elasticity with sub-second MTTS is a proven, funded requirement — then microservices is justified.
- **[Modular Monolith Architecture](final_cards/modular-monolith-architecture.md)** — Partition by domain from day one; enforce module boundaries with a lint/CI gate so the agent cannot couple modules silently across sessions.
- **[Service-Based Architecture](final_cards/service-based-architecture.md)** — 3–12 coarse-grained domain services sharing one database: cheaper than microservices, more agile than a monolith, and the right first step before any full microservices migration.

## Components & Modeling  (3)

- **[Identifying Components (Actor-Action & Workflow; avoid Entity Trap)](final_cards/identifying-components.md)** — Name components after actions, not nouns — if the name is circular ("manages tickets"), you are in the Entity Trap; redesign around workflows and actors instead.
- **[Identifying Microservices](final_cards/identifying-microservices.md)** — If 80% of requests to a set of services require orchestration together, merge them — otherwise the split is costing you every "-ility".
- **[Service Taxonomy & Domains](final_cards/service-taxonomy.md)** — Annotate every service entry point with its taxonomy type and domain; enforce completeness as a CI gate so grep is always the authoritative service inventory.

## Architecture Characteristics  (3)

- **[Fitness Functions](final_cards/fitness-functions.md)** — Write automated architectural tests only for measurable, significant characteristics at real risk of silent regression — triggered for structural/process gates, continuous for operational metrics that require real production data.
- **[Identifying & Prioritizing Architecture Characteristics](final_cards/identifying-characteristics.md)** — Derive at most seven driving characteristics from domain knowledge, explicit requirements, and translated business-stakeholder language — then enforce the top three as CI fitness gates.
- **[Residuality Theory](final_cards/residuality-theory.md)** — Treat every structural change (residue) as a named building block and record the stressor that forced it, so accumulated resilience survives into future sessions.

## Distributed Systems & Messaging  (14)

- **[Caching Topologies & Selection](final_cards/caching.md)** — Choose replicated for small, low-update reference data needing microsecond reads; choose distributed whenever data is transactional, update rate is high, or cache exceeds ~100 MB per instance.
- **[Compensating Updates](final_cards/compensating-updates.md)** — Never rely on compensating updates as a safety net — gate downstream consumers on explicit terminal state and treat compensation failures as critical alerts requiring manual resolution.
- **[Distributed Transactions Using Sagas](final_cards/distributed-transactions-using-sagas.md)** — Model cross-service transactional units as explicit state machines with async fire-and-forget messages; never hold cross-boundary locks, and only tag operations as sagas when they genuinely span multiple deployed services.
- **[Event-Driven Architecture: Anemic Events](final_cards/event-driven-architecture-anemic-events.md)** — Ask three questions before shipping any event schema: can a consumer determine what changed, whether to respond, and what the prior state was? If any answer is "no," enrich the payload with deltas.
- **[Events vs Messages](final_cards/events-vs-messages.md)** — Default to events (pub/sub) for broadcast state changes; switch to messages (point-to-point commands) only when processing order or direct request-reply is a hard requirement.
- **[Kafka vs. Standard Messaging](final_cards/kafka-vs-standard-messaging.md)** — Default to standard messaging for transactional payloads; reach for Kafka only when you have an unbounded operational data stream exceeding ~10k msg/s or requiring log replay.
- **[Microservices Aggregation Pattern](final_cards/microservices-aggregation-pattern.md)** — If query fanout exceeds ~10 services, replace runtime orchestration with an async-fed aggregator microservice that answers in a single local query.
- **[Multi-Broker Pattern](final_cards/multi-broker.md)** — Size broker count by ceil(peak_msg_per_sec / 11000); never add brokers speculatively — measure first, and pair with Thread Delegate Pattern if ordering matters.
- **[Orchestration vs Choreography](final_cards/orchestration-vs-choreography.md)** — Use choreography for simple bilateral data sharing; use a dedicated orchestrator only when you must aggregate responses from two or more services into a single model.
- **[Preventing Data Loss When Using Messaging](final_cards/preventing-data-loss-when-using-messaging.md)** — Use persisted queues + synchronous send + client acknowledge mode + Last Participant Support (LPS) to eliminate all three async messaging data-loss windows.
- **[Producer Control Flow Pattern](final_cards/producer-control-flow-pattern.md)** — Set lower threshold at ≤50% of upper threshold; own every producer or skip the pattern.
- **[Request/Reply vs Async Notification](final_cards/reqreply-async.md)** — Ask "does the originating transaction have to wait for the result?" — if yes, request/reply; if no, async notification with two separate channels.
- **[The Ambulance Pattern](final_cards/ambulance-pattern.md)** — Route high-priority messages to a dedicated separate queue — never rely on message-priority headers in a shared queue, which starves normal traffic under sustained load.
- **[Thread Delegate Pattern](final_cards/thread-delegate.md)** — Route same-context messages to the same thread; run all other contexts in parallel — parallelism and ordering are not mutually exclusive when ordering is scoped to a context key, not the entire queue.

## Domain-Driven Design  (2)

- **[Bounded Contexts & Context Mapping](final_cards/bounded-context-mapping.md)** — When the same word means different things across a seam and changes keep breaking it, split into bounded contexts and put an ACL between them.
- **[Strategic vs Tactical DDD](final_cards/strategic-vs-tactical-ddd.md)** — Classify subdomains first; invest deep tactical modeling only in the core domain and keep thin layers everywhere else.

## Decisions & Governance  (6)

- **[A Framework for Stressor Analysis](final_cards/a-framework-for-stressor-analysis.md)** — Walk the nine architectural intersections asking "what stressors might emerge here?" — you don't need all stressors, only enough spread across the space so unknown unknowns land near a covered attractor.
- **[ADRs & Architecture Stories](final_cards/adrs.md)** — One ADR per decision, affirmative voice ("We will…"), never mutate a closed ADR — supersede it with a new one.
- **[Architecture as Code (ADL)](final_cards/arch-as-code.md)** — Express structural rules and operational contracts as executable tests (ArchUnit/ADL), not diagrams — a failing test is the only boundary an agent cannot forget.
- **[Risk Storming for Architects](final_cards/risk-storming-for-architects.md)** — Scope each session to one architectural characteristic; assess independently first, then converge; unknown or unproven technology is automatically high risk.
- **[Sacrificial Architecture](final_cards/sacrificial-architecture.md)** — Design for removal from day one: every seam is a potential sacrifice boundary.
- **[Trade-off Analysis](final_cards/tradeoff-analysis.md)** — Anchor every structural decision to a concrete business driver, derive the competing architecture characteristics it requires, then explicitly name what you are sacrificing — never compare options in the abstract.

## The Architect Role & Soft Skills  (2)

- **[Eliciting Drivers & Questioning Requirements](final_cards/recast-drivers.md)** — When a requirement is infeasible or over-specified, ask "why" iteratively until a concrete business concern surfaces — that concern, not the original statement, is the real requirement.
- **[The Role of a Software Architect](final_cards/the-role-of-a-software-architect.md)** — Record characteristics in CLAUDE.md, enforce component boundaries as CI fitness gates, and write ADRs — the agent's only memory is what it wrote down.
