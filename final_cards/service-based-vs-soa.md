# Service-Based Architecture vs. SOA

**Theme:** Architecture Styles
**Tier:** All tiers

## Principle

Service-based architecture and service-oriented architecture (SOA) are not interchangeable names for the same thing — they are fundamentally different styles targeting different scopes. Service-based architecture is a single-application hybrid of microservices built around coarse-grained domain services (3–12 per system), while SOA is an enterprise-wide integration architecture whose purpose is reuse of shared services across heterogeneous systems, departments, and divisions.

## When to apply

Reach for service-based architecture when you have a single application with well-defined domains, a need for fast time-to-market, a monolithic database you cannot yet break apart, and fault isolation across domains matters. Reach for SOA (or its modern descendant, an ESB-backed integration layer) only when you need to integrate genuinely disparate enterprise systems — different departments, protocols, and legacy backends — that share core services such as a "Customer" record across divisions. If you are building or evolving a single application (even a large one), SOA is the wrong tool.

## Example

A mid-sized insurance company builds a policy management application. Service-based architecture carves it into 6 domain services: Quoting, Underwriting, Claims, Billing, Policy Admin, and Notifications. All 6 share a single relational database (acceptable because the service count is small and the scope is one application). When the Claims service has a bug, only Claims redeploys; Billing and Quoting keep running. Later, if the company needs to expose a shared Customer service to the Home, Auto, and Travel insurance divisions — each backed by different legacy systems — that cross-division reuse problem is SOA's domain, not service-based architecture's.

## Trade-off

Service-based architecture scores high on agility, deployability, fault tolerance, testability, and cost (all four stars), but scores low on elasticity, systems integration, and complex workflow management. SOA scores five stars on abstraction and interoperability — it can bridge a REST/JSON call to a COBOL/DB2 stored procedure through an Enterprise Service Bus (ESB) — but scores poorly on cost (one star), deployability, evolvability, performance, simplicity, and testability. The fatal lesson from SOA's hype-cycle collapse: creating one enterprise service that satisfies every department's context proved nearly impossible. Shared services became bottlenecks and changed slowly if at all.

## Heuristic

**Small (homelab/local):** Use neither. A monolith or modular monolith is cheaper, easier to change, and fits in context.

**Medium (POC/internal/small-audience):** Service-based architecture is viable when domains are clearly bounded and independent deployability matters. SOA is almost certainly overkill.

**Big (enterprise):** Use service-based architecture for a single application with well-defined domains and an existing monolithic database you are not ready to shatter. Use SOA (or a modern integration platform as a SOA descendant) only when you genuinely need to integrate multiple heterogeneous enterprise systems or share core services across divisions — and price in the cost, governance overhead, and loss of evolvability.

## Agent-build note

Service-based architecture is agent-friendly; SOA is not. An AI coding agent works well with 3–12 coarse-grained services because each service is a bounded, grep-navigable module — the agent can locate the relevant domain service, read its files, make a change, run its tests, and redeploy without needing to reason across the entire system. Encode domain service boundaries in CLAUDE.md so the agent knows which files belong to which domain without inferring it from folder structure alone.

SOA's ESB and shared service taxonomy create exactly the kind of sprawling distributed end-to-end reasoning an agent handles poorly: a change to a shared enterprise service ripples through unknown consumers in different systems. If an agent-built system must integrate with an existing ESB, isolate that integration behind an anti-corruption layer (a thin adapter service), keep the adapter's contract stable, and add a Bash-run contract test as a CI gate so the agent is told immediately when the ESB boundary breaks.

For service-based architecture, register a fitness function (runnable via `bash`) per service that verifies the service does not import from another service's internal packages — enforcing the domain boundary mechanically rather than relying on the agent to remember a convention across sessions.
