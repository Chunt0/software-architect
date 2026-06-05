# Refactoring: Migration, Adaptation & Justification

**Theme:** Coupling & Modularity
**Tier:** All tiers

## Principle

Every architectural refactoring decision has two independent axes: the *how* (migration vs. adaptation — which pattern fits the coupling topology) and the *why* (a business justification measurable in dollars, time-to-market, or user satisfaction). Technical correctness without business justification will not get funded; business justification without the right pattern will create excessive risk or cost. Both must be solved together.

## When to apply

Reach for this card whenever an existing component or subsystem must be replaced or substantially rewritten — especially when the driver is replatforming (new language, runtime, or deployment model), eliminating tight coupling that is causing frequent build/deployment failures, or enabling parallel development that the current monolithic structure blocks. Also apply before proposing any structural change to a stakeholder who controls the budget.

## Example

A tightly coupled monolith has 10 bugs/month, averaging 30 combined dev-test-release hours each. At the standard FTE rate of $65/hour that is $19,500/month. Bug classification reveals 50% are attributable to tight coupling — giving a concrete saving of ~$10,000/month to attach to the refactoring proposal. The refactoring breaks the monolith into four separately deployable services. Choosing *migration* vs. *adaptation* for each component depends on its afferent coupling (who calls it): a shared `OrderService` called by eight other services is a good adaptation candidate (no callers change); a legacy payment processor being replatformed to a new runtime is a migration candidate (switching logic in one or two callers is manageable, and rollback is trivially available while both components exist).

## Trade-off

**Migration** (gradual replacement: old component C2 and new component C3 coexist, caller switches iteratively):
- Lower risk — rollback is a flag flip back to C2.
- Higher cost — dual maintenance until C2 is retired.
- Requires switching logic in every caller; becomes expensive when afferent coupling (number of callers) is high.
- Necessary for replatforming where the component cannot be evolved in place.

**Adaptation** (in-place iterative rewrite of C2, interface preserved):
- Lower cost — no dual maintenance, no caller changes.
- Higher risk — rolling back requires restoring the previous internal state of C2, which is more disruptive.
- Works best when afferent coupling is high: callers are shielded and never know the refactoring happened.
- Not viable for replatforming to a different runtime or language.

**Business justification failure mode:** Framing the case in technical terms ("fewer JVM resources," "more decoupled") gets the response "can we just buy more JVMs?" Frame instead in the three business metrics that reliably unlock budget: reduced cost (bug hours × FTE rate × classifiable fraction), faster time-to-market (parallel development paths post-split), and measurable user satisfaction (bug count reduction and performance trend data — not surveys).

## Heuristic

**All tiers:** Choose the pattern by afferent coupling (fan-in). High fan-in → adapt in place (callers are shielded). Low fan-in or replatforming → migrate (rollback safety outweighs dual-maintenance cost). Never frame a refactoring proposal without a business justification in cost, time-to-market, or user satisfaction.

**Small (homelab/local):** Adapt in place by default — dual maintenance overhead is disproportionate for solo/small systems. Business justification is internal, but still worth writing to validate the effort is worth the disruption.

**Medium (POC/internal/small-audience):** Apply the bug-count + FTE-rate calculation even informally — it converts "this is messy" into "this costs X/month." Choose migration only when replatforming; otherwise adapt. Keep rollback plans explicit in the PR or ADR.

**Big (enterprise):** Justify formally with measured metrics from JIRA/Rally (bug count, hours per bug) before any structural refactoring proposal. Budget approval requires dollars, not architecture diagrams. Use migration for high-visibility services where rollback safety is non-negotiable; use adaptation where blast-radius control matters more than rollback simplicity.

## Agent-build note

For an agent-built system, coupling topology is the primary refactoring signal — and the agent must be able to *measure* it, not just sense it. Encode afferent-coupling thresholds as a Bash-invoked fitness function (e.g., `grep -r "import.*OrderService" src/ | wc -l`) that the agent can run before choosing a pattern. Gate this check in CI so the decision point is deterministic across sessions.

Business justification metrics (bug count, hours per bug, affected category) should live in a queryable form the agent can access — a structured file in the repo or a Bash script that queries the issue tracker via API — rather than in prose that goes stale. Store the chosen pattern, its coupling rationale, and the business case in an ADR so the agent can reconstruct intent when revisiting the component later; it cannot rely on conversational memory across sessions.

For migrations specifically: the switching logic (which callers currently point at C2 vs. C3) is high-value state. Encode it in a single, grep-findable constant or feature-flag file rather than scattered across callers — the agent will need to find and flip it reliably without broad codebase reasoning.
