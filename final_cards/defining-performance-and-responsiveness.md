# Defining Performance and Responsiveness

**Theme:** Architecture Characteristics
**Tier:** All tiers

## Principle

Performance and responsiveness are distinct, separately addressable architecture characteristics (measurable system qualities). Performance is the time required to actually process a request; responsiveness is the time until the client receives any feedback that processing has begun. You can dramatically improve responsiveness without touching performance at all, simply by switching from synchronous to asynchronous communication.

## When to apply

Reach for this distinction whenever a user-facing operation feels slow and the instinct is to "make the service faster." Ask first: is the complaint about end-to-end processing time (performance) or about how long the UI blocks waiting for a response (responsiveness)? The fix is different in each case, and conflating them leads to wasted optimization work.

## Example

A comment-posting endpoint calls a synchronous comment service that does profanity checking, context analysis, and grammar parsing — taking 3,000 ms. The round trip (50 ms network + 3,000 ms processing + 50 ms response) totals 3,100 ms. Switching to an async queue reduces the client wait to 25 ms — a 124x improvement in responsiveness — while the comment service still takes 3,000 ms; performance is unchanged. To then improve performance, apply caching and parallelize the checking engines to bring processing time down to ~800 ms. These are two separate architectural levers pulled in sequence, not simultaneously.

## Trade-off

Async communication improves responsiveness but introduces eventual consistency: the client receives acknowledgment before the operation completes, so it cannot immediately display or depend on the result. Systems must handle the gap (polling, push notifications, compensating updates on failure). The architecture also shifts from simple request/reply error propagation to out-of-band error handling. Space-based architecture (tuple space — multiple parallel processors sharing in-memory data) maximizes both characteristics but at high operational complexity and cost; it is the right end of the spectrum only when nanosecond-range data access is genuinely required.

## Heuristic

**All tiers:** Always separate "how fast does it process?" from "how fast does the client unblock?" before choosing a remedy.

**Small (homelab/local):** Async queuing is usually overkill; start with synchronous calls and optimize the slow path directly (caching, parallelism). Responsiveness problems at this scale are almost always processing bottlenecks.

**Medium (POC/internal/small-audience):** Introduce async communication at boundaries where processing genuinely exceeds acceptable UI block time (rule of thumb: >500 ms). Use threshold-based fitness functions in CI to catch regressions — fail the build when average response time in a domain context exceeds a set limit.

**Big (enterprise):** Apply trend-based fitness functions continuously in production, not just threshold alerts. A rising average response time over weeks signals system degradation before any single request crosses a threshold. Consider space-based architecture only where in-memory data access is a hard requirement; its complexity cost is real.

## Agent-build note

The central failure mode for an agent on this topic: when given a "this feels slow" complaint, the agent will default to optimizing processing (caching, parallelism) without first asking which characteristic is actually broken. Force the distinction explicitly — in `CLAUDE.md`, annotate each performance-critical endpoint with both its processing-time budget (performance) and its max-client-block budget (responsiveness), e.g. `# POST /comments: processing ≤800ms, client-block ≤50ms`. When the agent sees a slowness bug, it reads these annotations and determines which budget is violated before choosing a fix; a client-block violation calls for an async refactor, not a processing optimization.

For automated enforcement, wire Bash CI gates that query your APM/tracing store and exit non-zero when either budget is exceeded. Store budgets in a checked-in `perf-budgets.json` so the agent can read and update them explicitly rather than relying on invisible dashboard settings. In production, prefer trend-based fitness functions (alert when average response time rises monotonically over weeks) over threshold-only alerts, which generate false positives during transient load spikes.
