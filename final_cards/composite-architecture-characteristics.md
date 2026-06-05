# Composite Architecture Characteristics

**Theme:** Architecture Characteristics
**Tier:** All tiers

## Principle
Some architecture characteristics — notably "reliability" and "agility" — are composite characteristics: they are not directly measurable themselves, but are defined entirely by the union of other, measurable characteristics. To define any architecture characteristic rigorously, anchor it to what you can measure; if measurement requires naming sub-characteristics, it is composite.

## When to apply
Reach for this concept whenever a stakeholder or requirements document names a characteristic that resists a single direct metric — especially high-level terms like "reliability," "agility," "resilience," or "robustness." Use it also when selecting characteristics for architectural governance: if a composite term is present, decompose it into its measurable constituents before assigning ownership or fitness functions.

## Example
A system requirement states "the platform must be reliable." Decomposed: reliability consists of availability (is the system up when needed?), fault tolerance (does it crash on specific feature paths?), data integrity (are stored values correct?), and data consistency (are values coherent across replicas?). Each of these has an objectively measurable proxy — uptime percentage, crash-rate per deployment, integrity-check failure count, consistency-violation rate — that can feed a dashboard or CI gate. Similarly, "agility" decomposes into maintainability (time/effort to locate and apply a change), testability (bug introduction rate per deployment, testing cycle duration), and deployability (deployment ceremony, frequency, and risk). An agent-built event-driven service that claims to be "agile" should therefore track all three of those sub-characteristics explicitly.

## Trade-off
Using composite labels at the requirements or worksheet level is a compression shortcut: it communicates broad intent cheaply but defers the hard definitional work. Composites are commonly used when trying to stay within a seven-characteristic limit on an architecture worksheet — a pragmatic concession. The cost is that composite terms are unmeasurable as stated, so governance, fitness functions, and architectural validation are impossible until the term is expanded. Over-relying on composites also masks which sub-characteristic is actually failing; "the system is unreliable" gives no signal, whereas "data consistency SLA breached" does.

## Heuristic
If you cannot write a passing/failing metric for a characteristic directly, it is composite — expand it before proceeding.

- **Small:** Keep the full decomposition in a comment or CLAUDE.md entry; you may never build a monitoring dashboard, but the decomposed list tells you what to test locally.
- **Medium:** Decompose composites into sub-characteristics and write at least one automated check (integration test, health endpoint assertion) per sub-characteristic; skip full observability tooling.
- **Big:** Decompose every composite into measurable sub-characteristics, assign each a numerical SLA, and enforce them as fitness functions in CI. Composite terms are permitted only as grouping labels in stakeholder communication — never as the unit of measurement or governance.

## Agent-build note
Composite characteristics are high-value context for an agent builder because the decomposition defines exactly what to instrument. Store the decomposed list in CLAUDE.md under a section like `## Architecture Characteristics` with each sub-characteristic as a named constant (e.g., `AGILITY = [maintainability, testability, deployability]`). The agent can grep that list when adding a new service or writing a test plan, rather than re-deriving it. Where possible, encode each sub-characteristic as a Bash-runnable fitness gate in a CI step (e.g., a test-coverage threshold for testability, a deployment-script line-count limit for deployability ceremony). This transforms implicit architectural intent — which the agent cannot reconstruct from memory across sessions — into enforced, discoverable constraints. Avoid leaving composite terms as undecomposed entries in CLAUDE.md; the agent will treat them as terminal requirements and produce uncheckable work.
