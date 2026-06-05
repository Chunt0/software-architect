# BASE & Eventual Consistency

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle

When a unit of work spans multiple independently-committed service databases, ACID (atomicity, consistency, isolation, durability) is structurally unavailable — each commit is isolated to its own service, so the classic all-or-nothing guarantee cannot be formed. The distributed alternative is BASE (basic availability, soft state, eventual consistency): accept that data will be transiently inconsistent across services, and choose a synchronization pattern that converges all sources to a consistent state without coupling services or blocking the user. The transaction boundary is at the service level, not the request level — this is what enables releasing the user early and cleaning up asynchronously.

## When to apply

Reach for this card whenever a business operation requires writes to more than one independently-deployed service with its own database — any microservice saga, cross-domain workflow, or multi-owner data deletion. Concrete triggers: deleting a user who has records in three services; placing an order that touches order, payment, and inventory domains; propagating a status change to downstream subscribers. If all writes share one database, use ACID instead — BASE is the fallback, not the default.

## Example

A customer unsubscribes, triggering a delete of customer 123 from three services: customer-info, wishlist, and preferences. Three patterns exist for achieving eventual consistency. Background synchronization uses a nightly batch job to detect the deletion and cascade it — simple to wire but it breaks bounded contexts, duplicates business logic (wishlist has a 6-month soft-delete rule that now lives in both the wishlist service and the batch job), and breaks agility because any schema change requires a matching batch change. Request-based synchronization has customer-info synchronously call wishlist and preferences before responding — it preserves the caller's apparent simplicity but degrades response time, fails if any downstream is unavailable, and leaves data in an indeterminate state if a mid-flight call fails because prior commits cannot be rolled back. Event-based synchronization has customer-info publish a `customer.deleted` event to a durable topic; wishlist and preferences are durable subscribers and each applies its own business logic independently — if a subscriber is down, it receives the event on reconnect, services remain decoupled, and response time is only marginally affected by the publish step.

## Trade-off

BASE gains response-time efficiency (user is released after the first committed step), service decoupling, and resilience to downstream unavailability. It surrenders the guarantee that all data sources are consistent at the moment the user gets a response — the window of inconsistency is real and observable by other consumers during that interval (soft state). Atomic distributed transactions can simulate all-or-nothing by using compensating updates and holding the user until cleanup completes, but the cost is response time proportional to all downstream steps and complexity in error paths. Eventual consistency distributes that error-handling work asynchronously but requires robust error handling for failed async updates (e.g., workflow event patterns for asynchronous failure recovery). Background synchronization appears to minimize coupling but is the worst option: it couples all databases to a single external process and scatters business logic.

## Heuristic

**Small (homelab/local):** If all writes are within one service/database, use a real ACID transaction — BASE adds complexity with no benefit. If you cross a service boundary at all, event-based synchronization with a durable queue is the right default even at small scale; it is simpler to reason about than request-based and avoids the background-sync trap.

**Medium (POC/internal/small-audience):** Use event-based synchronization across all real service boundaries. Avoid request-based synchronization; the probability of partial failure is low in a small system but the recovery story is still broken. Use a lightweight durable queue (Redis Streams, a managed queue, or a single broker) rather than a full event bus; keep the number of event types small and well-named.

**Big (enterprise):** Event-based synchronization with durable subscribers is the standard. Invest in the workflow event pattern (or saga orchestration) to handle async failures programmatically — do not rely on manual reconciliation. Prefer eventual consistency over atomic distributed transactions unless the business domain truly requires all-or-nothing guarantees visible to the end user; when atomic is required, implement it with an orchestrator and compensating updates, and document the compensating logic explicitly (see the Compensating Updates card).

## Agent-build note

An AI coding agent will naturally reach for request-based synchronization because the code reads like a straightforward sequential procedure — call service A, call service B, call service C, return. This looks correct and complete but embeds brittle coupling and partial-failure traps that are invisible until runtime. Enforce the event-based default mechanically:

- **Greppable pattern:** Name all cross-service event publishers with a consistent prefix (e.g., `publishEvent`, `emitDomainEvent`) so a Bash fitness gate (`grep -r "publishEvent\|http.*ServiceClient" src/`) can identify call sites and verify they are async-publish rather than synchronous calls to downstream services.
- **CLAUDE.md anchor:** Record the architectural decision "cross-service data propagation uses durable event topics; request-based fan-out is banned" in `CLAUDE.md`. Without this, a new agent session will re-derive the naive synchronous pattern from first principles when asked to add a new downstream service.
- **Bounded context guard:** Add a pre-commit or CI lint rule that flags any direct database cross-reference or shared schema import across service directories — this prevents the background-synchronization anti-pattern from appearing silently as the system grows.
- **Durable subscriber contract:** Codify subscriber idempotency as a type-level constraint (e.g., an `IdempotentHandler<T>` interface) so the agent cannot implement a new subscriber without also implementing an idempotency key check. This is recoverable-state insurance when a subscriber receives a replayed event after downtime.
- **Async failure observability:** Every durable subscriber's error path must emit a structured log event with `event_id`, `subscriber`, and `failure_reason`. Wire a CI check that greps for subscriber handler files and verifies each contains an error-path structured log. The agent can verify this gate via `bash ./scripts/check-subscriber-error-logs.sh` before merging.
