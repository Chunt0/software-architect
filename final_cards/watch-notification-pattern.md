# Watch Notification Pattern

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle
When a source system needs to push state changes to interested consumers, eliminate the external broker by having consumers self-register their callback address, then have the source connect-send-disconnect to each registrant on change. The broker becomes internal and embedded, not a shared external dependency.

## When to apply
Apply when a single authoritative source (configuration server, feature-flag store, secrets vault, routing table) must fan out change notifications to an unpredictable or growing set of consumers, and you want to avoid the topology risks of a centralized broker: single point of failure, connection saturation, or cross-domain coupling.

## Example
A configuration server holds service timeouts and feature flags. Instead of publishing to a shared RabbitMQ topic (service broadcast pattern) or domain-scoped brokers (domain broadcast pattern), each microservice on startup calls a `/register` endpoint, passing its own internal queue address (e.g., embedded ActiveMQ or HornetQ) or a REST callback URL. The config server maintains an in-memory registry. When a value changes, it iterates the list, doing a point-to-point connect-send-disconnect to each entry. If a service has crashed, the connection attempt fails and the config server automatically deregisters that entry — the registry self-heals. When the service restarts, it re-registers and pulls the current value at that moment.

## Trade-off
You eliminate the external broker as a single point of failure and remove the performance bottleneck of a shared topic, but you shift complexity into the config server: it must now manage a registry, handle connection failures gracefully, and fan out sequentially (or in parallel) to N registrants. Under high churn (rapid restarts, ephemeral containers) the registry can become stale between change events. The service broadcast pattern is simpler to implement when the broker is already present and reliability is the broker's problem; the watch pattern wins when you cannot afford that shared dependency or when you need the source to own delivery guarantees directly. The domain broadcast pattern is a middle ground but still carries per-domain broker SPOFs.

## Heuristic
**Small:** Use the watch pattern freely — no external broker to operate, embed the queue in each process, and a flat registry in memory is trivial to manage at small scale.
**Medium:** Prefer watch over a shared broker when services cross security or domain boundaries, or when broker operational cost (provisioning, monitoring) outweighs the simplicity gain; use it with a persistent registry (database or ZooKeeper) so registrations survive source-server restarts.
**Big:** Watch pattern is viable but requires a durable, distributed registry, retry/backoff on fan-out, and dead-letter handling for repeatedly unreachable registrants; at large scale the fan-out loop becomes a latency concern — consider parallelizing notifications or layering a hybrid (watch + domain broadcast within a domain).

## Agent-build note
For an agent-built system, the watch pattern's self-maintaining registry is a natural fit: the agent can grep for all `register` call sites to understand the full consumer surface without tracing a broker's topic subscriptions. Encode the registration contract as a typed schema (e.g., a Zod or Pydantic model for the callback payload) and gate it in CI so the agent cannot silently break the interface across sessions. Store the registry deregistration logic in a clearly named function (e.g., `deregisterOnFailure`) rather than inline — the agent will locate and reason about it by name during future changes. Add a CLAUDE.md note identifying the config server as the watch-pattern source so the agent does not accidentally introduce an external broker when adding new consumers. A Bash fitness gate that asserts no service imports a shared broker client library (other than embedded queue wrappers) enforces the brokerless topology without relying on convention.
