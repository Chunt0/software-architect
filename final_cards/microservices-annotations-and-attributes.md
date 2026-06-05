# Microservices Annotations and Attributes

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle

Custom marker annotations (called attributes in C#) applied to microservice entry points carry zero runtime cost but embed machine-readable metadata — service type, domain ownership, and saga participation — directly in code, making them the authoritative source for governance, tooling, and documentation.

## When to apply

Use these annotations when you have more than a handful of microservices and need to answer operational questions like "which services are orchestrators?", "what services participate in the order-placement saga?", or "who owns the payment service?" without relying on stale wikis or tribal knowledge.

## Example

A `PaymentServiceAPI` class carries four annotations: `@ServiceEntryPoint` (marks the RESTful facade as the canonical metadata anchor), `@FunctionalService` (service type from the taxonomy), `@CustomerDomain` (domain ownership), and `@TransactionalSaga({"OrderPlacement", "OrderCancel"})` (distributed saga membership). The saga annotation uses the enum-value form — a single annotation with a list of values — because one service can participate in multiple sagas simultaneously, whereas service type uses the discrete-annotation form (`@FunctionalService`) because it's a single exclusive category, making fitness-function grep patterns simpler. A tool crawls all services looking for `@TransactionalSaga("OrderPlacement")` and returns the complete participant list without any separately maintained diagram.

## Trade-off

Annotations add zero runtime overhead but carry a maintenance cost: the enum/value list for saga names, domain names, and service types must be kept current. Governance value also depends entirely on discipline — an annotation applied incorrectly is worse than none because it silently misdirects tooling. Discrete per-type annotations (e.g., `@OrchestratorService`) are easier to grep and fitness-function against; a single parameterized annotation (e.g., `@ServiceType(ServiceTypeEnum.ORCHESTRATOR)`) is easier to extend but requires matching on both annotation name and argument value, adding query complexity. Choose discrete annotations for single-value contexts and parameterized annotations for multi-value contexts (like sagas).

## Heuristic

- **Small:** Apply `@ServiceEntryPoint` and `@ServiceType` from day one — even two services benefit from consistent tagging when you return to the codebase weeks later.
- **Medium:** Add `@ServiceDomain` and `@TransactionalSaga` as soon as you introduce cross-service transactions or more than one team/domain boundary; use them to auto-generate living service inventories instead of wiki pages.
- **Big:** Treat all four annotation families as mandatory; wire fitness functions that count orchestrators (cap at ~10% of total services), verify saga participants are declared, and block merges for any service entry point missing required annotations.

## Agent-build note

Annotations are exceptionally high-value in agent-built systems. An agent navigates by grep, not memory — `grep -r "@OrchestratorService"` instantly surfaces all orchestrators without reading every file or relying on CLAUDE.md notes that go stale. Register the annotation enum files as authoritative registries in CLAUDE.md so the agent knows where to add new saga or domain names. Write Bash fitness-function gates (runnable via `hooks` or CI) that assert every class annotated `@ServiceEntryPoint` also carries `@ServiceType` and `@ServiceDomain`; without enforcement, the agent will silently omit annotations on newly generated services. Because the agent forgets conventions across sessions, the annotations themselves become the session-independent record of architectural intent — more reliable than any convention document.
