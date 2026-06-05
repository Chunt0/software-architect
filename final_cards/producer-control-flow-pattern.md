# Producer Control Flow Pattern

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle
When a message channel starts to back up, a dedicated flow monitor detects the growing queue depth and sends a slowdown command to all upstream producers, introducing a configurable delay without stopping them. Once the channel drains past a lower threshold, the monitor signals producers to resume at full speed. This creates a self-healing, back-pressure (reactive throttling) loop that prevents broker crashes without manual intervention.

## When to apply
Apply this pattern when: (1) you own the producer code, (2) throughput is high enough that queue depth can spike faster than consumers can drain it, and (3) you need the system to recover automatically rather than relying on an operator to intervene. The trigger symptom is: queues fill up and crash the broker during load spikes, yet the producers themselves are healthy and could tolerate slight delays.

## Example
A trading system publishes equity trades to a queue consumed by a single trade-processor service. During a market open surge the queue depth climbs past 10,000 messages (the configured upper threshold). The flow monitor detects this and publishes a `delay=3000ms` control message to a dedicated `trade-control-flow` topic that every producer subscribes to. Each producer inserts a 3-second sleep before the next send. The flow monitor continues polling; once depth falls below 5,000 (the lower threshold, set to half the upper), it publishes `delay=0` and all producers resume normal pace. The asymmetric thresholds (10k/5k) prevent the erratic oscillation that would occur with tightly spaced bounds (10k/9k), giving the system a stable low-throughput window long enough to clear the backlog.

## Trade-off
The pattern is highly intrusive: every producer must be modified to subscribe to the control-flow topic, read the delay value, and apply it before each send. Producers you do not own (third-party systems, legacy services) cannot participate. The delay is binary — full speed or fixed-millisecond pause — not proportional to actual queue depth, so the slowdown may be more aggressive than necessary. Asymmetric threshold tuning requires care: thresholds set too close together cause erratic oscillation; too far apart leave producers throttled longer than needed. There is also a window between threshold breach and producer acknowledgment of the control message during which the queue continues to grow.

## Heuristic
- **Small:** A single queue feeding one consumer rarely needs this pattern; a dead-letter queue and a restart script is simpler. Add producer control flow only if queue crashes have actually occurred.
- **Medium:** Set upper threshold in the hundreds to low thousands; set lower threshold at 40–50% of upper to avoid oscillation; use a shared in-process flag (if producers are threads, not services) before escalating to a broker-level control topic.
- **Big:** Treat the flow monitor as an independent service; externalize both thresholds and the delay value as runtime configuration (not build-time constants) so ops can tune without redeployment; instrument control-flow state transitions as structured events so dashboards show how often and how long the system enters throttle mode.

## Agent-build note
The pattern requires three co-located concerns: the flow monitor, the control-flow topic, and the producer-side listener thread. An agent navigating by grep must be able to find all three quickly. Name them consistently — e.g., `FlowMonitor`, `control-flow-queue`, `ControlFlowListener` — and document the contract (message schema for `delay` field, threshold constants, topic name) in `CLAUDE.md` so it survives session boundaries. Add a Bash fitness gate in CI that asserts: (1) every producer class contains the delay-application call before the send, and (2) the threshold constants satisfy `lower_threshold <= upper_threshold / 2`. This enforces the oscillation-avoidance invariant as a checked rule rather than a convention the agent must remember. Because the pattern is intrusive, add a lint check that flags any new producer class that does not import or extend the control-flow listener base — catching the easy mistake of an agent writing a new producer without wiring it into the throttle loop.
