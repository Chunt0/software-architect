# Managing Shared Data & Data Services

**Theme:** Coupling & Modularity
**Tier:** All tiers

## Principle

When multiple services share data, the data ownership boundary (bounded context) must be made explicit and enforced — either by logical partitioning of a shared schema (service-based architecture) or by fronting shared tables behind a dedicated data service (microservices). A data service must remain a private, internal component within its bounded context; exposing it directly to outside services leaks the internal contract and defeats the entire purpose of the abstraction.

## When to apply

Reach for this when you see: multiple services reading or writing the same tables; a single monolithic entity library (e.g., `db_model.jar`) shared by every service; a change to one table forcing redeployment of unrelated services; or a microservice that bypasses its owning service and calls a data service from a different bounded context directly. Any of these is a shared-data coupling smell.

## Example

In a service-based architecture with four domain services sharing one relational database, a single `db_model.jar` means a rename of an invoice column forces retest and redeploy of every service — even the ones that never touch invoices. The fix is logical database partitioning: group tables by ownership domain (`invoiceModel.jar`, `customerModel.jar`, `commonModel.jar`) and restrict each shared library to only the services that need it. Now a change to an invoice table touches exactly one library and one service, and build/deploy scripts can automate the impact trace. In a microservices context, when Service A needs data owned by Service B's bounded context, it must ask Service B, not call Service B's internal data service directly. The extra hop feels wasteful, but it preserves the boundary: Service B can return a purpose-built external contract (different shape, limited fields) while the internal data-service contract stays private and can evolve freely.

## Trade-off

**Logical partitioning (service-based):** Low cost, no physical schema changes, controllable blast radius on schema changes — but requires mapping tables to domain libraries and keeping that mapping current. Does not eliminate shared-database coupling; it just makes it visible and bounded.

**Data service (microservices):** Gains centralized cache, single connection-pool manager, and the ability to version/transform database changes before they surface in API contracts — but introduces a remote hop (latency), a new fault-tolerance single point of failure, and a scalability trap: scaling out data service instances fragments the cache and multiplies connection pools, partly negating the original benefits. If the data service is scaled to multiple instances, you need a replicated cache (expensive) and lose the single connection pool.

**The governance anti-pattern:** Letting the data service become a general-purpose data abstraction layer (DAL) available to all services is a slippery slope to hidden layering inside a microservices ecosystem, destroying bounded contexts everywhere.

## Heuristic

- **Small (homelab/local):** A single monolithic data layer is fine; no partitioning needed. Skip data services entirely.
- **Medium (POC/internal/small-audience):** Logical database partitioning is the right default for service-based. Introduce a data service only when a concrete need exists (shared hot cache, complex SQL isolation). If you do add one, treat it as private to its bounded context from day one.
- **Big (enterprise/microservices at scale):** Use data services within bounded contexts and enforce the rule that outside callers must go through the owning service, never the data service directly. Automate impact tracing (which libraries depend on which tables) as a CI gate. Default to gRPC over REST for data-service calls when latency is a concern.

## Agent-build note

An AI coding agent is especially prone to two failure modes here. First, it greps for "the fastest path to the data" and directly wires a new service to an existing `*-data-svc`, bypassing the bounded context because the endpoint is greppable and the ownership rule exists only in prose. Second, when building the forwarding call (Service A asks Service B, which calls the data service), the agent copies the data service's internal response DTO as the external contract — silently leaking the internal schema to Service A. Make the rules structural, not documentary:

- Add a fitness function (shell script or lint rule) in CI that detects any import or HTTP client reference to a `*-data-svc` hostname from a service outside a machine-readable owner list (e.g., `data-service-owners.json` at the repo root). Run it as a pre-commit hook and in the agent's test loop so the agent gets immediate signal.
- Keep domain entity libraries (the `invoiceModel.jar` equivalents) as separate packages with explicit dependency declarations. The agent can diff `package.json` / `build.gradle` / `pyproject.toml` to produce an exact impact map (which services depend on `invoiceModel`) rather than reasoning from prose — record the table-to-library mapping in that same `data-service-owners.json` so it stays in one authoritative place.
- For the external contract leakage problem: define distinct response types for external callers (e.g., `OrderSummaryResponse` vs the internal `OrderRecord` DTO). Name the file `*-external-contract.*` so the agent recognises it as the boundary type and does not substitute the internal one.
