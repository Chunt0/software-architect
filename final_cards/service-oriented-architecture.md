# Service-Oriented Architecture

**Theme:** Architecture Styles
**Tier:** All tiers

## Principle

Service-Oriented Architecture (SOA) is a distributed style built around a strict four-layer service taxonomy — business services, enterprise services, application services, and infrastructure/shared services — bound together by an Enterprise Service Bus (ESB). Its defining purpose is protocol-agnostic heterogeneous interoperability: any UI, written in any language, sending any protocol, can reach enterprise services built on entirely different platforms, because the ESB absorbs the translation. Core functionality is shared across the enterprise rather than duplicated per system.

## When to apply

Reach for SOA when the problem is connecting genuinely heterogeneous, independently-evolved legacy systems that cannot be rewritten — large insurance, financial, retail, or banking enterprises that own dozens of systems speaking different protocols and need shared functionality visible across all of them. The trigger is: "we have many systems from different eras and vendors that must interoperate, and rewriting any of them is not an option."

## Example

A large bank owns multiple independently-evolved systems — a core-banking platform, a mortgage origination system, a CRM, and an analytics tier — each speaking a different protocol and built on a different vendor stack. SOA solves this by having business analysts define abstract business services (e.g., "RetrieveCustomerAccount") with explicit input/output contracts (WSDL), then implementing them as coarse-grained enterprise services the ESB routes, translates (protocol conversion), and orchestrates. A change to the core-banking platform does not ripple into the CRM — the abstraction layer severs direct coupling. The same pattern applies to large insurance companies and retailers with comparable legacy sprawl.

## Trade-off

SOA earns five stars for abstraction and interoperability but scores one or two stars on nearly everything else: agility, testability, simplicity, cost, and performance. The ESB and shared enterprise services create global blast radius — a change to one shared service can break every consuming system across the enterprise. Cost overruns were the primary cause of SOA project failures in the mid-2000s, observed firsthand as early as 2003. Tight budget, tight deadlines, and fast time-to-market requirements are disqualifying constraints. If a system can be decomposed without shared services and an ESB, a lighter style (microservices, service-based architecture) will be faster, cheaper, and more testable.

## Heuristic

**Small:** Never. The ESB and formal service taxonomy carry enormous overhead that a single-system homelab cannot justify.

**Medium:** Avoid unless you are specifically building an integration hub between pre-existing heterogeneous systems you do not own. Even then, prefer lighter integration patterns (API gateway, event-driven) before committing to a full ESB.

**Big:** Applicable only when protocol-agnostic heterogeneous interoperability across legacy enterprise systems is the core requirement. Expect high cost, slow delivery cycles, low agility, and near-zero ability to respond quickly to change — budget and plan accordingly.

## Agent-build note

SOA is a poor fit for agent-built greenfield systems — an agent has none of the multi-decade, multi-team, multi-vendor sprawl that SOA exists to manage. The real risk is when an agent is dropped into an existing SOA environment: it will not inherently know that an enterprise service is shared across dozens of consuming systems, so a seemingly local change to one service can silently break the entire enterprise. To counter this, add a pre-edit Bash gate that runs `grep -r "<service-name>" /enterprise-services/` and fails if the service appears as a dependency in more than N places — forcing the agent to surface blast radius before touching any shared contract. Store the canonical WSDL/schema files in a single tracked directory (e.g., `/enterprise-services/`) and wire a schema-diff check into the CI pipeline so any interface change requires explicit approval rather than passing silently.
