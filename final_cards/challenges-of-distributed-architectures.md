# Challenges of Distributed Architectures

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle

Distributed architecture introduces nine distinct decision points — each with genuine trade-offs — that do not exist in monolithic systems. Choosing to distribute is not a single decision but a cascade of nine: service granularity, shared functionality, workflow management, communication protocols, decomposition patterns, contract management, distributed transactions (transactional sagas), database style, and architecture style. Every one of these must be actively decided, not defaulted.

## When to apply

Reach for this card the moment a design moves any boundary across a network: splitting a monolith, extracting a service, adding an async queue, or adopting microservices. Also apply when an existing distributed system starts exhibiting pain — tight coupling, data inconsistency, contract drift, workflow failures — to identify which of the nine challenges is the actual root cause.

## Example

An AI agent builds an order-processing system and naively extracts three microservices (orders, inventory, payments). It must now answer all nine challenges simultaneously: How large should each service be (granularity)? Where does shared validation logic live — replicated, in a shared library, or in a shared service (shared functionality)? Does checkout call services in sequence via an orchestrator, or do services react to events via choreography (workflow management)? Do services call each other synchronously over REST or asynchronously via a message broker (communication protocols)? If a payment fails after inventory was reserved, how does consistency get restored — an atomic distributed transaction or an eventual-consistency saga pattern (distributed transactions)? Each wrong default compounds into a system that is harder to reason about than the original monolith.

## Trade-off

Each of the nine challenges trades one quality against another. Choreography (event-driven, decentralized coordination) buys scalability and responsiveness but loses explicit workflow control and makes error handling harder to observe. Orchestration (centralized controller) gives control and clearer error recovery but introduces a bottleneck and couples services to the orchestrator. Strict contracts between services reduce integration surprises but slow the rate of independent change; loose contracts allow evolution but push schema drift failures to runtime. Atomic distributed transactions (two-phase commit) give strong consistency but impair availability and performance; sagas with eventual consistency (compensating transactions) scale better but require explicit compensation logic and tolerate temporary inconsistency. Decomposing via component-based extraction is iterative and lower-risk; tactical forking (duplicate-then-sculpt) is faster to start but inflates the codebase and defers cleanup cost.

## Heuristic

**Small (homelab/local):** Default to a monolith. None of the nine challenges apply until you actually cross a network boundary. Avoid the trap of pre-emptively distributing because it feels modern.

**Medium (POC/internal/small-audience):** Introduce at most one or two service boundaries where operational independence genuinely matters (e.g., a separate async worker for background jobs). Explicitly decide each applicable challenge before coding — document the choice and the rejected alternative in an ADR. Use service-based architecture (coarse-grained services sharing a database) before jumping to microservices.

**Big (enterprise):** All nine challenges are live simultaneously. Maintain a decision register covering each one. Use hybrid architecture styles — not every bounded context needs the same granularity or communication protocol. Enforce contracts with schemas and versioning gates; treat contract drift as a build failure.

## Agent-build note

An agent navigates a distributed codebase by search and grep, not mental maps. Each of the nine challenges should be encoded as a greppable, named pattern in the repo: name orchestrators consistently (`*Orchestrator`, `*Saga`), co-locate contract schemas with the service that owns them, and record each challenge decision in an ADR file with a consistent prefix (`adr-granularity-*.md`, `adr-contracts-*.md`) so a future session can locate them without context. Add CI fitness-function gates (Bash scripts runnable by the agent) that assert architectural invariants: no synchronous cross-service calls where async was decided, no schema changes without a version bump. Because the agent forgets conventions across sessions, push every decided constraint into an enforced mechanism — a schema validator, a lint rule, a test — never into a prose convention. Record the current architecture style and active saga pattern names in CLAUDE.md so any new session starts with a minimal but correct picture of the distributed topology.
