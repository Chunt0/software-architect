# Scalability & Elasticity

**Theme:** Architecture Characteristics
**Tier:** All tiers

## Principle

Scalability is **consistent response time as user load or requests gradually increase over time** — not fast response time. Elasticity is a related but distinct characteristic: the ability to remain responsive during sudden, large spikes in load (instantaneous burst, not gradual growth). A slow-but-consistent system is scalable; a fast-but-degrading one is not. The ultimate lever for scaling higher is improving responsiveness — faster transactions mean more capacity headroom.

## When to apply

- You are choosing an architecture style and load growth or traffic spikes are stated requirements.
- Response times are degrading as user/request count increases (correlation graph curves upward non-linearly).
- You need to distinguish a scalability problem from a pure performance problem: flat response time at high load rules out a scalability issue even if latency is high.
- You are sizing caching, async messaging, connection pools, or data layer strategy for a service.
- An event-driven, microservices, or space-based style is under consideration and you need to justify or challenge it on cost/complexity grounds.

## Example

An electronics-recycling quote-and-recycle system has a public-facing quoting service and several internal processors (receiving, assessment, accounting, reporting). As a monolith, scaling for quote traffic forces all other functionality to scale too, at high mean-time-to-startup (MTTS, the time for a new instance to become ready — minutes for a monolith). Migrating to microservices drops MTTS to seconds, allows per-service scaling, and lets data scale independently. Adding an in-memory cache to the quoting service eliminates most read trips to the database, preserving database connections for writes — two independent scalability gains from one change. In contrast, a concert-ticketing system (few users at rest, massive spike at ticket-sale announcement) needs **elasticity**, not just scalability: MTTS must be measured in milliseconds, which only space-based architecture (tuple-space / in-memory data grid, no database connection on spin-up) achieves, at the cost of eventual-consistency complexity.

## Trade-off

| Approach | Scalability / Elasticity | Cost / Complexity | MTTS |
|---|---|---|---|
| Monolith (layered, modular) | Low — must scale all-or-nothing; shared DB is a bottleneck | Low | Minutes |
| Event-driven architecture (EDA) | Good — processors scale independently, back-pressure via queues; shared DB still constrains | Medium | Variable (varies by processor size + DB connection) |
| Microservices | Very good — fine-grained / near-function-level scaling; data scaled per service | High | Seconds |
| Space-based (tuple-space) | Highest — removes database as the scalability constraint; uses in-memory data grid | Highest | Milliseconds |

Caching improves both responsiveness and scalability but introduces cache-invalidation complexity and stale-data risk. Asynchronous communication decouples producers from consumers and enables back-pressure but adds operational overhead (broker management, dead-letter handling, ordering concerns). The thread-delegate pattern preserves message-processing order across parallel threads but is complex to implement and debug. The supervisor-consumer pattern increases intra-service throughput but adds a supervisor abstraction that must be reasoned about under failure.

The key tension: scalability and performance are linked but **not the same**. Microservices can simultaneously earn 2-star performance (inter-service latency) and 5-star scalability (consistent response time under load) — these are orthogonal measurements.

## Heuristic

**Measure scalability as a correlation**: plot response time (or crash rate, or timeout count) against concurrent users/requests over time. A flat slope = scalable; an upward-curving slope = not scalable. A rising response time with flat user count is a performance problem, not a scalability problem.

**By tier:**

- **Small (homelab/local):** A monolith is almost always correct. Scaling complexity is waste; a single instance with a modest connection pool is sufficient. Add caching only if you profile and find a specific bottleneck.
- **Medium (POC/internal/small-audience):** A modular monolith or coarse-grained EDA is the ceiling. Microservices are premature; only introduce per-service scaling at real, measured bottlenecks. Track response-time-vs-users with a basic fitness function rather than by staring at dashboards.
- **Big (enterprise):** Distributed architectures (EDA, microservices, space-based) are justified when load growth is real and documented. Prefer microservices for gradual-growth scalability. Prefer space-based only when you need millisecond MTTS for true elasticity spikes (ticket sales, auction close, disaster claims). In every case, caching is the first dial to turn before adding service instances — it simultaneously improves responsiveness and reduces database connection pressure.

**MTTS is the elasticity proxy:** if a new instance takes minutes, the architecture cannot respond elastically to spikes. Target seconds (microservices) for gradual-growth systems; milliseconds (space-based) for spike-dominated systems.

## Agent-build note

An AI coding agent is the sole builder here, which means several practical shifts:

**Encode scalability assertions as fitness functions, not documentation.** Write a trend-detection script (e.g., a Bash or Python job runnable via `bash scripts/check-scalability-trend.sh`) that consumes stored request-duration and user/request-count metrics and alerts when the correlation slope exceeds a threshold. Gate this in CI or run it as a Claude Code hook on deploy. The agent will not remember "we noticed degradation at 500 users last sprint" — the fitness function preserves that institutional memory.

**Capture the five measurable signals as structured data:** average response time, max response time, timeout count, crash count, and (optionally) DB connection saturation. Emit these from application code to a local log or queue that the agent can query with a single grep or jq command. Greppable structured logs (`level=warn event=timeout service=quoting users=523`) are far more agent-navigable than prose dashboards.

**Prefer caching as the first scaling lever** — it is a local, bounded change (add a cache layer to one service, update one call site) that the agent can verify with a deterministic integration test. Spinning up a new architecture style (microservices → space-based) is a high-blast-radius refactor requiring many file changes across service boundaries; the agent should only attempt this with clear seams, schema contracts, and a passing test suite as a safety net.

**Document the MTTS target in `CLAUDE.md`** alongside the scalability requirement so the agent can retrieve it in future sessions without re-deriving it. Example: `# Scalability: target MTTS < 3s; elasticity not required; 600ms p95 response time up to 1000 concurrent users.` This is agent context, not human convention.

**Avoid space-based architecture for agent-built systems unless the elasticity case is overwhelming.** The in-memory data grid, data pump, and eventual-consistency semantics span multiple components with subtle failure modes that are hard to validate with fast deterministic tests — exactly the class of sprawling distributed reasoning the agent is weakest at.
