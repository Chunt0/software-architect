# Architecture Styles vs Patterns (Classification)

**Theme:** Architecture Styles
**Tier:** All tiers

## Principle

An architecture style (formerly called a "higher-level architecture pattern") is the overarching structure of an entire system — microservices, modular monolith, event-driven, microkernel, space-based, service-based, pipeline — and must be chosen once per application context. An architecture pattern (e.g., CQRS, circuit breaker, workflow-event pattern) solves a bounded structural problem and can be applied inside any style. The most load-bearing classification cut across all styles is monolithic vs. distributed: that single axis determines which six distributed-architecture tax items (contract versioning, remote availability, network latency, distributed security, distributed transactions, distributed logging) you owe.

## When to apply

Apply this classification framework at the start of any new system or before a major architectural pivot. The concrete trigger is the moment a decision must be made about deployment topology — "do we deploy one unit or many?" Reach for this framework whenever a team confuses a pattern with a style (e.g., "should we use CQRS or microservices?"), or when evaluating trade-offs between styles using architectural characteristic ratings.

## Example

A customer-registration workflow illustrates where the classification matters. In a monolithic style (modular monolith), registering a customer calls four internal components in one process; if any step fails, a standard ACID rollback handles it and no latency budget is consumed. In a microservices style, the same workflow fans out across four to six separate services; each hop adds network latency (2–300 ms per hop depending on environment), security re-authorization latency (2–600 ms per hop), and data-aggregation latency — in a monolith, a seven-table join runs around 17 ms; spread across seven services, each independently retrieves and returns its slice, and the caller assembles the result in memory. These three compounding latency sources together explain why microservices rates only two stars for performance despite five stars for elasticity, modularity, and scalability. ACID rollback is also replaced by BASE transactions (basic availability, soft state, eventual consistency). CQRS (command query responsibility segregation) could be applied inside either style to segregate read and write models; it is a pattern, not a competing choice to microservices.

## Trade-off

**Monolithic styles** (layered, modular monolith, microkernel, pipeline): compile-time contract enforcement, in-process calls measured in microseconds (T-local), ACID transactions, no distributed security overhead, centralized logging. Cost: limited elasticity and scalability; single deployable unit couples release cycles.

**Distributed styles** (microservices, service-based, event-driven, space-based): independent deployability, elastic scaling, fault isolation. Cost — six distributed taxes every distributed system owes regardless of style:
1. **Contract versioning** — remote APIs have no compile-time safety; schema changes silently break callers.
2. **Remote availability** — services may be unreachable; requires timeouts and circuit breakers.
3. **Network latency** — T-remote always exceeds T-local (typical range: 67–200 ms round-trip in practice, not a Google-able constant — measure in your own environment).
4. **Distributed security** — every inter-service call needs authentication/authorization; adds latency on every hop.
5. **Distributed transactions** — no feasible ACID propagation across remote calls; must accept BASE semantics.
6. **Distributed logging** — logs scatter across services; reconstructing the story of a single transaction requires purpose-built aggregation, not an afterthought.

The **style vs. pattern confusion** has its own cost: if CQRS or circuit breaker is mistaken for a style, teams debate the wrong choice ("microservices vs. CQRS") and end up with a system whose overarching structure was never explicitly decided.

## Heuristic

**Small (homelab/local):** Default to a monolithic style. None of the six distributed taxes is offset by the operational benefits at this scale. Pick the style by dominant characteristic — pipeline for data-processing workloads, microkernel for plugin extensibility, layered for simple CRUD. Patterns like CQRS or circuit breaker can still apply inside the monolith when the specific problem calls for them.

**Medium (POC/internal/small-audience):** Choose monolithic unless the architecture characteristics assessment produces a clear distributed need (e.g., independent release cycles across teams, genuinely different scaling profiles per domain). If you cross into distributed, service-based architecture (a few coarse-grained services, still using a shared database) imposes far less distributed tax than microservices and is the right starting point.

**Big (enterprise):** The monolith/distributed decision must be made explicitly and recorded — it determines almost every downstream infrastructure investment. Once in distributed territory, choose style by dominant architectural characteristics (elasticity → space-based; modularity + evolvability → microservices; throughput + responsiveness → event-driven). Use characteristic star ratings as a structured comparison tool, not gut feel. Apply patterns (CQRS, saga, circuit breaker) inside the chosen style to solve bounded problems — never let pattern selection drive the style decision.

**Cross-cutting rule:** Always make the monolithic/distributed cut first. Then choose the style. Then apply patterns within it. Conflating any of these three layers produces architectures that are over-engineered for the wrong reasons.

## Agent-build note

The style vs. pattern distinction is especially important for agent-built systems because an AI coding agent tends to reach for patterns (CQRS, circuit breaker) without first locking in a style — generating code that assumes distributed topology in one session and monolithic topology in another. Mitigate by recording the chosen style and the monolithic/distributed decision explicitly in CLAUDE.md at project start, before any code is written. Example entry:

```
## Architecture
Style: Modular monolith (single deployable unit)
Distributed: No — avoid remote service calls within this system.
Patterns in use: CQRS (read/write models in orders module), circuit breaker (external payment API only).
```

Because the agent navigates by search, use consistent terminology throughout the codebase — never mix "service" for an in-process module and "service" for a remote endpoint in the same repo. A lint rule or a grep-based CI gate (e.g., assert that files under `internal/` contain no HTTP client instantiation) enforces the monolith boundary across sessions without relying on the agent remembering the decision.

The six distributed taxes map directly to things an agent will forget to implement across sessions: timeout/circuit-breaker wiring, per-hop security, contract version checks, compensating-transaction logic, and log-aggregation wiring. If the system is distributed, encode each tax as a fitness gate — a Bash-runnable check the agent must pass before merging — not as a doc comment. For example, a pre-commit hook that greps for `http.Get(` or `rest.Call(` outside designated gateway files catches accidental in-process-to-remote drift before it lands.
