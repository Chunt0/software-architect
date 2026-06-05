# Identifying Microservices

**Theme:** Components & Modeling
**Tier:** All tiers

## Principle
No single decomposition axis — function, data, or request — is sufficient on its own to identify the right microservice boundaries. The correct granularity emerges from an iterative five-step loop that applies all three axes in sequence, using service interdependency count and orchestration ratio as the feedback signal to coarsen or split services.

## When to apply
Use this when deciding how to decompose a system into microservices: at initial design, whenever a service boundary feels wrong (too chatty, too fat, or too fine-grained), or when adding features causes cascading inter-service calls. The trigger is any moment you ask "should this be one service or two?"

## Example
A coarse-grained service on the left handles two functional areas, A and B. Data mapping shows A and B use entirely separate table groups with no overlap — a clean seam — so the service splits into two. A second coarse-grained service on the right handles A, B, and C, but all three functions share the same table groups; no seam exists, so that service stays merged. The split creates a crossover: the right-hand service now needs data from the left-hand service, adding inter-service communication. Measuring requests shows 80% go to each left-hand service independently; only 20% require orchestration between them, so the split holds. If the ratio inverted — 80% of requests needed both left-hand services together — retrograde to step 4 and merge them, eliminating that inter-service call entirely.

## Trade-off
Every inter-service communication degrades nearly every "-ility": latency, scalability, deployability, testability, fault tolerance, and availability all worsen. Fine-grained splitting feels clean on a diagram but creates a "big ball of distributed mud" at runtime if inter-service call volume is high. Conversely, coarsening to eliminate calls re-introduces coupling and risks monolith creep. The loop never fully terminates — new features re-enter the process.

## Heuristic
Apply the 80/20 orchestration rule: if 80% of requests to a set of services are independent, the split is acceptable; if 80% require coordination (orchestration), merge them and re-evaluate dependencies.

- **Small (homelab/local):** Skip microservices entirely unless the domain genuinely demands independent deployment. One deployable unit is almost always correct.
- **Medium (POC/internal/small-audience):** Run the five-step loop once at design time; accept 2-4 services max. Do not split further without a measured orchestration ratio showing the split pays off.
- **Big (enterprise):** Run the full iterative loop continuously — revisit granularity every time significant features are added. Track inter-service call frequency and orchestration ratios as live metrics, not one-time design decisions.

## Agent-build note
The iterative loop is high-value for an agent builder because it produces a concrete, testable decision rule (the 80/20 orchestration ratio) rather than a judgment call. Encode the current service boundary decisions and their rationale in `CLAUDE.md` or per-service `ARCHITECTURE.md` files so the agent can recover intent across sessions without re-deriving it from code. Add a fitness function (a Bash-runnable gate in CI) that counts inter-service call sites — if the count grows past a threshold, the gate fails and forces re-evaluation before merging. Because agents navigate by grep, keep service names stable and greppable (e.g., `CustomerProfileService`, not `SvcA`); unstable names shred the agent's ability to reason about dependency crossovers. When the loop triggers a merge or split, a subagent can be fanned out to enumerate all callers of the affected service interface before the change lands.
