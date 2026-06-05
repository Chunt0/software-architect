# The Out-of-Context Scorecard Anti-Pattern

**Theme:** Anti-Patterns
**Tier:** All tiers

## Principle

A trade-off scorecard (pros/cons matrix) is only the first step of analysis — not the conclusion. Picking the option with the most "pluses" without filtering through your specific architectural context produces wrong answers, because criteria that don't apply to your system should carry zero weight in the decision.

## When to apply

Reach for this check any time you are evaluating two or more architectural options using a scorecard, weighted matrix, or any comparative rubric. The trigger symptom: a team (or agent) tallies up overall winners and losers and picks the "highest score" option without first asking which criteria actually matter in this system right now.

## Example

Consider the classic shared-service vs. custom shared library (JAR/DLL/package) decision. A raw scorecard gives custom shared library the edge: it wins on performance (method call vs. network hop), fault tolerance (nothing remote to fail), scalability (compile-bound, scales with the service), change risk (canary rollout possible), and versioning ease. Shared service wins on heterogeneous code support and high code-volatility. Overall score: library wins. But the concrete context is "four languages in the ecosystem, frequent changes to shared functionality, operational characteristics are not a concern." Filtered to only those criteria — heterogeneous code, high code volatility, dependency management — shared service wins 3–0. The raw scorecard pointed at the wrong answer.

## Trade-off

The anti-pattern trades correctness for convenience: a completed matrix feels like a rigorous decision, so teams stop there. The cost is architectural decisions optimized for a generic "average" system rather than the actual one being built. The remedy adds a mandatory second pass — map each scorecard row to the system's real drivers and zero out (or drop) rows that are irrelevant. Weighting schemes can help, but only if inapplicable criteria are explicitly assigned weight zero rather than a small positive number.

## Heuristic

Always perform two passes: (1) build the full scorecard to make trade-offs visible, (2) filter it through your specific context before reading the score.

- **Small (homelab/local):** Skip the full scorecard; jump directly to the two or three criteria that actually constrain your system — operational overhead and code volatility are usually all that matters at this scale.
- **Medium (POC/internal/small-audience):** Build the scorecard, then explicitly annotate each row as "applies / does not apply" before totalling. Drop zero-weight rows from the summary.
- **Big (enterprise):** Full scorecard plus a written context statement (architecture decision record) that justifies which criteria are active and why. The filtered score — not the raw total — is what drives the decision and gets reviewed.

## Agent-build note

An agent navigating a codebase has no persistent memory of past decisions and no human to ask "does performance matter here?" Without anchoring, it will treat every scorecard criterion as equally live. Mitigate this by encoding the system's active architectural drivers in `CLAUDE.md` (e.g., `# Active constraints: polyglot services, high churn on shared utilities, latency is not a concern`). A fitness gate or lint rule can require that any ADR file contain a `## Context filters` section before it is considered complete — enforcing the second pass mechanically rather than relying on convention. When using subagents for trade-off analysis fan-out, have one subagent enumerate all criteria and a second subagent apply the context filter before aggregating; this mirrors the two-pass discipline in the agent workflow itself.
