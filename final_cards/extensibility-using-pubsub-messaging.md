# Extensibility Using PubSub Messaging

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle

Publish/subscribe (pub/sub) messaging with topics decouples producers from consumers so that new downstream capabilities can be added without modifying the producer or the broker topology. The data is published once; any new subscriber simply subscribes to the topic and begins consuming — no upstream change required.

## When to apply

Reach for pub/sub when a single event stream (e.g., a bid placed, an order submitted, a sensor reading) needs to feed multiple independent consumers — especially when the set of consumers is expected to grow over time. The trigger is the pattern: "every time we add a new consumer, we have to modify the producer."

## Example

An auction site sends item bids to a topic. A bid-capture service (a durable subscriber — one that receives messages even while offline) reconciles winners. When a requirement arrives to add bid tracking, the bid tracker simply subscribes to the same topic; the producer is untouched. When analytics is added next, the bid-analytics service subscribes; still no producer change. In the equivalent point-to-point (queue) design each of these additions requires a new queue and a producer code change — the producer becomes a coupling bottleneck.

## Trade-off

Three costs come with pub/sub:

1. **Security / data access control.** With point-to-point queues the producer knows exactly who consumes the data. With a topic, any service that can reach the broker can subscribe. Topic-level credentials mitigate this but don't eliminate the exposure.
2. **Capacity and bottleneck with durable subscribers.** If a durable subscriber goes offline for an extended period, messages accumulate in the broker until it reconnects. At scale this creates memory pressure and potential broker-level bottlenecks.
3. **No queue-depth monitoring for auto-scaling.** Point-to-point queues expose a queue depth that a supervisor can query to scale consumers dynamically. Topics do not provide an equivalent metric, so the consumer-supervisor auto-scaling pattern is unavailable — consumer counts must be managed by other means.

## Heuristic

- **Small (homelab/local):** Avoid pub/sub unless you already have exactly two or more distinct consumers today; a single local queue is simpler and the auto-scaling loss doesn't matter.
- **Medium (POC/internal/small-audience):** Use pub/sub once you have — or clearly anticipate — two or more independent consumers of the same event. Accept the security and capacity trade-offs consciously; size broker retention to match expected offline windows.
- **Big (enterprise):** Default to pub/sub for any event that crosses service or team boundaries. Enforce topic-level ACLs, define durable-subscriber SLAs (maximum offline window), and instrument broker queue depth per subscription as a compensating monitoring mechanism.

## Agent-build note

An AI agent is likely to add features in rapid, localized bursts — exactly the scenario where producer modification would silently compound. Using pub/sub locks in extensibility as a structural constraint rather than a convention: new capabilities are a new subscriber file plus a subscription registration, detectable by grep (`grep -r "subscribe.*bid_topic"`) without reading producer code.

Encode the three trade-offs as enforced gates: add a fitness function in CI that fails if any new durable subscriber is declared without a corresponding broker-retention-limit configuration entry (prevents silent capacity creep). Store the security decision (who may subscribe to each topic) in a topic-ACL schema file that the agent can read and update — not in undocumented broker config. In `CLAUDE.md`, record the specific extensibility trigger that justified pub/sub (e.g., "producer would need modification for every new consumer") and which services are durable vs. non-durable subscribers; without this, a future agent session has no signal distinguishing an intentional topic from an accidental one and may revert to point-to-point queues when adding a new feature.
