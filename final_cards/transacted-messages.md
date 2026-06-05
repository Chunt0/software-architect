# Transacted Messages

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle

When a single service must send multiple distinct messages to different queues, wrap those sends in a broker-level transaction (a transacted session or channel) so that all messages are released atomically on commit, or discarded atomically on rollback — preventing downstream services from acting on a partially-completed operation.

## When to apply

Reach for transacted messages when a single service must fan out different payloads to multiple point-to-point queues (not a broadcast topic) AND an in-process failure partway through that fan-out would leave some downstream services with a message they should not have received. The canonical trigger: you cannot use a single pub/sub topic because each recipient needs a different message format, different data, or the queue depth must be monitored independently for auto-scaling.

## Example

Service A receives a request and must send three distinct messages: a green message to Service B's queue, a green message to Service C's queue, and a blue message to Service D's queue. Without a transaction, A sends to B (B starts processing), sends to C (C starts processing), then crashes with an in-process exception before reaching D. B and C are now executing work that should never have started. With a transacted session (JMS: `session.createContext(Session.SESSION_TRANSACTED)`) or a transacted AMQP channel (RabbitMQ: `channel.txSelect()`), the messages sit staged in the broker until A calls `context.commit()` / `channel.txCommit()`. If A throws, it calls `rollback()` and all three messages vanish — B, C, and D never see them.

## Trade-off

The transactional boundary covers only the producer-to-queue leg; it does not extend into the consuming services. B, C, and D each manage their own transactional context when processing. This means you gain atomicity on the send side but you still need compensating transactions (sagas) or idempotency guarantees on the consumer side for true end-to-end consistency. The broker-level transaction also adds latency: messages are held in the broker until commit, so downstream consumers cannot begin work until the producer finishes all its processing and issues a commit. High-throughput scenarios will feel this delay.

## Heuristic

- **Small (homelab/local):** Avoid unless you are already running a broker that natively supports transactions (RabbitMQ, ActiveMQ). The operational cost of managing transacted sessions outweighs the benefit for low-volume, recoverable workflows — use retry + idempotency instead.
- **Medium (POC/internal/small-audience):** Use transacted messages only across real, distinct service boundaries where a partial send would cause incorrect downstream state that is hard to reverse. If you can collapse the fan-out into a single pub/sub topic with a uniform payload, do that first.
- **Big (enterprise):** Yes, with discipline. Transacted sessions are the correct primitive when point-to-point queues with heterogeneous payloads are required. Combine with dead-letter queues, consumer-side idempotency, and saga orchestration to cover the consumer transactional context that broker transactions cannot reach.

## Agent-build note

An AI agent making sweeping refactors can silently break the transactional boundary — for example, splitting a single method that held the session scope into two async calls, each with its own session. Protect against this with enforced guardrails: add a fitness-function gate (runnable via Bash in CI) that asserts every queue-send call within a multi-queue fan-out path is enclosed by the same session/channel object. Name transacted sessions consistently (`txSession`, `txChannel`) so grep-based navigation immediately reveals scope. Store the decision to use transacted messages (rather than sagas) in a short ADR in `CLAUDE.md` or inline in the producer service, so the agent can recover intent in a future session without re-deriving it from code shape alone.
