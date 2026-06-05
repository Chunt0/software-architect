# Preventing Data Loss When Using Messaging

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle

Asynchronous messaging introduces three discrete data-loss windows — send to queue, dequeue by consumer, and consumer-to-database persistence — each requiring its own explicit mitigation. Using persisted queues with synchronous send, client acknowledgement mode, and Last Participant Support (LPS) eliminates data loss at every hop without requiring custom frameworks.

## When to apply

Apply whenever a service publishes a message to a broker that a downstream service must durably process (fire-and-forget pipelines, event-driven microservices, async command buses). Trigger immediately if any hop uses auto-acknowledge mode, in-memory queues, or fire-and-forget sends — those are live data-loss surfaces.

## Example

Service A sends order data to a queue; Service B dequeues it and writes to a database. Three failure points exist: (1) Service A crashes after sending but before the broker persists — mitigated by synchronous send, which blocks until the broker confirms persistence. (2) Service B dequeues the message and crashes mid-processing — auto-acknowledge mode (the default) already removed the message; using client acknowledge mode instead keeps the message on the queue, locked to Service B's client ID, until Service B explicitly acknowledges. (3) Service B writes to the database but crashes before acknowledging the queue — LPS resolves this by making acknowledgement to the queue the absolute last action after a successful database COMMIT, ensuring the message is only removed once data is safely stored.

## Trade-off

Synchronous send adds per-message round-trip latency over async fire-and-forget. Client acknowledge mode holds messages in-flight on the broker, consuming broker memory and potentially causing queue backlogs if a consumer stalls without dying cleanly. LPS requires the consumer to coordinate a database COMMIT before releasing the queue lock, which couples message processing to database transaction timing and can slow throughput. The alternative — accepting data loss — is almost never acceptable, but teams frequently default to it by leaving auto-acknowledge enabled. At higher scale, these guarantees can become bottlenecks; exactly-once semantics may need to be replaced or augmented with idempotent consumers and deduplication.

## Heuristic

**Small (homelab/local):** Use persisted queues and client acknowledge from day one — the configuration cost is near zero and rollback is painful. Auto-acknowledge is only acceptable for truly throwaway telemetry.

**Medium (POC/internal/small-audience):** Enforce all three mitigations (synchronous send + client acknowledge + LPS) on any queue that carries business data. Document which queues are intentionally fire-and-forget and why.

**Big (enterprise):** All three mitigations are mandatory on every business-critical queue. Supplement LPS with idempotent consumers and message deduplication IDs for at-least-once delivery scenarios. Add dead-letter queues (DLQ) for messages that exhaust retries so no message silently disappears.

## Agent-build note

An agent is at high risk of defaulting to the messaging library's out-of-the-box settings (usually auto-acknowledge, in-memory queues) during initial scaffolding and never revisiting them. Enforce the three mitigations as ENFORCED code-level defaults, not conventions: create a shared messaging wrapper/factory that configures synchronous send, persisted queues, and client acknowledge by default — make the unsafe variant require an explicit opt-in flag. Add a fitness-function CI gate (Bash grep or AST check) that fails the build if raw broker client calls appear outside the approved wrapper, preventing the agent from bypassing the guardrails in a later session. In CLAUDE.md, document that all queues carrying business data must use the wrapper, and name the three loss windows explicitly so the agent can pattern-match during future modifications. LPS sequencing (database COMMIT before queue ACK) is easy to invert accidentally during a fast refactor — a unit test that stubs a database failure and asserts the message remains on the queue is the cheapest durable guard.
