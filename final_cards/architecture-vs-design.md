# Architecture vs Design

**Theme:** Decisions & Governance
**Tier:** All tiers

## Principle

Architecture and design are not a binary distinction but a spectrum. A decision sits closer to the architecture end when it involves system structure (component organization, deployment units, coupling), is strategic rather than tactical, requires high effort, and carries significant trade-offs. The spectrum matters because it determines who bears responsibility for the decision and how large the impact is when it goes wrong.

## When to apply

Reach for this framework whenever a decision is ambiguous — before starting it, not after. Triggering symptoms: you are unsure whether to escalate a decision or just make it; you are about to restructure a service boundary, change a communication path, or adopt a new architectural style; or a decision's blast radius feels underestimated.

## Example

Choosing microservices for a new system scores high on all four criteria: it restructures deployment units (structural), takes weeks and many stakeholders (strategic), is high effort, and carries significant trade-offs — fault tolerance and scalability at the cost of operational complexity, distributed data, and performance degradation. It is firmly architectural. Choosing the Strategy design pattern to encapsulate a payment-method algorithm scores low on all four: it affects only source-code organization, can be decided by one developer in under an hour, is low effort, and its trade-offs are minor. It is firmly design. Splitting a single payment service into per-payment-type services sits in the grey zone: it creates new deployment units (structural), but can be decided quickly by a small group (tactical), is moderate effort, yet carries significant trade-offs around distributed transactions, data integrity, and performance — pushing it toward the architectural end despite its tactical surface appearance.

## Trade-off

Treating a design-level decision as architectural wastes time, creates bottlenecks, and demoralizes developers by pulling them out of their problem space. Treating an architectural decision as design risks making a high-impact, hard-to-reverse structural change without adequate analysis — accruing technical debt that is expensive to undo. The grey zone (the majority of real decisions) is where misclassification is most costly, because the decision looks tactical but has architectural consequences (service splitting, data boundary changes, new communication paths).

## Heuristic

Score the decision on four axes: (1) structural impact vs. source-code only, (2) strategic (weeks, many people) vs. tactical (hours, one or two people), (3) high vs. low effort, (4) significant vs. minor trade-offs. The more axes that score "architectural," the more the decision needs architectural ownership and deliberate analysis.

- **Small:** Almost everything is design — service splits are rare and reversible at this scale. Apply the four-axis test only when introducing a new integration point or persistence mechanism.
- **Medium:** Grey-zone decisions appear regularly (service extraction, queue introduction, data-boundary changes). Run the four-axis test explicitly on anything that touches deployment units or inter-service communication; treat anything structural as architectural even if effort feels low.
- **Big:** Most cross-team or cross-domain decisions are architectural by default. Use the spectrum to defend delegation downward — prove a decision is low on all four axes before pushing it to a team without broader review.

## Agent-build note

An AI coding agent cannot hold the spectrum in memory across sessions, so the classification logic must be enforced, not assumed. Codify the four-axis heuristic in CLAUDE.md as a required decision gate: before changing a service boundary, deployment unit, or communication path, the agent must score the decision and record the result as an ADR (Architectural Decision Record). Use a pre-commit hook or CI fitness function (Bash-run) to detect structural changes — new service directories, new message-broker configs, new database schemas — and assert that a corresponding ADR exists. Because the agent navigates by grep, keep a consistent ADR naming convention (e.g., `docs/adr/NNN-*.md`) so the agent can locate and extend prior decisions without reading the entire codebase. Grey-zone decisions (like service splitting) are the highest risk: the agent will often treat them as tactical refactors unless CLAUDE.md explicitly flags structural file-movement patterns as requiring the four-axis check before proceeding.
