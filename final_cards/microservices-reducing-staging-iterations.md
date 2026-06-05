# Microservices: Reducing Staging Iterations

**Theme:** Architecture Styles
**Tier:** All tiers

## Principle

A staging iteration (an iteration that delivers no visible change in architecture and no business value) is a risk and schedule liability. The fix is not to eliminate necessary infrastructure work but to convert non-dependent staging iterations into parallel work streams, so architecture transformation and operational setup advance simultaneously rather than sequentially.

## When to apply

Trigger this when planning a migration to microservices (or service-based architecture) and the roadmap shows two or more sequential phases dedicated purely to infrastructure, tooling, or DevOps setup before the first real service is written. If the first business-visible deliverable is more than three months out, check for staging iterations that can be parallelized.

## Example

A team plans five sequential iterations: (1) stand up continuous delivery, (2) containerization and deployment automation, (3) separate UI from backend, (4) write infrastructure services, (5) first customer service. Under the sequential plan, business value arrives seven months in — long enough for stakeholders to dismiss the effort as a "science experiment." The key dependency check reveals that separating the UI from the backend (iteration 3) does not require a fully operational DevOps environment. Running the architecture transformation in parallel with the DevOps setup brings the first business-visible deliverable roughly four months earlier. As a side effect, the DevOps team now has real services to target instead of hello-world samples, producing a better-tuned infrastructure.

## Trade-off

Parallelization requires splitting the team: some members work on DevOps/infrastructure while others drive the architecture migration. This increases coordination overhead and means the early services must be manually deployed or use partial infrastructure. You also accept that the DevOps environment will be somewhat speculative in its early iterations — refined by real service profiles rather than designed up front. The risk of a hastily assembled infrastructure is lower than the risk of delivering zero business value for half a year.

## Heuristic

Before treating any phase as an iteration, ask: "Is this a hard dependency for the next architecture change, or is it only a soft dependency?" If soft, run it as a parallel work stream.

- **Small:** Staging iterations almost never arise — a single-service or monolith-to-two-service migration has no DevOps complexity worth sequencing. Skip this analysis entirely.
- **Medium:** One parallel stream is usually sufficient. Identify the single biggest non-dependent setup block (e.g., containerization, CI pipeline) and parallelize it with the first real service decomposition.
- **Big:** Multiple parallel streams are expected and necessary. Model the full dependency graph of the migration phases; any node with no incoming edge from the current architecture state is a candidate for parallelization. The DevOps infrastructure should be driven by real services as early as possible to avoid over-engineering for imaginary load profiles.

## Agent-build note

An AI coding agent defaults to sequential execution — it will serialize migration phases unless explicitly told otherwise, replicating the exact staging-iteration problem this card solves. The critical failure mode: the agent sees "Phase 2 (containerization) is not done" and refuses to start Phase 3 (UI separation), even though no real dependency exists. Prevent this by encoding dependency annotations directly in the migration task file or CLAUDE.md: tag each phase with `DEPENDS_ON: none` or `DEPENDS_ON: phase-N` so the agent can determine parallelism without reconstructing intent. Add a Bash CI check that reads these tags and fails if a `DEPENDS_ON: none` phase is blocked behind an incomplete phase in the tracker — this catches the agent silently re-serializing work across sessions. Greppable markers (`PARALLEL_STREAM:`, `STAGING_ITER:`) in ADRs or task files let a future agent session audit the full dependency graph in a single search.
