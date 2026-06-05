# Architectural Intersections (Architectural Nexus)

**Theme:** The Architect Role & Soft Skills
**Tier:** All tiers

## Principle
Architecture does not live in a silo — it must remain in continuous alignment with nine surrounding domains: implementation, infrastructure, data topology, engineering practices, team topology, systems integration, business environment, enterprise constraints, and generative AI. Misalignment in any one domain silently degrades the architectural characteristics you designed for. An agent-built system faces the same physics: if the deployment topology contradicts the scalability assumptions baked into the code, no amount of correct code recovers the lost characteristic.

## When to apply
Trigger this reasoning whenever an architectural decision is being made or revisited, and especially when a designed characteristic (scalability, agility, testability) is not materializing in practice. Also trigger it when adding a new external dependency, changing infrastructure, aligning with a new data partitioning strategy, or ingesting a third-party AI service — any time a boundary between the architecture and an adjacent domain is touched.

## Example
An agent designs a modular monolith (domain-partitioned architecture) to maximize deployment agility and minimize cross-boundary coupling. It then scaffolds CI/CD pipelines that deploy each module independently — aligned. But if the data topology is monolithic (single shared database), the infrastructure intersection is broken: the agent has designed for agility while the data layer imposes tight coupling. Features that span domains require coordinated schema migrations, negating the agility characteristic. A second example: an agent builds a microservices system with database-per-service (dedicated topology), then discovers the enterprise SBOM (Software Bill of Materials — a mandated inventory of every library in the release) policy requires a specific approved connection-pooling library that is incompatible with one service's ORM — the enterprise intersection kills a deployment gate. Both failures were invisible until the intersection was checked.

## Trade-off
Checking all nine intersections costs upfront analysis time and may reveal that the chosen architectural style is genuinely incompatible with a fixed constraint (e.g., enterprise policy mandates a library that conflicts with your chosen framework). The benefit is catching these misalignments before they are baked into hundreds of files. Ignoring intersections is faster in the short term but produces architectural debt that manifests as mysterious performance ceilings, blocked releases, or features that require disproportionate effort to ship. The failure mode of over-indexing on intersections is paralysis — trying to satisfy all nine simultaneously before any implementation begins.

## Heuristic
**Small:** Check three intersections before building: data topology (monolithic vs. dedicated), infrastructure (does the deployment target actually support the operational characteristics you need), and engineering practices (does the toolchain support the pipeline you plan). Skip team topology and enterprise entirely.

**Medium:** Add systems integration and business environment to the Small checklist. Verify that third-party service contracts and SLAs are compatible with your availability/latency characteristics. If an enterprise SBOM or library policy exists, scan for it early.

**Big:** All nine intersections are live concerns. Use fitness functions (automated architectural tests run in CI) to continuously measure alignment — not one-time design reviews. Treat misalignment signals (merge-conflict rates, ticket counts per feature, failed SBOM gates) as architectural metrics, not operational noise.

## Agent-build note
For an AI coding agent in Claude Code, the most actionable intersections are those enforceable by automated gates rather than human review:

- **Implementation alignment:** Add architecture fitness functions as Bash-invocable tests (e.g., ArchUnit-style import rules, module boundary checks) and wire them as CI gates. The agent can run these after any structural change without human review.
- **Infrastructure alignment:** Encode infrastructure constraints (pod memory limits, replica counts, DB connection limits) as checked assertions in integration tests or IaC validation steps — not README prose the agent will forget.
- **Data topology alignment:** Document the chosen topology (`monolithic | domain | dedicated`) as a single grep-stable constant in a schema file (e.g., `CLAUDE.md` or `arch/topology.ts`). Any agent session can grep for it to orient decisions.
- **Engineering practices:** Wire linting, type-checking, and test coverage thresholds as pre-commit hooks or CI stages the agent triggers via Bash. Agility characteristics only survive if the pipeline enforces them mechanically.
- **Enterprise/SBOM alignment:** Run SBOM tooling (e.g., `syft`, `grype`) as a CI fitness gate. The agent can check compliance on every release without manual intervention.
- **Generative AI intersection:** When the system incorporates LLM calls, encode guardrails and eval thresholds as runnable tests (e.g., `npm run evals`) so the agent can verify AI behavior alignment as part of the normal feedback loop.

The agent should record active intersection decisions in `CLAUDE.md` as brief, grep-stable annotations (e.g., `# DATA_TOPOLOGY: dedicated`) so that any future session can recover context without re-deriving it from code.
