# CQRS and Microservices

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle

Command Query Responsibility Segregation (CQRS) solves the read/write optimization deadlock by splitting a single service into two independently deployable units — one optimized purely for writes (commands), one for reads (queries) — each with its own model and data store. In a microservices context this maps naturally: each split unit is itself a microservice with a single purpose and its own data, eliminating the index-tuning compromise that plagues shared databases.

## When to apply

Reach for CQRS when a service's read and write loads are dramatically asymmetric (for example, 300,000 reads/day vs 3,000 writes/day), when adding indexes to speed reads measurably degrades write throughput (or vice versa), or when the query model (aggregated/presentational data) is structurally incompatible with the command model (normalized entities). The pattern becomes especially compelling once you are already running microservices and have already accepted the operational overhead of multiple deployments.

## Example

A customer-demographics service holds name, address, billing, shipping, and payment data. Tuning the shared database for fast customer-lookup queries (heavy indexing) causes update operations to time out; removing indexes to fix writes slows the search screens. Splitting into a `customer-demographics-query-service` and a `customer-demographics-update-service` lets each database be tuned independently. The update service exposes an in-memory distributed cache (Apache Ignite, Hazelcast, Coherence, or a simple replicated map); on every write the cache syncs to the query service, which has no database of its own — only the cache replica. Both services now scale independently: the query service can be replicated to dozens of instances to handle the read surge without touching the write path.

## Trade-off

The core cost is data synchronization complexity and eventual consistency: the read store is never guaranteed to reflect the most recent write immediately. Traditional CQRS attempts to sync two separate databases directly — this is usually too slow and error prone. The distributed-cache approach (messaging or cache replication) solves the latency problem but adds infrastructure (a cache tier, replication topology, failure handling). You also double your service count and operational surface for every entity that gets split. The pattern is overkill when read and write volumes are similar or when latency tolerance for stale reads is very low (financial ledgers, inventory reservations).

## Heuristic

**Small (homelab/local):** Never split. A single service with a query object layer on top of shared persistence is enough; operational overhead far outweighs benefit.

**Medium (POC/internal/small audience):** Apply only if read/write asymmetry is already measurable and causing real latency problems. Use a single in-process cache replica before reaching for separate deployments. One split is the maximum; avoid cascading CQRS across multiple services.

**Big (enterprise):** Apply at genuine service boundaries where volume ratios exceed roughly 10:1 reads-to-writes. Standardize on one distributed-cache technology (Hazelcast, Ignite, etc.) across services. Pair with event sourcing for auditability. Gate promotion to CQRS on a measured latency or throughput threshold, not on aesthetics.

## Agent-build note

The highest-risk point for an agent maintaining a CQRS split is silently breaking the cache-sync contract: a change to the write model's payload that the read model never hears about. Encode the contract as a typed schema (Avro, Protobuf, or a Zod/JSON Schema definition) and validate it in CI so the agent cannot ship a write-side change that orphans the query side — a prose note in CLAUDE.md will be ignored across sessions, but a failing schema diff check is not. Name services with the `*-query-service` / `*-update-service` suffix so the agent's grep and search reliably target the correct service without reading every file in the repo. Add a Bash-runnable fitness function that issues a write and then polls the query service until the update appears (or times out at the SLA threshold); this gives the agent a deterministic pass/fail signal for eventual-consistency behavior rather than requiring it to reason about replication timing by hand.
