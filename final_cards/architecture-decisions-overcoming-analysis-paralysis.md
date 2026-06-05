# Architecture Decisions: Overcoming Analysis Paralysis

**Theme:** Decisions & Governance
**Tier:** All tiers

## Principle

Deferring an architectural decision out of fear of being wrong is itself an anti-pattern — the "covering your assets" anti-pattern. Use the **last responsible moment** (the point where the cost of delay overtakes the benefit of reduced risk) and **trade-off analysis** (mapping business drivers to architecture characteristics, then comparing options against those characteristics) to reach a defensible decision without waiting for perfect information.

## When to apply

Reach for these techniques whenever a pending architecture decision is blocking development, the team is circling the same options repeatedly without resolution, or the instinct is to wait for "more information" with no clear criteria for when that information will be sufficient.

## Example

A team is deciding whether to split a notification service into three separate services (SMS, email, letter). The business's primary concern is time to market. Translating that driver into architecture characteristics yields: maintainability, testability, and deployability. Trade-off analysis shows the single service offers better performance and ACID transactions; the split services offer better scalability, fault tolerance, smaller test scope, and lower deployment risk. Scalability is not in the derived characteristic set, but the three that are (maintainability, testability, deployability) all favor the split. The decision can be made immediately — no additional information is needed because the business driver and its characteristics resolve the ambiguity.

## Trade-off

The last responsible moment technique requires tracking two competing curves — decision risk (decreasing over time as information accumulates) and cost of delay (rising, often exponentially, as development is blocked). Waiting past the intersection delivers no risk reduction but continues to accrue cost. Trade-off analysis is faster but requires knowing the business drivers and their corresponding architecture characteristics up front; if those are unclear or contested, the analysis produces noise rather than signal. Neither technique eliminates the possibility of a wrong decision; they reduce the probability and provide a justifiable rationale when the decision is reviewed later.

## Heuristic

- **Small:** Apply trade-off analysis informally — list two or three architecture characteristics your context demands and ask which option serves them better. Write one sentence of rationale in a comment or commit message. Decide today.
- **Medium:** Run a lightweight trade-off analysis session: identify business drivers, derive two to four architecture characteristics, compare two to three options. If no clear winner emerges within one working session, use the last responsible moment — set a hard date and decide then.
- **Big:** Formalize both techniques. Use Architecture Decision Records (ADRs) to document business drivers, derived characteristics, trade-off matrix, and the final call. Track pending decisions against their last-responsible-moment deadlines in a decision log. Never let a decision remain open past the cost-risk crossover without explicit escalation.

## Agent-build note

An agent cannot feel anxiety about being wrong, but it can exhibit the functional equivalent: repeatedly re-evaluating the same decision across sessions because no decision was ever recorded. Force decisions into the repo as ADRs under `docs/decisions/` with a consistent filename pattern (e.g. `ADR-0042-notification-split.md`) so grep finds them instantly. Encode the derived architecture characteristics as fitness functions (Bash-run gates in CI) — if the decision was that maintainability and testability drive the design, a failing test-coverage gate or a coupling metric gate makes the trade-off enforcement automatic rather than convention-dependent. Document the business driver and the last-responsible-moment date in `CLAUDE.md` for any open decision so the agent recovers context across sessions without re-deriving it from scratch.
