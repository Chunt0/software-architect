# Architecture Governance & Constraints

**Theme:** Decisions & Governance
**Tier:** All tiers

## Principle

Architecture decisions documented in ADRs (Architecture Decision Records) have no enforcement value unless backed by executable tests that run automatically on every change. Governance is not a review process — it is a failing test. The tightest form of this is Architecture as Code: express constraints in an Architecture Definition Language (ADL, a pseudocode description of structure and rules), then generate executable fitness-function tests from that ADL so the description and the enforcement stay in sync.

## When to apply

Apply whenever an architectural constraint exists whose violation would be invisible until production pain surfaces — layer-access rules, dependency direction, component placement, package/namespace boundaries. Concretely: the moment you write an ADR saying "only X may talk to Y," immediately ask "how will a build fail when someone violates this?" If the answer is "code review," the constraint is ungoverned.

## Example

A layered architecture (presentation → business → services → persistence → database) is chosen for a budget-constrained product with frequent schema changes. The two load-bearing constraints are: (1) no layer other than persistence may touch the database directly, and (2) all database logic must reside in the persistence layer. An ADL record for "SysOpsSquad" declares four domains mapped to package paths and asserts that no class outside the `persistence` package may depend on `Connection`, `Statement`, `PreparedStatement`, or `ResultSet` (Java) or `IDbConnection`, `IDbCommand`, `IDbDataReader`, `IDbDataAdapter` (C#/.NET). GenAI translates the ADL into ArcUnit (Java) or ArcUnit.NET / NetArchTest (C#) test methods. The test suite runs on every commit; a violation surfaces immediately with a `because` clause explaining the architectural rationale — e.g., "closed layered architecture; persistence layer is the isolation boundary for schema changes."

## Trade-off

Executable governance takes upfront investment: you must learn the fitness-function framework (ArcUnit, NetArchTest, TSARC, PyTest-ARC, GoARC), write the tests, and keep them current as the architecture evolves. The cost of not doing it is silent architectural decay — violations accumulate until the constraint becomes unenforced in practice and the original decision's value (e.g., isolated schema-change blast radius) is lost. The softer alternative — relying on team discipline, reviews, or docs — scales inversely with team velocity and context: the faster things change, the less reliable manual governance becomes. ADL-first governance reduces the ongoing maintenance burden by making the description the single source of truth and re-generating tests from it; raw hand-written fitness tests are simpler to start but drift from intent over time.

## Heuristic

**All tiers:** Every ADR that restricts access or placement between components must have a corresponding executable test. No test = no governance, regardless of documentation quality.

**Small (homelab/local):** One ADR + one ArcUnit/NetArchTest/TSARC test class per major structural rule is sufficient. Skip ADL overhead; write the fitness tests directly.

**Medium (POC/internal/small-audience):** Add a CI gate that fails the build on fitness-function failure. Adopt ADL when the constraint set grows beyond ~5 rules or when GenAI generation saves meaningful time.

**Big (enterprise):** ADL is the canonical description; tests are generated from it. The ADL file, the ADR it references, and the generated tests are committed together as a single unit. Governance coverage (what fraction of ADRs have corresponding passing tests) is a tracked metric.

## Agent-build note

For an AI coding agent, enforced constraints are memory. The agent has no persistent knowledge of a decision made in a previous session — but a failing test does. Every structural constraint should be expressed as a fitness-function test the agent can run via `bash` (e.g., `mvn test -pl governance-tests` or `npx ts-node arch-tests`). Place the ADL file and the generated test file adjacent to the relevant module or at the repo root with a clear `GOVERNANCE.md` / `CLAUDE.md` pointer, so the agent can grep for them. Name test methods descriptively (e.g., `presentation_layer_cannot_access_persistence_layer`) — the agent navigates by search, and a well-named failing test is unambiguous intent. Use CI hooks (pre-commit or PR gate) configured in `.claude/settings.json` so the agent's fast sweeping changes are checked before they land. When the agent modifies a component boundary or adds a new module, the fitness tests provide the blast-radius signal: if the tests still pass, the constraint is intact.
