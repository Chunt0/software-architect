# Caching Topologies & Selection

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle

Caching topology is not a configuration detail — it is a first-class architectural decision that determines the system's position on the CAP theorem triangle. The four topologies (in-memory single-node, distributed/client-server, replicated/in-process, and near-cache hybrid) differ fundamentally in performance, consistency, fault tolerance, and memory cost, and those differences map directly to the trade-offs you accept at design time.

## When to apply

Reach for this card whenever you add caching to a service that runs multiple instances, lives behind a load balancer, or can auto-scale. Also revisit it when: (a) you observe stale reads in a replicated cache under high write load, (b) a distributed cache node outage causes cascading failures, (c) auto-scaling is inflating memory costs because each new instance carries a full in-memory replica, or (d) cache eviction policy is being debated without a clear data-size budget.

## Example

An order-placement service keeps product inventory counts in cache for fast availability checks. If deployed with three instances using replicated caching (Hazelcast/Ignite/Gemfire/Coherence — the four products that support true in-process replication), two concurrent writes arriving at different instances can produce a data collision: Instance 1 decrements 500→490 and starts replicating; Instance 2 simultaneously decrements 500→495 and starts replicating. After both replications complete, the cache settles at 495 — 15 units were sold but only 5 were deducted. The fix: designate one service as the sole write owner of that cache key (streaming deltas through Kafka/queue to an inventory-adjustment service), making all other instances read-only replicas. This eliminates collisions at the cost of added replication latency. The collision rate can be estimated as: `(instances × update_rate²) / (cache_size_rows × replication_latency)`. Five instances, 200 updates/sec, 50,000 rows, 100 ms replication latency → ~1,440 collisions/hour (0.2%) — marginal. The same setup at 400 updates/sec → 1.6 collisions/second — a real problem.

## Trade-off

**In-memory single-node:** maximum speed (microsecond reads, no network hop); zero sharing — multiple instances diverge immediately. Only safe for single-instance deployments.

**Distributed (client-server, e.g. Redis cluster):** consistent data because it lives in one place; but every cache read crosses a network hop (adds latency vs. in-memory); the cache server is a single point of failure — clustering solves availability but reintroduces eventual consistency per CAP theorem (cluster sync itself has replication lag). Fault tolerance is relatively low when unclustered.

**Replicated (in-process):** microsecond reads with no external hop; high fault tolerance (no central server to lose); but replication is eventually consistent, memory cost scales with every new instance, high update rates produce data collisions (stale reads that never self-correct), and cache size above ~100 MB becomes prohibitive under auto-scaling.

**Near-cache hybrid:** best throughput for large datasets (LRU/LFU front cache + full backing cache); front caches on each instance are not synchronized with each other, so response time is inconsistent across instances — one instance might answer from local memory in microseconds while another incurs a full backing-cache round-trip. This makes near-cache a poor fit wherever consistent response time matters more than raw throughput.

CAP theorem summary: replicated → AP (available, partition-tolerant, eventually consistent). Distributed single-node → CP (consistent, partition-tolerant, reduced availability). Clustered distributed → AP again. You cannot have both C and A under partition.

## Heuristic

**Performance vs. consistency first:** choose replicated if microsecond latency and fault tolerance are paramount AND update rate is low AND cache fits in memory per instance (<100 MB). Choose distributed if data consistency or high update rates matter more than raw read speed.

**By data type:** reference/static data (product catalog, config lookups) → replicated. High-churn transactional data (inventory counts, session state, live pricing) → distributed.

**By update rate:** if `update_rate_per_sec × replication_latency_ms > cache_row_count`, you will have collisions in replicated mode — switch to distributed or adopt the single-owner-write pattern.

**Small (homelab/single-instance):** in-memory single-node is sufficient; replicated adds complexity with no benefit.

**Medium (POC/internal, fixed small replica count):** replicated caching is a good default for static-ish reference data; use distributed as soon as data is transactional or cache exceeds ~100 MB.

**Big (enterprise/auto-scaling microservices):** default to distributed for transactional data; use replicated only for small, low-update reference datasets with a hard cap on auto-scale max-instances to control memory cost; enforce the single-owner-write pattern with a fitness gate (collision-rate calculation in CI) before enabling replicated caching for any dataset whose update rate exceeds a threshold.

Near-cache hybrid: avoid in microservices at all tiers due to inconsistent per-instance response time; use only for UI tiers with large read-heavy datasets where occasional latency variance is acceptable.

## Agent-build note

An AI coding agent should encode topology selection as a checked constraint, not a convention. Recommended approach:

1. **CLAUDE.md entry:** Record the chosen topology per service alongside the three deciding factors (cache size budget, update rate estimate, consistency requirement). The agent loses this context between sessions; making it a committed file means it is always recoverable by reading the repo.

2. **Collision-rate fitness gate:** Add a Bash-runnable script (e.g. `scripts/check_cache_collisions.sh`) that reads topology config, expected update rate, instance limit, and cache size from the project config and exits non-zero if the projected collision rate exceeds a threshold. Wire it as a pre-deploy CI gate. The agent can run this after any change to scaling limits or cache configuration to catch regressions automatically.

3. **Schema-enforced topology config:** Define cache topology in a typed config schema (JSON Schema, Pydantic model, Zod) with an enum field for topology (`single|distributed|replicated|near_cache`) and required companion fields (`max_cache_mb`, `max_instances`, `update_rate_estimate`). The agent can grep for `topology:` to locate all cache definitions without reading implementation files.

4. **Greppability:** Use consistent naming — `CacheTopology.REPLICATED`, `CacheTopology.DISTRIBUTED` — rather than boolean flags or implicit defaults. The agent can audit all cache usages in a single grep pass.

5. **Single-owner-write pattern enforcement:** If replicated topology is chosen for mutable data, add a lint rule or test asserting that only one designated service class calls `cache.put()` for each named cache. This prevents the data-collision pattern from silently re-emerging as the agent adds features.
