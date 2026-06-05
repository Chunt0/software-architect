# Fitness Functions

**Theme:** Architecture Characteristics
**Tier:** All tiers

## Principle

An architecture fitness function (objective integrity assessment) is an automated test that measures whether a specific architectural characteristic — scalability, responsiveness, coupling topology, error rate, cyclomatic complexity, etc. — still meets its target as the system evolves. Fitness function-driven architecture (FFDA) applies these like TDD: write a failing test that describes the architectural goal, then iterate on the architecture until it passes; the test then acts as a permanent guard against regression.

## When to apply

Reach for fitness functions whenever: (a) an architectural characteristic has a measurable target (e.g., p99 response < 240 ms, cyclomatic complexity <= 30, all classes reside in exactly these three domain packages); (b) a trade-off analysis has produced a known downside and you want to verify the downside stays within bounds; (c) you are mid-migration toward a target architecture and need to measure progress and know when you are done; or (d) a bad practice keeps re-emerging that a convention alone cannot stop. The absence of fitness functions is the equivalent of shipping code with no tests: you lose all structural feedback as the system grows.

## Example

The SysOps Squad kata (from "Software Architecture: The Hard Parts") demonstrates structural FFDA directly. A messy monolith has five loosely organized top-level packages; the target architecture is three clean domain packages (ticketing, customer, survey with assignment as a subdomain). A single ArchUnit (Java), ArchUnitNet (.NET/C#), or TSArch (TypeScript) test asserts that every class or module lives under one of those three namespaces — it fails immediately. Developers refactor the directory structure in small increments, re-run the test, and when it finally passes they know the migration is complete. The test then stays in CI permanently, preventing any future change from drifting back. For operational characteristics, a continuous fitness function streams production response-time metrics to a Kafka topic, runs an analytics microservice that tracks the moving average, and pages an architect when the average crosses the SLA threshold — no synthetic test data needed, no false hotspots.

## Trade-off

**Triggered fitness functions** (run in a deployment pipeline on each commit/deploy): detect regressions before production; enable hard gates that block a release. Cost: test data must be maintained, synthetic data poorly models real user distribution and volume, making load-based tests (scalability, elasticity) prone to false positives or missed hotspots. Agility metrics (speed of change) suit triggered well.

**Continuous fitness functions** (running permanently against production): use real traffic and real data distribution — accurate, no test data burden, naturally measure trends over time rather than point-in-time snapshots. Cost: issues are found after release, not before. Scalability and responsiveness characteristics suit continuous well because real production load is the only trustworthy input.

**FFDA as TDD analogy:** the tests start failing (goal not yet met), which is intentional — unlike unit tests, a failing fitness function is not always a blocker but a conversation starter about trade-offs. Fitness functions are not meant to cover every aspect of the architecture, only high-value governance targets. Spamming teams with low-value fitness functions creates alert fatigue and undermines trust in the practice.

## Heuristic

Write fitness functions only for characteristics that are (1) measurable, (2) architecturally significant, and (3) at risk of silent regression. If a characteristic is not a concern today, do not write a fitness function for it.

**Choose triggered vs. continuous by data needs:** if you can write meaningful synthetic test data for it, triggered works; if accurate measurement requires real user behavior or real data volumes, use continuous.

**By characteristic type:** structural integrity (package coupling, namespace layout, cyclomatic complexity, dependency direction) → triggered gate in CI. Scalability, elasticity → continuous in production. Responsiveness/SLA → either, prefer continuous for accuracy. Agility/deployability → triggered at end of each iteration.

**Small (homelab/single service):** one or two triggered structural gates (e.g., cyclomatic complexity, disallowed imports) in CI is sufficient; full FFDA overhead is not justified.

**Medium (POC/internal):** add triggered structural tests via ArchUnit/TSArch and at least one operational threshold (error rate or response time) as a CI gate; introduce a continuous fitness function only when real load exists to measure.

**Big (enterprise/multi-team):** full FFDA practice — triggered structural and process gates per domain, continuous operational monitoring piped through observability infrastructure, explicit high-value governance targets agreed per architectural quantum (bounded context), fitness functions as the primary mechanism for distributed governance replacing manual architecture reviews.

## Agent-build note

Fitness functions are especially valuable for agent-built systems because the agent forgets conventions between sessions and cannot rely on human review to catch silent regressions. Concrete Claude Code implementation:

1. **CLAUDE.md governance table:** Maintain a table of active fitness functions keyed by characteristic name, tool, trigger type, and pass threshold. The agent reads this at session start to know what invariants exist and where to add new ones. Because it lives in the repo it is always recoverable by grep.

2. **Bash-runnable gates:** Implement each triggered fitness function as a standalone script (e.g., `scripts/check-coupling.sh`, `scripts/check-complexity.sh`) that exits non-zero on violation. The agent can execute these directly with `bash scripts/check-coupling.sh` after any refactor to get immediate deterministic feedback without needing to run the full test suite. Wire them into CI as required gates.

3. **Architecture-as-code tests (ArchUnit/TSArch/PyTestArch):** For structural characteristics, encode the target architecture as test files that live alongside the source. The agent can grep for the test file by domain name, read the rule, and understand the coupling constraint without reading the implementation. Consistent naming (e.g., `*ArchTest.java`, `*.arch.spec.ts`) makes all structural gates discoverable in a single pass.

4. **Hooks for blast-radius containment:** Configure a Claude Code post-edit hook to automatically re-run the relevant fitness gate after any file under a monitored package is modified. This gives the agent the fast feedback loop that is the core goal of FFDA — "what is the smallest, fastest possible feedback loop I can create in my system?"

5. **Fitness functions as migration progress trackers:** When the agent is mid-refactor (e.g., breaking up a monolith), a failing FFDA test is the explicit definition of done. Record the target test in CLAUDE.md at the start of the task so the agent can resume across sessions by running the test and reading its output rather than reconstructing intent from code.

6. **Avoid fitness function sprawl:** The agent should not auto-generate fitness functions for every metric it can measure. Gate new fitness function creation on the same criterion as production: the characteristic must be (a) architecturally significant, (b) measurable with deterministic tooling, and (c) at real risk of silent regression from future changes.
