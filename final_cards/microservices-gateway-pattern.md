# Microservices Gateway Pattern

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle

When a microservices ecosystem must communicate with a foreign system — a third-party product, a legacy mainframe, or any system using a non-REST protocol — deploy a dedicated gateway microservice whose sole responsibility is protocol and contract transformation. This isolates the entire ecosystem from the foreign system's mechanics: only the gateway knows about it.

## When to apply

Apply when one or more functional services need to call a system that speaks a different protocol (e.g., OTMA, SOAP, proprietary binary) or whose interface cannot be changed. The trigger is any cross-boundary call where you would otherwise scatter adapter logic — or foreign-protocol awareness — across multiple services.

## Example

An order-entry application has three REST services (customer info, wishlist, order placement) and a COBOL payment system on a mainframe that speaks OTMA. Rather than embedding OTMA logic in order placement, deploy a gateway microservice — backed by an embeddable mediator such as Apache Camel (`camel.jar`) — that exposes a REST endpoint and translates internally to OTMA. Each logical operation (check gift-card balance, charge card, issue partial refund) gets its own gateway, so customer info and order placement both make ordinary REST inter-service calls and neither knows the mainframe exists. As COBOL functions are rewritten in Java, a data switch inside each gateway redirects traffic from the mainframe to the new logic, turning the gateway progressively into a standard functional service with zero changes to callers.

## Trade-off

The gateway adds a network hop and a deployment unit for every foreign-system boundary. Per-operation gateways (the preferred approach) maximize isolation and incremental migration but multiply service count significantly; a single gateway fronting all operations of a foreign system reduces service sprawl but couples unrelated operations. The pattern also concentrates blast radius: if the single gateway that knows about the mainframe fails, all callers lose access to those capabilities simultaneously. The upside — a clear seam for strangler-fig migration — is real, but only valuable if migration actually happens; unmigrated gateways become permanent adapters that carry ongoing maintenance cost.

## Heuristic

**Small:** Skip formal gateway services; call the foreign system directly from the one service that needs it, or wrap it in a local function/module. A separate deployment is rarely worth the overhead.

**Medium:** Deploy one gateway per foreign system (not per operation) to isolate the adapter boundary without exploding service count. Accept that co-locating multiple operations in one gateway increases coupling inside that service.

**Big:** Deploy one gateway per operation (recommended) for maximum isolation and to enable incremental, operation-by-operation migration away from the legacy system. Gate service count growth with an explicit service registry or service mesh.

## Agent-build note

The gateway pattern is high-value for agent-built systems because it enforces a hard, grep-visible seam: a search for the foreign system's protocol (e.g., `OTMA`, `camel`, the third-party SDK import) should appear in exactly one service directory. Encode this as a lint rule or import-boundary gate in CI so the agent cannot accidentally spread adapter code during a fast sweeping change. Document the data-switch toggle (mainframe vs. new logic) as an explicit flag in `CLAUDE.md` so the agent recovers migration state across sessions without reading scattered code. Each gateway's single-purpose boundary also limits the number of files the agent must read to understand or modify an integration — a direct win for finite-context reliability.
