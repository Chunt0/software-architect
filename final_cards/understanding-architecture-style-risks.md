# Understanding Architecture Style Risks

**Theme:** Architecture Styles
**Tier:** All tiers

## Principle
Star ratings on architecture-style comparison charts are not pass/fail gates — they are risk locators. A low rating in a characteristic signals where you are likely to incur pain, not that the style is forbidden; the right response is to identify the risk and decide whether it can be mitigated, not to discard the style outright.

## When to apply
Reach for this whenever an architecture-style comparison chart shows a low score (1–2 stars) for a characteristic your system requires — for example, choosing microservices for a high-performance system, or choosing a layered monolith for a system expecting high change velocity. Also apply it when cost concerns arise from a star rating ("microservices looks too expensive — can we still use it?").

## Example
A team selects microservices for a high-performance system but the style scores only 2 stars for performance. The root cause is latency from inter-service communication: every fan-out request incurs network latency (60–300 ms per hop), security latency (endpoint authentication overhead), and data latency (multiple discrete database calls). For a chain of two services these add up quickly; for fine-grained single-purpose services they compound. Risk mitigations include: adjusting service granularity (merging highly semantically coupled services into one deployment unit), sharing data across a broader bounded context, co-locating communicating services in the same Kubernetes pod (reducing 60–300 ms hops to 1–2 ms local calls), or using in-memory replicated caches (Apache Ignite, Hazelcast, Coherence) to eliminate repeated database round-trips. Each mitigation carries its own trade-off — co-location, for instance, degrades fault tolerance and independent scalability.

## Trade-off
Every mitigation introduces a new cost or constraint. Merging services to reduce latency increases deployment coupling and narrows the bounded context. Co-service location (co-locating services in the same pod or VM) sacrifices the fault-tolerance and scalability benefits that originally justified distributing those services. In-memory caching adds infrastructure complexity and cache-invalidation risk. Hybrids (mixing microservices with service-based architecture to cut cost) reduce purity and require explicit boundary governance. Ignoring the risk instead of mitigating it leads to production failures in exactly the characteristic the rating warned about.

## Heuristic
Read low star ratings as "here be dragons" flags, not dead ends — then explicitly plan your mitigation before committing to the style.

- **Small (homelab/local):** A 1–2 star risk in a characteristic you need is usually a signal to switch styles entirely; mitigation infrastructure (caching tiers, co-location orchestration) is disproportionate overhead at this scale.
- **Medium (POC/internal/small-audience):** Adopt the style if the rating matches your dominant characteristics; where it doesn't, pick the lightest mitigation (granularity adjustment or a hybrid) and document the risk explicitly. Avoid heavyweight mitigations that consume more time than the system warrants.
- **Big (enterprise):** Proceed with the chosen style and invest in mitigations proportionate to risk severity — co-location, distributed caching, hybrid decomposition, automated fitness functions (see below). Cost mitigations (e.g., partial service-based architecture instead of pure microservices) are worth modeling explicitly before committing.

Monolith corollary: layered and modular monoliths score low on maintainability, testability, and deployability. If change velocity is high, the mitigation is small/well-structured modules plus automated fitness functions and tight governance — not necessarily abandoning the monolith.

## Agent-build note
The star ratings that drove the style choice — and whichever mitigations were selected — must be written into `CLAUDE.md` and an ADR, because an agent has no other way to know that a performance-vs-granularity trade-off was deliberate rather than a mistake to correct. Concretely: if co-service location was chosen as the latency mitigation, document the co-located pod grouping and its fault-isolation cost in `CLAUDE.md` so the agent does not "fix" it by splitting the pod in a future refactor. If granularity was adjusted to reduce fan-out, name the merged service and the original rationale so the agent doesn't re-split it chasing single-responsibility. For any mitigation with a measurable proxy (response-time P99, inter-service call count), implement a Bash-runnable fitness function (e.g., `scripts/check-latency-budget.sh`) and reference it from `CLAUDE.md` so the agent can re-run the gate after structural changes. When the cost risk was mitigated by a service-based/microservices hybrid, encode the boundary explicitly in directory structure and module naming so the agent can grep the seam without reconstructing the full architecture from scratch.
