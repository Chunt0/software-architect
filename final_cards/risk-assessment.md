# Assessing Architectural Risk

**Theme:** Decisions & Governance
**Tier:** All tiers

## Principle

Architectural risk is not a gut feeling — it is the product of two measurable dimensions (impact × likelihood) applied to a structured matrix of architecture characteristics (also called quality attributes or non-functional requirements) across meaningful scopes of the system. A one-time snapshot is not enough; risk must be continuously measured with fitness functions (automated integrity checks) that reveal direction — whether risk is improving or degrading — as the system and business evolve.

## When to apply

Reach for this when: you are making a significant structural decision (choosing an architecture style, adding a service boundary, changing a data-persistence strategy); when a system is entering high-load or compliance-sensitive territory; when you need to prioritize where to invest reliability or performance work; or on any recurring cadence to verify that recent changes have not silently elevated risk in areas previously marked safe. The absence of a formal assessment is itself an architectural risk.

## Example

A standardized-testing platform must serve 20,000–120,000 concurrent students. Assessing elasticity risk for the test-taking domain: the test-taker service reads the next question from a database (impact = high because slow reads block students; likelihood = medium/2 because reads can be optimized → risk score = 6, high). The auto-grader dequeues answers and writes to a database (impact = high; likelihood = high/3 because writes are slower than reads and the queue could fill under peak load → risk score = 9, critical). The domain-level elasticity score is the worst-case cell: 9. Availability and data integrity sum to the highest column totals across the full matrix, making them the system-wide priority investments — a conclusion that would not be visible without the aggregated view.

## Trade-off

The matrix approach trades speed of intuition for objectivity and defensibility: it takes real effort to define the right context (per-service vs. per-domain) and select the right criteria, and the numbers are only as good as the impact/likelihood estimates. Assessing by individual service gives fine-grained resolution but misses cross-service workflow risk; assessing by domain area gives cross-cutting visibility but obscures internal hot-spots. Fitness functions (trend-based or threshold-based) add continuous measurement but require instrumentation investment up-front. Skipping formal measurement leaves you with a stale snapshot that cannot detect whether a recent change silently pushed a medium-risk area into red.

## Heuristic

**All tiers:** Structure risk as a matrix of (context scope) × (architecture characteristics), score each cell as impact × likelihood (1/2/3 each; low=1–2, medium=3–4, high=6–9), sum rows and columns to find priority areas, and re-run on every significant structural change.

**Small (homelab/local):** A lightweight 3×3 matrix (3 domain areas, 3 key characteristics) is sufficient; skip formal fitness functions and use manual spot-checks or simple scripts. Focus on the one or two characteristics that actually matter for your workload (e.g., reliability, security).

**Medium (POC/internal/small-audience):** Use the full matrix with architecture characteristics as criteria. Add at least threshold-based fitness functions for the highest-risk cells (score ≥ 6). Review the matrix before each release milestone.

**Big (enterprise):** Maintain a living risk matrix in the repo, with automated trend-based and threshold-based fitness functions wired into CI. Aggregate row/column sums to drive quarterly architecture reviews. Any cell reaching score 9 should trigger a formal mitigation workstream.

## Agent-build note

This technique is particularly well-suited to agent-built systems because the agent forgets context between sessions — a risk matrix checked into the repo (e.g., as a structured YAML or markdown table in `CLAUDE.md` or a dedicated `RISK_MATRIX.md`) becomes persistent agent memory for which areas are known-high-risk. Fitness functions translate directly to Bash-run gates: the agent can execute response-time probes, queue-depth checks, and threshold assertions as part of a CI hook or a `bash fitness/check-elasticity.sh` command, getting an objective pass/fail signal without needing to reason from first principles each session. Use greppable, consistent names for risk criteria (e.g., `RISK:elasticity`, `RISK:data-integrity`) as inline comments near the relevant services so a grep scan instantly surfaces all code tagged to a known risk area. For high-risk cells (score ≥ 6), encode the constraint as a type, schema validation, or enforced test rather than a documented convention — the agent will find and respect a failing test far more reliably than a prose warning.
