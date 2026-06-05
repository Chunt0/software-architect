# Defining Testability

**Theme:** Architecture Characteristics
**Tier:** All tiers

## Principle
Testability is not just ease of testing (automation, fast test runs) but also completeness of testing — the degree to which a single change can be verified without leaving hidden risk elsewhere in the system. Architecture directly determines how much completeness is even achievable: the more a change is structurally isolated, the more testable the system is by design.

## When to apply
Apply when you cannot answer "what is the blast radius of this change?" without running the full test suite — that inability is the testability smell. Concretely: triggered when a PR description says "only changed X, shouldn't affect Y," when a bug was introduced by a change in an unrelated domain component, or when deciding whether to keep a shared database schema across multiple services. Also apply reactively when the bug count is rising over rolling two-month windows despite active development — that trend is a measurable sign that structural testability is degrading.

## Example
In a layered monolith (technically partitioned architecture), a developer changes a single business-logic class; the blast radius is unknowable without running the entire suite, and completeness is rarely achieved in practice ("I didn't change anything else"). Moving to a modular monolith improves completeness because coupling is visible at the domain-component level rather than the class level. Moving to service-based architecture scopes each deployment to a domain service, but a shared database schema means a structural table change can silently break sibling services — data coupling is the residual testability risk. Microservices, when bounded contexts (self-contained domains with private data stores) are respected, push testability to its ceiling: a change is isolated to one or two services, data schema changes are self-contained, and a full regression is a bounded, automatable operation.

## Trade-off
Higher testability via decomposition trades simplicity for isolation overhead: more services mean more integration surface (contracts, network, distributed tracing) to set up before a test is meaningful. A layered monolith is cheap to stand up and run locally but chronically incomplete in coverage. Microservices invert that: near-complete coverage is structurally enforced, but the cost of contract tests, per-service CI pipelines, and data isolation scaffolding is real. Service-based architecture sits in the middle — domain scoping helps, but shared-schema coupling periodically forces cross-service test sweeps that eat the benefit.

## Heuristic
Measure testability with two instruments: (1) average testing hours per feature/bug by size bucket (story-point band or S/M/L) — watch the trend, not the absolute; (2) error/bug count over rolling time windows. Write a fitness function that fires an alert if bugs increase more than 20% over a two-month window. Architecture style guidance by tier:

- **Small (homelab/local):** A layered or modular monolith is fine; compensate with a fast, full-suite test run that actually covers the whole codebase — completeness is achievable at small scale.
- **Medium (POC/internal/small-audience):** Prefer a modular monolith or service-based architecture; domain partitioning buys meaningful completeness gains. Monitor bug trends; if they rise, treat it as an architecture smell before adding features.
- **Big (enterprise):** Microservices are justified partly by testability: bounded-context isolation is the only structural guarantee of completeness at scale. Enforce the fitness-function alerting in CI/CD and production.

## Agent-build note
For an AI coding agent, testability is doubly critical: the agent cannot hold the whole codebase in context, so it cannot reason about blast radius across distant modules. Structural isolation — bounded modules with narrow interfaces — is not just good practice; it is a prerequisite for the agent to make a change safely. Concretely: keep test suites co-located with the module they test (greppable, single-directory lookup); encode the "no cross-domain data coupling" rule as a lint or schema migration gate in a pre-commit hook or CI step rather than a convention the agent must remember; store the current bug-trend fitness function as a runnable Bash script (e.g., `scripts/check-bug-trend.sh`) referenced in CLAUDE.md so the agent can invoke it after any significant refactor. For microservices projects, each bounded-context service should have a self-contained test command (`make test` or `npm test`) the agent can run without understanding sibling services.
