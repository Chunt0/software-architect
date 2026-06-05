# Service Design Patterns

**Theme:** Components & Modeling
**Tier:** All tiers

## Principle

Within a service, separate the concern of protocol binding from the concern of business processing by routing all inbound requests through a single API access facade (the entry-point class) that delegates to protocol-agnostic business modules. Business logic never touches REST annotations, serialization, or transport concerns.

## When to apply

Any time you are designing the internal structure of a microservice or macroservice that exposes RESTful (or any protocol) endpoints. Apply before writing the first endpoint handler — retrofitting is costly. Also apply when you find business-logic methods that are annotated with HTTP verbs, contain JSON/XML parsing, or would need to be duplicated if you add a second protocol (e.g., gRPC alongside REST).

## Example

A `CustomerService` macroservice has three subdomains: demographics, payments, and preferences. In the direct access design (naive approach), each class — `CustomerNameResource`, `CustomerContactResource`, etc. — carries its own `@GET`/`@PUT` annotations and embeds persistence logic inside the handler method. In the API access design (the preferred approach), a single `CustomerDemographicsServiceAPI` class owns all the HTTP annotations and path mappings for demographics. Its `getName()` method is one line: instantiate or inject `CustomerNameProcessor` and delegate. `CustomerNameProcessor` knows nothing about REST; if the team later adds a gRPC facade, it reuses the same processor with zero duplication. A macroservice may have several facade classes scoped by subdomain or by use case (retrieve vs. update), but the rule holds: facades bind protocol, modules execute logic.

## Trade-off

The API access design adds one layer of indirection per service. For a tiny microservice with one or two endpoints, the facade can feel like ceremony with no payoff. The benefit compounds as the service grows: the facade becomes a live, machine-readable service catalog (one class to grep to see all exposed endpoints), and protocol migration or the addition of a second transport requires zero changes to business modules. The direct access design is simpler to scaffold initially but couples protocol details into business logic, making testing harder and multi-protocol support require wide-spread changes.

## Heuristic

Prefer API access design over direct access design as the default for all service sizes.

- **Small (homelab/local):** Direct access is acceptable for a single-endpoint throwaway service; use API access as soon as the service has more than ~3 endpoints or will persist beyond a prototype.
- **Medium (POC/internal/small-audience):** Use API access design. The facade doubles as documentation and the protocol-agnostic modules are independently testable — both matter for a small codebase without a full team.
- **Big (enterprise):** API access design is non-negotiable. Multiple transport protocols, contract versioning, and shared-module reuse across facade variants make direct access untenable at scale.

For macroservices: scope facades by subdomain (demographics, payments, preferences) **or** by use case (retrieve, update) — not both; pick one axis and stay consistent.

## Agent-build note

The API access facade is a greppability and navigation win for an agent. With direct access design, finding "all endpoints this service exposes" requires scanning every class for HTTP annotations — an expensive, error-prone grep. With API access design, the agent reads one class (the facade) to build a complete picture of the service contract. Name the facade consistently (e.g., `*ServiceAPI` or `*Facade`) and record the convention in `CLAUDE.md` so the agent can locate it in a new session without context from prior work. Because the agent forgets conventions between sessions, encoding the pattern into enforced structure matters more than documenting it: a lint rule or CI gate that rejects `@GET`/`@POST` annotations outside `*API.java` (or equivalent) makes the separation durable across sessions. Protocol-agnostic business modules are also independently unit-testable, enabling the agent to verify individual modules without standing up a full HTTP stack — critical for the fast, deterministic feedback loops the agent relies on.
