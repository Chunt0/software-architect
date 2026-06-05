# Understanding Hybrid Architectures

**Theme:** Architecture Styles
**Tier:** All tiers

## Principle

Real-world systems rarely map cleanly to a single architecture style; most production systems are hybrids that combine two styles to gain specific "-ility" improvements. When forming a hybrid, the resulting architecture characteristics (the "star ratings" for qualities like deployability, fault tolerance, testability, etc.) cannot be derived by simple addition — each characteristic must be analyzed individually against the structural constraints of each combined style, because some constraints cancel gains out entirely.

## When to apply

Reach for this when a single style satisfies most but not all critical architecture characteristics, and a second style directly addresses the gap (e.g., a microkernel system needs better elasticity → layer in event-driven messaging). Also apply when migrating from a monolith: service-based microservices is the canonical hybrid entry point. Do NOT combine styles speculatively — every added style raises cost, complexity, and testability burden.

## Example

An event-driven microkernel (plugin-based) architecture routes communication between the core system and its plug-in components through an async message broker instead of direct calls. The hybrid gains one star each in deployability (plug-ins can be redeployed independently without touching the core), elasticity and scalability (async fire-and-forget frees the core system faster), evolvability (adding new plug-ins without monolithic redeploy), and performance (async multicast lets the core system run multiple plug-ins in parallel without blocking). However, fault tolerance stays at one star — the core system remains a single point of failure regardless of the broker — cost drops two stars (broker licensing, longer dev cycles), simplicity drops one star, and testability drops one star because testing async event flows is significantly harder than testing direct calls.

## Trade-off

Every hybrid is a deliberate exchange: you pay in cost, simplicity, and testability to gain targeted "-ility" improvements elsewhere. The critical failure mode is assuming that a style rated 5 stars for fault tolerance "donates" those stars to the hybrid — structural constraints (like a microkernel's mandatory routing through the core system) can nullify the donation entirely. Adding a second style never makes the system cheaper or simpler; those columns only go down.

## Heuristic

Analyze each architecture characteristic independently against both styles before committing to the hybrid — never average or add star ratings.

- **Small (homelab/local):** Avoid hybrids. A single style is almost always sufficient; the complexity overhead of a hybrid exceeds any benefit at this scale.
- **Medium (POC/internal/small-audience):** One hybrid combination is acceptable when a single clear gap exists (e.g., service-based microservices for a monolith migration). Confirm the specific "-ility" you need improves and verify testability doesn't drop below acceptable.
- **Big (enterprise):** Hybrids are expected and often necessary. Do the full characteristic-by-characteristic analysis before adopting, document the rationale in an ADR, and instrument the gained characteristics (deploy frequency, latency, elasticity metrics) to confirm the trade was worthwhile.

## Agent-build note

Hybrid architectures amplify the agent's known weaknesses. Each added style introduces cross-cutting contracts (event schemas, plug-in interfaces, broker configuration) that span multiple files and modules — exactly the kind of sprawling reasoning an agent struggles with across sessions. Mitigate by encoding the hybrid's structural rules as enforced guardrails rather than conventions: use schema validation (e.g., JSON Schema or Avro for event payloads) checked in CI, integration tests that exercise the async paths (the testability penalty is real and hits agent-authored code hard because the agent cannot manually observe message flows), and fitness functions run via Bash that assert deployment independence (e.g., verify no shared runtime dependencies between plug-in containers). Store the characteristic-by-characteristic analysis in CLAUDE.md so the agent can recover the architectural intent on a fresh session without re-deriving it. When using subagents to build separate plug-ins or services in the hybrid, define module boundaries and interface contracts in a shared schema file the subagents all read first — this is the hybrid's "seam" and must be explicit in the repo, not implicit.
