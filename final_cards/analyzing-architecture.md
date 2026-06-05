# Analyzing Architecture Structurally

**Theme:** Components & Modeling
**Tier:** All tiers

## Principle

Architecture vitality requires continuously measuring the structure — components, coupling, and size — for signs of structural decay (cracks and seams in the pylons). The unit of analysis is the component (package structure or service), not individual classes; what matters is inter-component coupling, not intra-component coupling. Trends in metrics are the signal; single snapshot values are noise.

## When to apply

Reach for this when: a system has been growing for more than one iteration and nobody has measured coupling recently; you are deciding whether a microservices style is the right fit; you are preparing to break apart a monolith; a CI build reveals rising complexity trends; or an architecture decision log review is due. Apply at every meaningful iteration boundary, not just at crisis.

## Example

A layered e-commerce system starts with six business-layer components — inventory management, order placement, customer notification, order fulfillment, customer tracking, reference manager. Over time, shared utility libraries grow, orchestration services multiply to aggregate data across components, and the reference manager's afferent coupling (CA — who depends on it) balloons. Running a tool like SonarGraph or JDepend reveals the reference-manager package has grown from 6 to 23 classes and 9,000 lines — numbers that are only meaningful as a trend tracked iteration after iteration. Depth-of-inheritance tree (DIT) crossing package boundaries means any future extraction will require shared libraries — themselves a new source of decay. Those trends, not the raw numbers, are the actionable signal.

## Trade-off

Measuring coupling and size accurately requires tooling and discipline; without it, decay is invisible until the system is already in crisis. Over-reacting to a single snapshot (one high cyclomatic-complexity method, one large class) wastes time on local cleanup that doesn't move architectural risk. Temporal coupling — timing dependencies between components that must execute in a certain order or within a single transaction — is harder to detect than static coupling; no existing tool finds all of it, and missing it understates true structural risk. In microservices specifically, the five decay patterns (shared libraries, excessive inter-service communication, orchestration sprawl, aggregation with state, database coupling) each individually look like pragmatic compromises but collectively destroy the ilities (scalability, deployability, testability) that justified the style in the first place.

## Heuristic

Track seven core metrics per component each iteration: number of classes, lines of code, average path complexity (1 + paths/method, healthy range 2–4), WMC (weighted methods per class), DIT cross-component, CA (afferent coupling — who calls me), CE (efferent coupling — who I call). Act on the trend, not the point-in-time value.

**Small (homelab / local):** Skip formal tooling; use a single grep-based script to count classes-per-package and direct imports per module. Two rising metrics over two iterations is sufficient signal to refactor.

**Medium (POC / internal / small-audience):** Run a lightweight static-analysis pass (e.g., SonarGraph, dependency-cruiser for JS/TS) per CI build. Gate on CA > threshold for your most-shared module; block merges that add new cross-component DIT dependencies without a justifying ADR.

**Big (enterprise):** Full metric suite in CI with trend dashboards. Enforce fitness functions (see the fitness-functions card) for coupling budgets. Flag any new shared library in a microservices ecosystem for architecture review; treat orchestration services and stateful aggregators as decay indicators requiring explicit sign-off.

For microservices at any tier: each crack — shared lib, inter-service call chain, orchestrator, stateful aggregator, shared database — is acceptable in small numbers; when they cluster into seams, the architecture style is wrong for the workload. Prefer moving back to a service-based or modular monolith over papering over the seams.

## Agent-build note

An AI coding agent faces exactly the decay patterns these lessons describe, only faster. Without a human team to notice drift, coupling accumulates across sessions silently. Concrete mitigations:

- **Greppable component boundaries:** Keep one package/directory per component with a consistent naming convention (`app.<layer>.<component>`). An agent navigating by `grep`/`find` can then measure component size and imports mechanically.
- **Fitness-function gates in CI:** Encode the seven core metrics as executable checks (a short Bash script using `wc`, `grep`, or `dependency-cruiser` / `depcheck`) that run on every push. Store thresholds in a committed config file so the agent reads them as constraints, not conventions. Rising trend = failing gate = blocked merge.
- **CLAUDE.md as ADR anchor:** Record each intentional coupling decision (why this shared library exists, why this orchestrator was accepted) in `CLAUDE.md` or an `adr/` directory. Because the agent recovers intent by reading the repo, inline rationale has double value — it prevents the agent from undoing a deliberate trade-off in a later session.
- **Temporal coupling is invisible to grep:** Flag it in code comments and CLAUDE.md explicitly (`# TEMPORAL: must run after X`). The agent cannot infer timing dependencies from static analysis alone.
- **Microservices decay check:** Add a CI gate that counts shared-library dependencies across services and inter-service call chains (parse import graphs or OpenAPI references). If the count exceeds the agreed threshold, the gate fails and the agent must file a justification ADR before the merge can proceed.
