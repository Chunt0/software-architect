# Microservices and Reporting

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle

Distributing data across microservices creates a fundamental reporting problem: the same data ownership that makes microservices operationally sound makes cross-service aggregation slow or schema-coupled. The event-based push model (data pump pattern) resolves this by asynchronously streaming service data into a dedicated reporting database, preserving bounded context while keeping reporting fast.

## When to apply

Reach for this when a microservices system needs cross-service aggregation — dashboards, analytics, audit trails, trade history — and direct DB reads or REST calls to individual services are under consideration. The trigger symptom is "we need a report that spans multiple services' data."

## Example

A trading platform has separate microservices for order management, positions, and settlements, each owning its own database. A "trades placed this year" report spanning all three is requested. Database pull (direct SQL across schemas) works initially but breaks bounded context — any schema change in the order service can silently break the report query. REST pull times out under data volume. With the data pump approach, each microservice asynchronously publishes change events (INSERT/UPDATE/DELETE) to a message channel; data capture services subscribe, filter to what reporting needs, run map-reduce aggregations, and write into a dedicated reporting database. Event latency is typically 50–100ms, meaning the reporting database is current within seconds — acceptable for virtually every reporting use case.

## Trade-off

**Database pull:** Lowest implementation effort, highest data consistency (reads source of record), but breaks bounded context — the reporting query becomes a hidden coupling to every service's schema, making schema evolution risky.

**HTTP pull (REST):** Preserves bounded context, but times out under high data volume and adds latency on every report render; impractical for anything beyond small, low-frequency queries.

**Event-based push / data pump:** Maximizes both bounded context preservation and data timeliness, but adds infrastructure (message broker, data capture services, reporting database) and requires schema-to-event contract versioning. The reporting data contract (event shape) must be versioned independently from the internal service schema, which is ongoing maintenance work.

## Heuristic

**Small (homelab/local):** A single shared database or HTTP pull is acceptable — the bounded context concern is theoretical at this scale, and the pump infrastructure cost outweighs the benefit.

**Medium (POC/internal/small audience):** Use HTTP pull only if the data volume is provably small and query frequency is low. If reports span more than two services or return large result sets, invest in the push model early — retrofitting it later is painful.

**Big (enterprise):** Always use the event-based push / data pump pattern. Never allow direct DB reads across service boundaries for reporting. Treat the reporting database as a purpose-built read model owned by the reporting domain, fed by versioned event contracts from each contributing service.

## Agent-build note

An AI coding agent is prone to the database pull anti-pattern because it is the fastest path: the agent can read all schemas, generate a JOIN query, and produce a working report in one session. Prevent this with a lint or CI gate that detects cross-schema SQL joins or ORM queries that reference more than one service's data models, failing the build immediately. In CLAUDE.md, record the data pump topology as an enforced invariant and document the event contract versioning scheme so the agent can regenerate or extend data capture services in a later session without reconstructing intent. Use greppable naming conventions (`DataCapture*`, `ReportingRepository`, `*PumpEvent`) so the agent can locate all reporting infrastructure via search rather than tracing execution paths across services. If using subagents for parallel service development, designate one subagent per data capture service to avoid context-window sprawl when the reporting schema evolves.
