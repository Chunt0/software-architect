# Channel Monitoring Pattern

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle
The channel monitoring pattern gives a system programmatic, non-consuming visibility into the current state of an event channel — specifically queue depth (pending message count) and consumer count — without dequeuing any messages. It is a foundational reactive architecture (event-driven self-awareness) pattern that other elasticity patterns depend on: you cannot spin consumers up or down intelligently without first knowing what is accumulating.

## When to apply
Apply this pattern the moment a service reads from a queue and you need the system to react to backpressure — scaling consumers, raising alerts, or throttling producers — rather than relying on manual dashboards or external operators. The trigger symptom is: "the system looks fine but I cannot tell programmatically whether messages are piling up."

## Example
A trading system publishes equity orders to a `trade-equity-queue`. During a market spike, the single consumer processes 13 messages and the monitor shows depth 13, 12, 11, 10 — confirming the queue is draining. Without the monitor, the system appears healthy (orders arrive and are logged) but no code can detect a growing backlog. With the monitor in place, the supervisor consumer pattern can fire when depth crosses a threshold and spin up additional receivers in parallel. In the demo, the system handles ~2,000–3,000 messages/second with no measurable throughput penalty from the required prefetch configuration.

## Trade-off
Getting message count is not free or uniform across brokers. In JMS/ActiveMQ, the only API is `QueueBrowser.getEnumeration()` — which takes a full queue snapshot at that instant; on deep queues this is expensive in memory and latency. In AMQP/RabbitMQ the count API exists but always returns zero unless the consumer sets `prefetch count = 1` (QoS basic.qos), disables auto-commit, and manually acknowledges each delivery — a behavior change that must be applied to every consumer touching the monitored queue. Setting prefetch to 1 limits in-flight batch size, which can reduce throughput under very high volume if consumers are slow processors. JMS 2.0 provides no improvement over JMS 1.x on this front.

## Heuristic
- **Small:** Poll queue depth on a fixed interval (e.g., every 5 s) using a simple script or broker management UI; no dedicated monitor component needed.
- **Medium:** Embed a lightweight monitor loop alongside the consumer process; emit depth + consumer-count as structured log lines or metrics, alert when depth exceeds a fixed threshold (e.g., > 100 for 30 s).
- **Big:** Run the monitor as an independent service feeding an observability pipeline (Prometheus/Grafana, CloudWatch, Datadog); use the depth + consumer-count tuple as the input signal to an auto-scaling rule or the supervisor consumer pattern for dynamic receiver elasticity.

## Agent-build note
An agent has no ambient awareness of queue state between sessions. Hard-code the monitoring endpoint URL and queue name in `CLAUDE.md` so the agent can grep and find them without re-reading broker configuration. Add a Bash fitness gate in CI that hits the broker management API (e.g., RabbitMQ HTTP API at `/api/queues`) and fails the build if the monitor component is absent or if the prefetch setting is missing from consumer configuration — enforcing the QoS requirement as a checked invariant rather than a convention. For RabbitMQ specifically, add a lint rule or schema check asserting `prefetch_count = 1` in the consumer options object; this prevents the silent zero-count bug from being re-introduced across agent sessions that lack memory of why the setting exists. The monitor's depth/consumer-count output should go to stdout as structured JSON so a subagent running a health-check hook can parse it directly with `jq` without needing a UI.
