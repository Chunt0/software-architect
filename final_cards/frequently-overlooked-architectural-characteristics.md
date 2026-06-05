# Frequently Overlooked Architectural Characteristics

**Theme:** Architecture Characteristics
**Tier:** All tiers

## Principle

Four architectural characteristics (non-functional requirements, or system quality attributes) are repeatedly undervalued by junior architects — feasibility, observability, agility, and modularity — while teams fixate on the more visible operational characteristics such as responsiveness and scalability. Skipping even one of these four produces systems that can't be delivered, can't be monitored, can't change fast enough, or can't grow without becoming a tangled whole.

## When to apply

Reach for this checklist whenever you are identifying or finalizing architectural characteristics for a new system or a significant change. Apply it as a gate: before committing to any style or topology, confirm that all four overlooked characteristics have been explicitly evaluated — not assumed, not deferred.

## Example

A team designs a microservices trading platform and correctly identifies low latency and data integrity from the domain. They never ask whether the team has the distributed-systems skills to operate it (feasibility), treat logging as a post-launch concern (observability bolted on), and skip defining deployment ceremony and change frequency targets (agility). Six months in, the system can't be safely deployed more than once a month, bugs triple because no fitness functions track quality, and adding a new asset class requires touching eleven services. Each gap maps directly to one of the four overlooked characteristics.

## Trade-off

Explicitly addressing all four characteristics adds upfront scope and may constrain style choices — a full observability platform costs real time to instrument, and high modularity via microservices demands team capability that feasibility assessment might rule out. The competing force is the seductive simplicity of writing "scalable and fast" on a whiteboard and moving on. The failure mode of omission is worse: retrofitting observability into a live distributed system, or rearchitecting for modularity under production pressure, are both orders of magnitude more expensive than designing them in at the start.

## Heuristic

**Feasibility:** Before picking any architecture style, verify time budget, cost budget, and team skill set can actually realize it.
- Small: feasibility is often the only architectural characteristic that matters — pick the style the agent (or the one human reviewing it) can finish and operate.
- Medium: evaluate team capability explicitly; a sophisticated style chosen for a POC but handed to a novice maintainer is an anti-pattern.
- Big: formal feasibility review against team headcount, skill matrix, and timeline; revisit it at every significant scope change.

**Observability:** Instrument before you ship, not after.
- Small: minimal structured logging and a health endpoint; no fitness functions required.
- Medium: distributed tracing on service boundaries; at least one automated fitness function (e.g., error rate) in CI.
- Big: observability is a first-class architectural characteristic with its own component; all fitness functions gated in the pipeline.

**Agility (maintainability + testability + deployability + evolvability):** Track time-to-market and error rates as architectural metrics.
- Small: fast feedback loop matters most; keep code local and testable without infrastructure.
- Medium: define and measure deployment ceremony and frequency; treat rising bug counts as an architectural signal.
- Big: agility SLOs (deploy frequency, mean time to recovery, change failure rate) are architectural requirements, not engineering preferences.

**Modularity:** Break functionality into bounded, independently changeable pieces regardless of topology.
- Small: modular monolith is sufficient and often optimal — domain-partitioned packages with no internal cross-cutting calls.
- Medium: service-based architecture (coarse-grained domain services) or modular monolith; avoid microservices unless elasticity demands it.
- Big: microservices or event-driven architecture for highest modularity; microkernel for plugin-extensible platforms.

## Agent-build note

All four characteristics have direct agent-build implications:

**Feasibility** for an agent-built system means: prefer the simplest architecture style the agent can implement, verify, and operate within a single session's context. Complexity that would require a human team to orchestrate is simply infeasible — note this in CLAUDE.md so future sessions don't re-propose it.

**Observability** is doubly critical because the agent cannot eyeball a running system — it must run things. Instrument with structured JSON logs and a `/health` or `/metrics` endpoint from day one. Wire a Bash fitness-function gate in CI (`curl localhost:PORT/health && exit 0`) so the agent gets a deterministic pass/fail signal it can act on rather than inferring system state from code alone.

**Agility/testability** maps directly to the agent's verification loop. Favor fast, deterministic unit tests over long integration suites; the agent runs tests as its primary confirmation mechanism. Maintainability means co-locating related logic so a grep or a single file read reveals the change surface — no cross-cutting magic or metaprogramming the agent must infer.

**Modularity** combats context-window limits: a well-bounded module can be understood, changed, and tested by reading a small number of files. Put explicit module boundaries in CLAUDE.md (e.g., "auth lives only under `/src/auth`; never import auth internals from outside that directory") and enforce them with a lint rule or import-boundary fitness function so the agent cannot accidentally collapse the structure across sessions.
