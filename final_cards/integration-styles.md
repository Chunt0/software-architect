# Integration Styles

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle

Four integration styles exist — file transfer, shared database, remote procedure invocation (RPI), and messaging — each with distinct coupling, data-ownership, and operational trade-offs. No single style is universally best; the right choice is determined by latency tolerance, firewall topology, data ownership requirements, and the need for async or broadcast communication. Choosing wrong locks you into the wrong failure modes before the first service is deployed.

## When to apply

Reach for this card at any integration boundary: when two services, systems, or subsystems need to share data or trigger behavior. Also apply when evaluating whether to add a message broker, call a REST endpoint, or just give two services access to the same database — the decision made here shapes the coupling, schema-evolution latitude, and operational footprint of the entire seam.

## Example

A trade-processing platform illustrates all four styles in escalating sophistication. Overnight batch settlement files work perfectly as file transfer — no real-time need, cheap, universally readable by any platform. A legacy reporting tool that still reads the core OLTP database is shared database integration: zero ceremony to wire up, but every schema migration now requires coordinating the reporting tool, and ORM caches (Hibernate, SQLAlchemy) become inconsistent because they assume exclusive database ownership. A mobile API that calls the trade service over REST is RPI: data ownership is preserved (the trade service owns its schema), external firewall traversal is straightforward via HTTPS, but the mobile client is synchronously coupled — if the trade service is down, the client is down. Finally, an event-driven audit trail and risk-monitoring pipeline uses messaging (AMQP/RabbitMQ): system A emits a trade event to a queue; audit, risk, and compliance consumers receive it independently and asynchronously, with guaranteed delivery and broadcast — but error handling in async fire-and-forget flows requires explicit dead-letter queues and compensating logic that file transfer or RPI never needed.

## Trade-off

| Style | Gives you | Costs you |
|---|---|---|
| **File transfer** | Universal compatibility, highest system abstraction, cheap batch | Data always out of sync; error handling mid-file is hard; polling races (read faster than write) |
| **Shared database** | Zero integration ceremony, no latency, no contracts | Schema locked in time; performance bottleneck under fan-out; ORM cache invalidation breaks; no data ownership — nobody can safely evolve the schema |
| **RPI** (REST, gRPC, SOAP) | Data encapsulation and ownership preserved; mature frameworks; natural firewall traversal via HTTP | Synchronous coupling — caller fails when callee is down; true async is simulated not native; broadcast requires N point-to-point calls |
| **Messaging** | Async, guaranteed delivery, broadcast, high decoupling, programmatic scalability | Harder to cross firewall; testing becomes non-deterministic; error handling (async failures, poison messages) is complex; cross-platform standards still maturing |

The integration hub patterns — consumer/producer, wiretap (read-only copy for auditing), splitter, transformation, enhancement — apply inside the messaging style to decouple contracts between heterogeneous systems without changing either endpoint.

## Heuristic

**Small (homelab/local):** Use shared database or direct file transfer for co-located processes; the schema-evolution cost only hurts when you scale or have external consumers.

**Medium (POC/internal/small-audience):** Default to RPI (REST) across service boundaries — low ceremony, data ownership preserved, easy to reason about. Add file transfer for any scheduled batch job. Avoid shared database across distinct service owners; avoid messaging unless you have a genuine async or broadcast requirement.

**Big (enterprise):** Use messaging as the backbone for internal event flow and audit (guaranteed delivery, broadcast, scalability). Use RPI for external/firewall-crossing integrations. Use file transfer only for batch/legacy interop with external parties. Treat shared database as a code smell between team-owned services — permissible only as a short-lived migration step with an explicit exit plan.

**Cross-cutting rule:** If you need to cross a firewall, choose RPI. If you need async, broadcast, or guaranteed delivery, choose messaging. If you need data until end-of-day and don't care about sync, file transfer is fine and cheap. Shared database is seductive but almost always wrong at service boundaries — the schema-lock and ORM-cache risks compound over time.

## Agent-build note

An AI coding agent is the sole builder and maintainer, which amplifies the consequences of integration style choice in specific ways:

- **Shared database is especially dangerous for agent-built systems.** The agent navigates by grep and file reads. When two services silently share a table, there is no greppable contract — the dependency is invisible until a schema migration breaks a consumer the agent did not know was reading that table. Enforce data ownership at the seam: if two modules touch the same schema, add a CLAUDE.md note or a lint/CI gate that flags cross-module table access.

- **Messaging complexity demands enforced guardrails, not docs.** Async error paths (dead-letter queues, idempotency keys, poison-message handling) are the kind of cross-cutting concern the agent will omit across sessions unless they are enforced by schema validation, CI fitness gates, or hook-triggered checks. Encode required DLQ wiring as a test or a Bash-run gate in CI rather than relying on the agent remembering the convention.

- **RPI (REST/gRPC) is the most agent-navigable style.** Contracts are explicit (OpenAPI spec, proto file), greppable, and verifiable by running a test suite. Define the contract file as the seam artifact; the agent can regenerate client/server stubs deterministically. Store the spec in the repo so a future agent session can rediscover the contract without reading both services end-to-end.

- **Integration hub patterns (wiretap, splitter, transformer, enhancer) aid blast-radius containment.** An agent making a sweeping change to a message schema can break N consumers. Routing all such transformations through a single Camel/mediation route means the agent edits one file to update the transformation, rather than hunting across N consumers. Document this topology in CLAUDE.md so subagents spawned for consumer work know to check the hub first.

- **File transfer polling logic (timestamp-check loop) is a known trap.** The agent will likely generate a naive "file exists → read" pattern. Add a comment or helper with the correct poll-with-timestamp-stabilization algorithm, and gate it with a test using a slow-writer fixture, so the agent does not regress it silently.
