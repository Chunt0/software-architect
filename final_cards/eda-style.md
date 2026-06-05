# Event-Driven Architecture

**Theme:** Architecture Styles
**Tier:** All tiers

## Principle

Event-Driven Architecture (EDA) is an architecture style in which components — called event processors (services) — communicate exclusively through asynchronous events rather than synchronous requests. An initiating event (the trigger that starts a workflow) is published to an event channel (broker/queue/topic); event processors react by doing work and emitting derived events (also called processing events) that other processors may consume, with no processor waiting on any other. The result is maximum decoupling, parallel execution, and fault isolation — but at the cost of testability, determinism, and error-handling complexity.

## When to apply

Reach for EDA when:
- The business domain is described in event language ("a bid was placed," "a payment was applied," "inventory was updated") rather than request language ("calculate total," "get user").
- The system must handle non-deterministic, multi-path workflows where a single action fans out to many independent downstream reactions.
- Operational characteristics are the priority: the system must score high on scalability, elasticity, fault tolerance, and performance simultaneously — EDA rates five stars on all four.
- You need to hot-swap or redeploy individual services during live processing without stopping the rest of the system (durable queues absorb events while a service is down).

Do not apply when: data integrity requires strict ACID transactions and tight consistency; most processing is inherently synchronous (the user must wait for a result before continuing); or precise, deterministic event ordering is a hard requirement.

## Example

An online book-purchase workflow illustrates EDA in a system an agent might build. The initiating event is `purchase.book`. Order Placement, Payment, and Inventory services all subscribe; they fire concurrently. Payment emits `payment.applied`; Notification and Fulfillment react. Inventory emits `inventory.updated`; Warehouse reacts to trigger restocking. The user gets a confirmation response immediately (fire-and-forget responsiveness) while five background processors run in parallel — something a synchronous request chain cannot provide without blocking. The same durable-topic mechanism means a Notification service restart during peak load loses no events; messages queue and drain when it comes back up. The flip side: if Payment and Inventory both react to `order.placed` simultaneously and Payment fails halfway, there is no transaction boundary to roll back Inventory — compensating events must be designed explicitly.

## Trade-off

| Force | EDA | Request-Based |
|---|---|---|
| **Performance / responsiveness** | ★★★★★ — async parallel fan-out; user does not wait | Lower — caller blocks until all steps complete |
| **Scalability / elasticity** | ★★★★★ — back-pressure built in at every queue | Harder — must scale the full synchronous call chain |
| **Fault tolerance** | ★★★★★ — services are fully independent islands | Lower — one downstream failure breaks the call chain |
| **Testability** | ★☆☆☆☆ — scenario tests are non-deterministic; timing-dependent | Higher — deterministic call graph is easy to trace and assert |
| **Error handling** | Very hard — no central state; recovery requires compensating events, dead-letter queues, replay logic | Straightforward — exceptions propagate up the call stack |
| **Event ordering** | Hard to guarantee | Trivial — sequential by definition |
| **Data consistency** | Eventual consistency only | ACID transactions possible |
| **Simplicity / cost** | ★☆☆☆☆ — broker infrastructure, schema contracts, workflow debugging all add cost | Higher — standard call/return is universally understood |

The core tension: every advantage of EDA (decoupling, parallelism, fault isolation) comes from the fact that no processor knows or cares what others are doing — and that same ignorance is the source of every disadvantage (error propagation, ordering, consistency).

## Heuristic

**Small (homelab/local):** Avoid EDA by default. The infrastructure cost (broker, schema contracts, dead-letter handling) exceeds the benefit for a single-node or low-traffic system. Use direct function calls or simple REST. Reserve EDA for a genuinely async side-channel (e.g., background email, audit log) where fire-and-forget is fine and error recovery is unimportant.

**Medium (POC/internal/small-audience):** Apply EDA only across real service boundaries with a genuine async or fan-out requirement. A single broker (e.g., Redis Streams, RabbitMQ) is acceptable. Design explicit dead-letter queues and compensating events before writing happy-path code — retrofitting error handling in EDA is far harder than in request-based systems. If most flows are synchronous (user waits for outcome), stay request-based and add EDA only for the async tail (notifications, audit).

**Big (enterprise):** EDA is the right default for internal service communication when throughput, elasticity, and fault tolerance are priority characteristics — especially combined with microservices, where both styles reach five stars on operational characteristics. Invest in a durable, persistent broker (Kafka, Pulsar) with defined schema contracts (Avro/Protobuf registry), explicit workflow orchestration for complex multi-step saga patterns, and observable tracing across event chains. Enforce contract versioning as a CI gate; breaking schema changes in a live broker are among the hardest failures to recover from.

**Cross-cutting rule:** Listen to the language of the domain. If stakeholders say "when X happens, Y and Z should react" — that is EDA. If they say "the user submits a form and needs an immediate confirmed result" — that is request-based. Mixing both in one system is normal; the mistake is using EDA for synchronous flows to appear modern.

## Agent-build note

EDA is one of the hardest architecture styles for an AI coding agent to maintain alone, for concrete reasons:

- **Non-deterministic flows defeat grep-based navigation.** In request-based code, the agent can trace a call chain by following imports and function calls. In EDA, the link between a publisher and its consumers lives in broker subscriptions, not in code imports — the dependency is invisible to grep. Mitigate by maintaining an event catalog in CLAUDE.md or a versioned `events/` directory: each event type in its own schema file, with a comment listing known publishers and consumers. A Bash-run fitness gate (`grep -r "EventType" src/ | wc -l > 0`) can assert a minimum consumer count.

- **Error-handling paths are the first thing a fast-moving agent omits.** Dead-letter queue wiring, idempotency keys, and retry policies are not on the happy path and will be skipped in any session that does not explicitly encode them. Add a CI gate (or a `pre-push` hook) that asserts: every queue declaration in infrastructure code has a corresponding DLQ configuration. Encode this as a test, not a comment.

- **Schema contracts must be enforced, not documented.** An agent that changes a derived event's payload schema will break all downstream consumers — often silently, because async consumers do not fail at startup. Use a schema registry (or even a JSON Schema file committed to `events/`) and add a CI step that validates all event payloads against the registered schema before merge. This is the EDA equivalent of a type system for inter-service contracts.

- **Scenario testing requires explicit test harnesses the agent can run.** Unit tests per processor are easy; end-to-end scenario tests require spinning up a broker and injecting an initiating event, then asserting derived events appear. Provide a `docker-compose.test.yml` (or equivalent) and a deterministic test fixture the agent can invoke via `bash run-scenario-tests.sh`. Without a runnable scenario test, the agent cannot verify that a change to one processor did not break the event chain.

- **CLAUDE.md should record the event topology.** Because the agent forgets cross-session context, embed a diagram or structured list of `initiating event → processor → derived event` chains directly in CLAUDE.md. A subagent spawned to modify the Payment processor needs to know — without reading all services — which downstream consumers depend on `payment.applied`.

- **Blast-radius containment:** EDA's decoupling is also its danger for agent-built systems — a schema change can break N consumers across N files. Before any agent session that touches an event schema, run a grep across all services for that event type to enumerate the blast radius, then update all consumers in the same commit. A pre-commit hook that runs this grep and prints a warning when a schema file changes is inexpensive and high-value.
