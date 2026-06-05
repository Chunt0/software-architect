# Architectural Modularity

**Theme:** Coupling & Modularity
**Tier:** All tiers

## Principle
Architectural modularity — breaking a system into separately deployable units of software — is a prerequisite for maintainability, testability, deployability, scalability, and fault tolerance. Granularity (how small those units are) is a separate and dangerous variable: too much inter-unit coupling destroys every benefit of modularity regardless of how many pieces you have.

## When to apply
Apply this when: the codebase has grown to the point where no single context window can hold the full system; a change in one area requires regression-testing or redeploying the whole; scaling one function forces scaling everything; or a single fault takes down unrelated functionality. Also apply it proactively when designing any system expected to evolve independently across functional domains.

## Example
A monolithic order-processing system has 12,000 regression tests that take hours to run; locating where a pricing-logic fix belongs requires scanning the whole codebase. Splitting into separately deployed services — inventory, pricing, fulfillment — means a change to pricing is self-contained: test scope narrows to that module, deployment ceremony drops to a CLI command, and a memory-exhaustion bug in fulfillment does not take down order intake. However, if those three services then call each other freely to share data, all five benefits collapse: deployability reverts to weekend-window coordination, testability requires exercising all services together, and a single service failure again halts everything.

## Trade-off
Modularity trades monolith simplicity and zero-latency in-process calls for deployment independence and fault isolation. The critical failure mode is over-granularity with high coupling: many small services that are tightly interconnected give you the operational overhead of distributed systems with none of the independence benefits. As the maxim goes: "Embrace modularity, but beware of granularity."

## Heuristic
- **Small (homelab/local):** A single modular monolith with clear package/namespace boundaries is the right call. No separate deployment units; enforce module isolation through package visibility rules or linting.
- **Medium (POC/internal/small-audience):** Split into separately deployed units only along real, stable domain boundaries where independent deployability or fault isolation is actually needed. Default to fewer, larger modules with explicit interfaces rather than many fine-grained services.
- **Big (enterprise):** Independently deployed services are justified. The governing rule shifts to coupling control: each service must be deployable without coordinating with others, or you have distributed-monolith coupling and none of the benefits.

Across all tiers: never split first for granularity's sake. Ask "can this change, scale, and fail independently?" If no, it's a premature split.

## Agent-build note
Modularity directly addresses agent context-window limits: a bounded module that can be fully understood by reading a handful of files is far more amenable to safe agent-driven changes than a 50-file monolith. Enforce module boundaries through mechanisms the agent runs rather than conventions it must remember — package-level access rules, import-lint rules in CI, or a Bash fitness gate (`grep -r "import.*forbidden_module"` failing the build). Store the rationale for each module split in CLAUDE.md or inline ADRs so a future agent session can recover intent without re-reasoning from scratch. When using subagents for parallel work, module boundaries are natural fan-out seams: each subagent operates within one module, minimizing cross-agent state conflicts. Avoid coupling modules through shared mutable config or global singletons — the agent cannot easily trace those paths, making blast radius unpredictable during sweeping changes.
