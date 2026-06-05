# Stovepipe Architecture Anti-Pattern

**Theme:** Anti-Patterns
**Tier:** All tiers

## Principle

Stovepipe architecture is an ad hoc collection of ill-related ideas, concepts, and components that accumulate without intentional structure, producing a brittle system that is hard to change. It emerges not from a single bad decision but from the absence of architecture — each feature or integration bolted on without re-evaluating the structural whole.

## When to apply

Reach for this pattern when you notice: new features are being appended to an existing module without examining cohesion; a microservices graph is growing unexpected inter-service calls after routine changes; or an ecosystem of applications is growing by adding new apps with point-to-point connections rather than via a shared integration plan.

## Example

A well-formed monolithic order-entry system accretes purchase-order management, then inventory reporting, then ML order analytics, then video streaming, then e-book download — each bolted on without revisiting structure. The result is either a sprawling monolith or a cluster of systems all tightly coupled to one application. The same failure mode surfaces in microservices: three routine changes to services A, B, and F force those services to reach across the graph to D, E, A, B, and C in ways they never needed before — a well-structured architecture degrades into a "big ball of distributed mud" (a monolithic tangle expressed as distributed services).

## Trade-off

Bolting on delivers speed in the short term and requires no up-front architectural thought. The cost is compounding: each addition increases coupling, narrows future options, and raises the cognitive load of any subsequent change. The avoidance process (re-evaluate data needs, service granularity, and orchestration after every change) adds friction per change but prevents exponential growth in accidental complexity. Skipping that loop is the exact mechanism that creates stovepipes.

## Heuristic

After every structural change, ask three questions before closing the work: (1) Does this service or module now need data it did not need before? (2) Has service granularity shifted — should this be split or merged? (3) Am I adding orchestration or choreography paths that did not previously exist? If yes to any, revisit structure now, not later.

- **Small:** Apply the three-question check informally after each feature addition; bounded modules in a monolith are the main safeguard.
- **Medium:** Enforce the check as a mandatory step in your PR/review process; integration seams between internal services must be explicitly justified.
- **Big:** Codify the re-evaluation loop as a formal architectural governance gate (fitness function or ADR trigger) executed on every deployment; include an integration architecture layer that governs inter-application communication patterns across the ecosystem.

## Agent-build note

An AI agent is especially susceptible to this anti-pattern: without persistent memory across sessions, the agent cannot naturally "sense" that three separate changes have collectively degraded structure. Counter this with enforced mechanisms rather than convention. Use dependency-analysis fitness functions (e.g., a Bash script that counts inter-service call edges in the graph and fails CI above a threshold) so structural drift is caught automatically. In CLAUDE.md, record the explicit architectural intent and the three-question check as a mandatory step — not as prose the agent may skip, but as a checklist gated in the workflow. Prefer bounded, locally-readable modules: if understanding a change requires reading more than three files, that is a signal the stovepipe has already started. Lint rules or schema constraints that prevent cross-domain imports without an explicit adapter are a greppable, enforceable guard against ad hoc coupling.
