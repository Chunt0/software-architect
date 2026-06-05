# Space-Based Architecture

**Theme:** Architecture Styles
**Tier:** All tiers

## Principle
Space-based architecture (named after the computer-science concept of tuple space — multiple parallel processors sharing memory) eliminates the database from the transactional path entirely: all processing units read and write exclusively to an in-memory data grid (replicated cache), while a background data writer asynchronously persists changes to a database. This decoupling of compute from storage is the mechanism that enables extreme elasticity and high-performance throughput.

## When to apply
Reach for space-based architecture when the system must handle massive, unpredictable concurrency spikes — e.g. jumping from 20 to 200,000 simultaneous users within milliseconds — or when throughput requirements exceed what any reasonable number of database connections can sustain. The defining signal is: "the database is the bottleneck and no amount of connection pooling or read replicas fixes it." Secondary signal: sustained high-performance reads/writes where nanosecond-grade latency matters and disk I/O is unacceptable.

## Example
An online concert ticketing platform faces a flash-sale scenario where 1 million users hit "buy" in the same second. In a conventional layered or service-based architecture, the database collapses under connection exhaustion. With space-based architecture, each processing unit (ticket service) works against its own replicated in-memory cache (e.g. Hazelcast, Apache Ignite, GemFire, or Infinispan). A write — say, reserving a seat — updates the local cache, replicates to peer processing unit instances in 0.1–0.01 seconds, and asynchronously queues the change to a data writer that persists to the database when capacity allows. The deployment manager spins up new processing units on demand because they hold no database connections and start fast. The user sees nanosecond-grade data access; the database catches up under eventual consistency.

## Trade-off
What you give up: strong data consistency (everything is eventually consistent — the database lags behind the in-memory state), agility (highest technical complexity of all architecture styles; initial implementation routinely overruns time and budget), and the ability to store very large datasets in memory (storing 10+ TB in a replicated in-memory grid is impractical). Cold starts require a data reader to warm each cache from the database before the cache is unlocked and replicated. If high data synchronization or strict transactional consistency is a requirement, this style disqualifies itself. Cost is high: the replicated caching infrastructure, virtualized middleware (deployment manager, messaging/queuing layer), and the eventual-consistency handling all add substantial operational complexity. This is among the most involved of all architecture styles for a reason.

## Heuristic
**Small (homelab/local):** Never. The infrastructure overhead and complexity are unjustifiable; a simple database or even an in-process cache is sufficient.

**Medium (POC/internal/small-audience):** Only if the core business case is demonstrably elasticity or extreme throughput — and only if the team (or agent) can afford significant implementation time. Do not start here to "leave room to scale"; start simpler and migrate.

**Big (enterprise/high-traffic):** Yes, when peak concurrency dwarfs sustainable database connection counts, or when sub-millisecond data-access latency is a hard requirement. Invest in the deployment manager and replication infrastructure before launch; bolt-on elasticity fails at this scale.

## Agent-build note
Space-based architecture is among the hardest styles for an agent-built system to own solo. Several concrete concerns:

1. **Context-window locality breaks down.** The architecture is inherently distributed across processing units, a data grid, messaging queues, data writers, and a database — a change touching one layer can silently violate another. Prefer explicit seams: encode replication configuration, cache-name contracts, and async queue topic names as typed constants or schema files (e.g. Zod/Pydantic schemas, Avro/Protobuf) so the agent can grep them rather than reason about invisible runtime state.

2. **Eventual consistency is easy to break silently.** Write fitness gates (runnable via `Bash` in CI) that verify: (a) all processing units share the same cache schema version, (b) every data writer has a corresponding dead-letter handler, and (c) cache warm-up completes within a timeout on cold start. Gate these in CLAUDE.md as mandatory pre-merge checks.

3. **CLAUDE.md is critical here.** Document the tuple-space topology, the names of all cache regions, the fire-and-forget queue contracts, and the cold-start bootstrap sequence in CLAUDE.md. Between sessions the agent will rediscover intent from the repo, and space-based systems have too much invisible runtime behavior to leave undocumented.

4. **Blast radius.** The deployment manager spinning up/tearing down processing units is a wide-surface operation. Encode scaling policies as declarative config (not imperative code) so the agent can inspect and update them in one file without reasoning across the full middleware stack.

5. **Subagent fan-out fits the data-writer pattern.** If building an agent-native system that needs background async persistence, the fire-and-forget data-writer role maps naturally to a Claude Code subagent or MCP tool invoked via a hook — keeping the hot path (processing unit) free of I/O latency.
