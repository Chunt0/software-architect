# Supervisor-Consumer Pattern

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle

A supervisor component periodically polls a queue's depth (pending message count), divides that count by the number of competing service instances, and dynamically spins up or tears down consumer threads (event consumers) up to a configured maximum — so a single service instance scales its concurrency elastically in response to varying load without spawning new service instances.

## When to apply

Apply when a service has a queue-backed endpoint (east-west inter-service messaging or any command/event channel) whose throughput spikes unpredictably and where response-time consistency matters. The key trigger: you are about to add service instances purely for throughput — reach for this pattern first, because starting a thread costs ~1–2 ms versus hundreds of milliseconds for a new service instance.

## Example

A customer service exposes a `get-name` queue endpoint consumed by dozens of other services. With a single consumer thread, all requests serialize; if `get-name` takes 300 ms, 500 queued requests back up serially. Adding the supervisor-consumer pattern inside that service: the supervisor wakes every 1,000 ms, reads the queue depth (say 1,000 pending), divides by 2 running instances (500 each), caps at 500 max consumers, and starts the difference above the current count. All 500 messages now execute concurrently — wall-clock latency stays at ~300 ms regardless of burst size. When the burst clears the supervisor removes the excess consumer threads, returning to an idle count of 1.

## Trade-off

**Gains:** Programmatic elasticity within a single process; consistent response time under burst load; cheaper scale-out than new instances; precise thread and memory reclamation during idle periods.

**Costs/risks:** Increased code complexity (supervisor + consumer lifecycle management); risk of thread saturation — if the max consumer threshold is set too high, the service starves its own non-queue processing paths of threads; uncapped growth can trigger out-of-memory conditions; multi-threaded consumer code must be thread-safe. The idle consumer count can be tuned upward for known baseline throughput, and machine learning heuristics can inform that baseline, but each addition raises operational complexity.

## Heuristic

**Small (homelab/local):** Skip it — a single consumer thread and a simple loop is enough; the pattern's complexity is not justified at negligible load.

**Medium (POC/internal/small-audience):** Apply only when a queue endpoint is the measured bottleneck. Set a conservative `MAX_CONSUMERS` (e.g., 50–100), poll every 1–2 seconds, and keep `IDLE_CONSUMERS = 1`. Prefer a battle-tested thread-pool abstraction over hand-rolled supervisor code.

**Big (enterprise):** Apply as a standard pattern for any high-volume queue-backed service endpoint. Tune `MAX_CONSUMERS` against memory budgets, thread-pool limits, and downstream connection pool caps (e.g., database connections). Monitor queue depth and active consumer count as first-class metrics; feed them into autoscaling decisions for the service instances themselves.

## Agent-build note

The supervisor-consumer pattern is a good fit for agent-built systems but requires enforced guardrails rather than convention. Encode `MAX_CONSUMERS`, `IDLE_CONSUMERS`, and `POLL_FREQUENCY_MS` as typed constants or schema-validated config — not magic numbers scattered in code — so grep and a code review agent can locate every tuning knob in one place. Add a fitness-function gate (Bash CI check) that asserts no consumer-start path bypasses the max-threshold check; this prevents an agent's fast sweeping refactor from silently removing the guard. Because the pattern is inherently multi-threaded and an agent cannot reason about concurrent state as easily as sequential state, keep the supervisor class small and single-responsibility (poll → compute delta → add/remove threads only), and push all business logic into the consumer class so the agent can test each in isolation. Document the idle-count rationale and max-threshold calculation in CLAUDE.md or an inline ADR so a future agent session can recover the intent without re-deriving it from load tests.
