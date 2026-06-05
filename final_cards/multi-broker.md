# Multi-Broker Pattern

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle
When a single message broker (e.g., RabbitMQ, ActiveMQ, Solace) becomes the throughput bottleneck, deploy multiple independent broker instances and distribute load across them via round-robin — treating them as one logical unit. Each standard broker tops out around 11,000 non-persisted messages/second (3,000–4,000 persisted); adding brokers multiplies that ceiling linearly.

## When to apply
Apply when the aggregate send rate from all producers measurably approaches or exceeds a single broker's throughput ceiling, and switching to Apache Kafka is not feasible (licensing, operational constraint, or technology lock-in). The diagnostic signal: total inbound message rate > ~11,000 msg/s non-persisted (or > ~4,000 msg/s persisted) through one broker instance, causing backpressure, queue growth, or broker crashes that cascade to producers.

## Example
Three services each emit 4,000 messages/second (12,000 total) to a single broker capped at 11,000 msg/s — a deficit of 1,000 msg/s that eventually crashes the broker and all dependent services. Spinning up two broker instances (each with identically named queues) and having each service round-robin sends between them means each service sends 2,000 msg/s to each broker; the three services together deliver 6,000 msg/s to each broker — well under the 11,000 cap, leaving 5,000 msg/s headroom per broker (10,000 msg/s combined). Four brokers raise the combined ceiling to 44,000 msg/s. This pattern is especially useful for high-volume logging pipelines or observability metric ingestion where Kafka is out of reach but throughput demands are real.

## Trade-off
Throughput and scalability improve linearly, but FIFO (first-in, first-out) ordering is lost: message 1 sent to broker A and message 2 sent to broker B may be consumed out of order. This is the same ordering loss present with competing consumers on a single queue, so the pattern does not introduce a new class of problem — but it does prevent any recovery of order without additional coordination. Combine this with the Thread Delegate Pattern (broker affinity per context/key) to recover ordering where needed. Additional costs: more broker instances to operate, potential licensing cost multiplication, and more connection management in each producer client.

## Heuristic
- **Small (homelab/local):** Never. A single broker is almost always sufficient; adding brokers adds ops complexity for no gain at this scale.
- **Medium (POC/internal/small audience):** Only if you have a concrete measured throughput problem against a single broker and Kafka is genuinely off the table. One extra broker instance is the upper bound — stay at two total.
- **Big (enterprise):** Yes, with discipline. Size the broker count by the math: `ceil(peak_msg_per_sec / 11000)` for non-persisted, `ceil(peak_msg_per_sec / 4000)` for persisted. Pair with the Thread Delegate Pattern if any consumer requires ordered delivery. Do not add brokers speculatively; capacity-test first.

## Agent-build note
The round-robin connection logic in each producer is the sole critical seam: encode broker-list configuration as an explicit environment variable or config file (e.g., `BROKER_URLS=broker-a:5672,broker-b:5672`) so the agent can grep the value without tracing runtime state. Express the broker count as a named constant or config key — not a magic number — so the agent can find and update it in one location. Add a CI fitness function (a Bash-run throughput smoke test or a queue-depth assertion) that fails if the aggregate send rate exceeds `n_brokers * 11000`; this enforces the capacity math as a gate rather than a convention. If the system later needs ordered delivery, encode a lint or ADR-comment rule (e.g., `# ORDERING: requires thread-delegate pattern — see ADR-007`) at the producer send site so the agent recovers the constraint when regenerating or refactoring that code.
