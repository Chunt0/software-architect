# The Tradeoffs of Loose Coupling

**Theme:** Coupling & Modularity
**Tier:** All tiers

## Principle
Loose coupling is a worthy goal, but it is never free: every decoupling mechanism you add reduces workflow control, complicates error handling, and threatens data consistency in equal measure. The optimal design lives at a conscious balance point between coupling and decoupling, not at the extreme of either.

## When to apply
Reach for this card whenever you are tempted to replace direct service-to-service calls with fire-and-forget async messaging "to decouple everything." Also apply it when a design review reveals a total coupling level (CA afferent + CE efferent) that seems uncomfortably high and you are weighing whether to introduce a message bus.

## Example
A six-service order-entry system (order placement, notification, payment, inventory, warehouse, supplier) using REST calls has a total inter-service coupling level of 10. Replacing every REST call with pub/sub topics and point-to-point queues drops that number to 0 — but now order placement has no knowledge of whether payment was applied, whether inventory was actually decremented, or whether any downstream consumer is even running. A seat reservation that was never paid for can block other customers indefinitely. Recovering from a failed payment now requires saga orchestration and roughly 20 additional compensating messages, turning a simple flow into a complex distributed state machine.

## Trade-off
Full async decoupling buys zero inter-service coupling and independent deployability at the cost of four compounding liabilities: (1) **workflow control** — no service knows the end-to-end sequence; (2) **error handling complexity** — failures must be resolved via sagas or compensating transactions rather than a simple rollback; (3) **data consistency** — inventory can be decremented before payment clears; (4) **transaction state management** — distributed state must be threaded across many messages. Tighter coupling (e.g., synchronous REST for the critical payment leg) recovers those properties but reintroduces a shared failure surface. Neither extreme is right; the architecture must pick the balance that matches the tolerance for inconsistency and the cost of saga complexity.

## Heuristic
**Small (homelab/local):** Use direct calls everywhere; async messaging is operational overhead you cannot justify. Coupling level is irrelevant at this scale.

**Medium (POC/internal/small-audience):** Decouple across genuinely independent bounded contexts (e.g., notifications are a safe fire-and-forget) but keep synchronous calls for anything that requires a confirmed result before the workflow can proceed (payment, inventory reservation). Aim for a low total coupling level, not zero.

**Big (enterprise/high-traffic):** Zero inter-service coupling is achievable and sometimes necessary for independent scalability, but you must budget for saga patterns, consumer-driven contracts (CDC), and robust dead-letter handling. Fully async choreography is only appropriate when the business can tolerate eventual consistency for that workflow.

## Agent-build note
An AI coding agent is especially vulnerable to the hidden costs of extreme decoupling. With no human carrying workflow knowledge between sessions, a fully choreographed async system becomes nearly unreadable: the agent must grep across many services and queue definitions to reconstruct a single business flow, dramatically increasing the context needed for any change. Prefer synchronous calls for load-bearing workflow steps so the flow is local and legible in one file or one subagent context. Where async messaging is used, enforce the contract schema (e.g., JSON Schema or Protobuf) via a lint/CI gate so the agent cannot silently break consumers. Document the end-to-end order flow in `CLAUDE.md` as a numbered sequence; this acts as persistent agent memory that prevents the agent from re-deriving (and potentially misreading) the choreography on each session. For sagas introduced to handle failures, add a fitness function (a Bash-run integration test covering the compensating path) so the agent gets fast deterministic feedback when it breaks a rollback leg.
