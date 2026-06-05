# Microservices: Distributed Logging

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle

In a distributed system, every service has its own log, so a single request's story is scattered across dozens or hundreds of log files. Distributed logging only works when you stitch those fragments together via a consistent context ID (a correlation identifier) propagated through every service call — tool selection (Splunk, Kafka, Logstash) is secondary to getting that propagation right.

## When to apply

Apply as soon as a system has more than one independently deployed service. The trigger symptom is any moment you cannot answer "which services handled request X, and in what order?" — or cannot report "how many errors occurred in the last 8 hours" without manually scraping individual log files.

## Example

An order-placement flow touches six services. Service A receives the full payload containing customer ID, account number, and order ID; it resolves the context ID to `customer_id=42` via a programmatic hierarchy. Service A then calls Service B, passing only account number and balance. Without explicit context propagation, Service B's logs reference `account_id=99` — the same request now has two identities across the log trail, making end-to-end tracing impossible. The fix is a mandatory `context_id` field (string, first property) on every inter-service contract; Service A fills it with `customer_42`; Service B sees it non-empty and skips the hierarchy, preserving identity across the entire chain.

## Trade-off

**Log consolidation** (Splunk, Loggly, Logstash) works well for heterogeneous polyglot stacks — each service registers its log with the aggregator — but analytics are typically batch or query-time, not real-time. **Log streaming** (Kafka, MapR) removes per-service log files entirely; log statements are streamed to a topic, enabling ad hoc subscriber microservices (e.g., a subscriber that counts errors per domain per 8-hour window and alerts in near real time). Streaming requires a message broker as a runtime dependency and favors semi-homogeneous platforms. Most production systems end up using both: streaming as the primary channel and consolidation as a backup system-of-record. The mandatory four steps (identify context IDs, build programmatic hierarchy, extract at service boundary, enforce consistency in contracts) impose design-time cost upfront; skipping any one step silently breaks trace continuity.

## Heuristic

**All tiers:** Never rely on log tool selection alone — implement the four mandatory steps (context IDs, programmatic hierarchy, extraction mechanism, contract-level consistency) before wiring up any aggregator.

**Small (homelab/local):** Log consolidation with a single aggregator (e.g., Loki + Grafana) is sufficient; hard-code a simple two-field hierarchy (user ID → request ID) and propagate it as an HTTP header.

**Medium (POC/internal/small-audience):** Add the `context_id` first-property contract convention and a shared logging library so all services emit a consistent structured format; consolidation is the primary store; streaming is optional.

**Big (enterprise):** Use log streaming as the primary channel (Kafka topics per log level or domain) with subscriber microservices for real-time error metrics; implement a custom logging API wrapper so routing logic (debug → Logstash, error → Kafka, info → RabbitMQ) can be changed in one place across hundreds of services; consolidation runs as a secondary system-of-record.

## Agent-build note

An agent forgets inter-session conventions, so the four-step pattern must be enforced by code, not documentation. Concretely:

- **Enforce context ID in schema:** Add a linter or JSON Schema / OpenAPI validation CI gate that rejects any service contract missing `context_id` as its first property. The agent can run this as a Bash fitness gate: `npm run lint:contracts` or `python check_schemas.py --require context_id`.
- **Greppability:** Name the field `context_id` (not `ctx`, `cid`, or `correlationId`) in every service and every log line so the agent can `grep -r "context_id"` to audit propagation coverage without reading every file.
- **Custom log wrapper as a single module:** Keep `logger.ts` (or equivalent) as a bounded, single-file module. When the agent needs to change routing (e.g., add Kafka sink for errors), one file edit propagates to all services — no cross-repo search needed.
- **CLAUDE.md:** Document the context ID hierarchy (customer ID > account ID > order ID > user ID) inline in `CLAUDE.md` so the agent recovers it at session start without reading six service files.
- **Subagent fan-out for log analysis:** In a Claude Code workflow, a subagent can subscribe to a Kafka topic (or tail consolidated log output) and report error counts, mirroring the real-time subscriber pattern described above — useful for automated observability during agent-driven deployments.
