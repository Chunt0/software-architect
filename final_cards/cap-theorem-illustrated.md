# CAP Theorem Illustrated

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle

CAP theorem (Brewer's Theorem) states that a distributed system can guarantee at most two of: Consistency, Availability, and Partition Tolerance. Because network failures are a certainty — not an exception — partition tolerance is non-negotiable in any real distributed system, reducing the real choice to CP or AP: strong consistency or continued availability under a partition.

## When to apply

Apply this when designing any service that owns shared state and is accessed across a network boundary: choosing a data store for a distributed service, deciding how to handle database replication lag, or figuring out whether a service should return stale data or an error when its primary data source is unreachable. The trigger is any question of the form "what should my service return when it can't confirm the latest state?"

## Example

An inventory service runs on two nodes (Node 1 and Node 2) with bidirectional database replication keeping them in sync. Under AP, a network partition between nodes does not interrupt client requests — both nodes keep serving reads and writes — but a client hitting Node 2 may receive a stale inventory count (e.g., an item showing as in-stock after it was sold via Node 1). Under CP, the same partition causes every query to return an error, guaranteeing that no stale count is ever served. A third CP topology places the actual data only on Node 1; Node 2 errors under partition but Node 1 continues serving correctly — achieving CP with partial operational continuity, while still failing the formal availability definition (errors are not "always return data").

## Trade-off

**AP:** Clients always get a response, but the response may reflect outdated state. Acceptable for read-heavy, eventually-consistent domains (product catalog, recommendation scores, shopping cart) where a brief inconsistency causes minor friction. Unacceptable where stale data causes financial loss, double-booking, or regulatory violation (inventory in flash sales, payment ledgers, seat reservations).

**CP:** Data integrity is guaranteed, but any network hiccup surfaces as an error to callers. Requires the calling service to handle errors gracefully (retries, circuit breakers, UX fallback). Even bidirectional replication introduces small replication lag, so the single-authoritative-node topology is the only way to achieve true consistency — at the cost of turning one node into a potential bottleneck and single point of failure if not addressed separately.

## Heuristic

**Small (homelab/local):** The network is mostly reliable and you control it; lean AP for simplicity. A single authoritative node with async replicas is enough for most use cases — just document the stale-read window.

**Medium (POC/internal/small-audience):** Identify per-aggregate whether the domain tolerates staleness. Default AP; flip to CP only for data that, if stale, would cause a hard failure (payment state, access control, unique resource allocation). Never mix CP and AP guarantees inside the same service boundary.

**Big (enterprise):** CAP choices must be explicit in service contracts and ADRs. Enforce them via data-store selection (CP stores: etcd, Zookeeper, Spanner; AP stores: Cassandra, DynamoDB in eventual mode). Partition-tolerance failure modes must be covered by chaos-engineering fitness gates before promotion to production.

## Agent-build note

An AI agent making fast, sweeping changes is especially likely to silently break a CAP invariant — e.g., adding a caching layer in front of a CP service converts it to AP without the change being visible in the service's own code. Guard against this by encoding the CP/AP decision in `CLAUDE.md` with a searchable marker (e.g., `# CAP: CP — no stale reads`) directly adjacent to data-access modules, so any future agent session reading that module sees the constraint immediately. Add a CI fitness gate (a Bash-run test or schema assertion) that detects the presence of any caching or async-write decorator on a service tagged CP, and fails the pipeline if found. Because the agent navigates by grep, keep data-store configuration and the CAP annotation in the same file rather than a separate architecture doc — invisible conventions don't survive session boundaries.
