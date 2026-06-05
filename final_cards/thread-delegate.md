# Thread Delegate Pattern

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle

The thread delegate pattern achieves high-concurrency, high-throughput message processing while preserving processing order — not globally across all messages, but within a specific context (e.g., brokerage account ID, customer ID, order ID). A single event dispatcher routes each incoming message to a thread delegate based on an allocation map, ensuring all messages belonging to the same context flow to the same thread's internal queue, serializing that context while running all other contexts fully in parallel.

## When to apply

Reach for this pattern when you have a high-volume message stream where: (a) some subset of messages must be processed in strict order relative to one another (place → cancel → rebook; sell-to-fund → buy), but (b) messages from different contexts are independent and can safely run in parallel, and (c) a single serial consumer is too slow but competing consumers (consumer groups) break ordering. The canonical trigger is a FIFO queue whose throughput is bottlenecked by single-threading yet whose message semantics prevent naive multi-consumer fan-out.

## Example

A trading platform receives thousands of mixed trades per second on a single topic. Brokerage account B134 has a SELL IBM followed by a BUY Apple — the sell must complete first to fund the buy or the account is corrupted. Account T12 has a SELL Google, BUY AT&T, CANCEL AT&T sequence that must also run in order. But B134's messages are entirely independent of T12's. The event dispatcher holds an allocation map (a simple hash map: context → thread + count). When SELL IBM for B134 arrives and no thread is working B134, the dispatcher picks the least-used thread and records `B134 → thread-3 (count=1)`. When BUY Apple for B134 arrives moments later, it sees thread-3 is already working B134 and enqueues it on thread-3's internal FIFO queue instead of routing it to a competing consumer. Thread-3 processes them in arrival order, calling back to the dispatcher on each completion to decrement the count. When the count reaches zero, B134 is cleared from the map and that thread becomes eligible for any new context. To scale further, shard contexts by key prefix (symbols A–M → dispatcher pool 1, N–Z → pool 2), or stripe on any leading character to fan out to 26+ dispatcher pools, each managing their own allocation map independently.

## Trade-off

**Advantages:** preserves per-context message order under arbitrarily high parallelism; eliminates the false choice between ordering and throughput; scales horizontally via striping/sharding without changing the core pattern; works without a global ordering guarantee at the queue level.

**Costs and failure modes:**

- **Complexity:** the allocation map, callback protocol, and per-thread internal queue add significant implementation surface. Error handling becomes particularly difficult — if thread-3 fails mid-context, all queued messages for B134 are orphaned; the dispatcher must detect the callback never arrived, decide whether to replay or dead-letter, and unblock subsequent messages for that context.
- **Thread saturation:** if one context produces a burst of messages that outpaces a single thread, that thread's queue grows unbounded. A slow context (e.g., a brokerage account with a long-running trade correction) can starve throughput for that thread indefinitely. This mirrors the same saturation risk as the supervisor-consumer pattern.
- **Order vs. throughput is not always the right trade:** if strict ordering is not actually required, competing consumers with idempotency and a sequence number is usually simpler and more fault-tolerant. Use the thread delegate pattern only when ordering is a hard constraint that cannot be relaxed.
- **Increased cost:** more threads, more queues, more coordination overhead — this is a "heavy" pattern; lighter alternatives (single consumer, partitioned topics by context key) should be ruled out first.

## Heuristic

The key question before adopting this pattern: "Can I push context-based ordering into the queue/topic layer instead?" Kafka partition-by-key or a partitioned topic already delivers all messages for the same key to the same consumer in order — if that primitive is available, use it and skip this pattern entirely.

**Small (homelab/local):** never use the full pattern; a single consumer or Kafka partition-by-key handles it; the allocation-map machinery is over-engineering.

**Medium (POC/internal, fixed-scale service):** only if the queue layer cannot be partitioned by context key AND ordering is a hard business requirement. Implement with an upper bound on thread count (e.g., 8–16 threads) and a simple in-memory queue per thread. Invest in the callback/error-handling protocol before adding features.

**Big (enterprise, high-throughput, multi-context streams):** justified when you genuinely need thousands of parallel contexts with ordering guarantees and the queue layer is not partitionable (e.g., a single shared topic from a legacy system). Add striping across dispatcher pools to scale horizontally. Gate thread-saturation risk with a queue-depth monitor per thread. The pattern is also a valid building block in reactive architecture (responsiveness + resiliency under load growth) without human operator intervention.

## Agent-build note

This pattern is particularly challenging for an AI coding agent because the coordination logic — allocation map updates, callback handling, error recovery, per-thread FIFO queues — spans multiple files and requires precise sequencing. A single misplaced decrement or missing null-check in the allocation map can cause silent ordering violations that only appear under concurrent load. Recommended guardrails:

1. **CLAUDE.md entry:** Record the chosen context key (e.g., `brokerage_account_id`), the thread count ceiling, and whether striping is in use. The agent loses this between sessions; making it explicit in CLAUDE.md lets it grep for `allocation_map_context` to reconstruct intent without reading all the threading code.

2. **Typed allocation map:** Define the allocation map entry as a typed struct/dataclass (`ContextEntry { thread_id, queue_depth, context_key }`) rather than a plain map of primitives. This makes the agent's grep pass on `ContextEntry` surface every site where the map is read or written — invisible to grep if it's `Map<String, int[]>`.

3. **Deterministic unit tests for ordering:** Write tests that dispatch a synthetic sequence of conflicting-context messages and assert the processing order via a recorded output list. These tests must be fast and deterministic (no sleep, no real threads if possible — use a fake executor). Wire them as a CI gate. The agent can run `./scripts/test_ordering.sh` after any change to dispatcher logic to catch ordering regressions immediately.

4. **Callback completeness gate:** Add a lint rule or static analysis check asserting that every code path through the thread delegate calls the dispatcher callback exactly once (including error paths). Missed callbacks silently leak context entries in the allocation map, causing threads to appear busy indefinitely. The agent cannot reason about this across sessions without an enforced gate.

5. **Blast radius containment:** Keep the dispatcher, allocation map, and each thread delegate in a single bounded module (one package/directory) with a narrow public interface. This limits how many files the agent must read to understand or modify the pattern — consistent with the locality principle for finite-context-window agents.
