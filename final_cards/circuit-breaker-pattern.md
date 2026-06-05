# Circuit Breaker Pattern

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle

When a remote service becomes unavailable or slow, a circuit breaker sits between the consumer and the service, immediately returning an error instead of forcing every caller to wait for a timeout. The breaker monitors health continuously and only allows traffic through again once the service recovers — detected via a half-open probe state.

## When to apply

Apply whenever a service consumer makes synchronous remote calls to another service and a timeout-based failure detection strategy would leave callers blocked for seconds (or requires arbitrary timeout tuning). The clearest trigger: you find yourself asking "what should the timeout value be?" and every answer is either too aggressive (false positives) or too conservative (10 000 ms per caller during an outage).

## Example

A trade-placement microservice averages 2 000 ms but has peaked at 5 000 ms under load. A naive doubled-max timeout fires at 10 000 ms — every client waits 10 seconds to learn the service is down. With a real-user-monitoring (RUM) circuit breaker tracking live transaction latency, the trend 2.1 → 1.6 → 1.8 → 2.4 → … → 4.8 → 5.2 seconds crosses three standard deviations from the mean and the breaker opens. Callers now receive an error in ~10 ms. The breaker enters a half-open state, allowing 1-in-10 requests through as probes; when a probe returns 1.7 s the breaker closes and normal traffic resumes.

## Trade-off

Speed of failure detection is gained at the cost of added infrastructure complexity and the risk of false opens that shed valid load. Synthetic-transaction monitors require every downstream system to recognize and ignore fake IDs — missed handling causes phantom records. RUM-based breakers use trend/standard-deviation analysis and have no fixed timeout, which makes behavior harder to predict in low-traffic scenarios where the statistical signal is weak. When a breaker opens, the caller must decide: fail fast, queue the request, or invoke a fallback — none of these is free. The half-open probe window means a briefly-recovered service must survive real traffic, not just a heartbeat ping.

## Heuristic

**Small (homelab/local):** Skip the pattern — a simple timeout and retry on a single local service adds complexity without benefit; in-process calls or a single dependency don't need it.

**Medium (POC/internal/small-audience):** Add a circuit breaker at real service boundaries where a downstream failure would cascade or block users. A library-level breaker (Resilience4j, Polly, Hystrix) with synthetic-transaction or simple RUM monitoring is sufficient; avoid bespoke implementations.

**Big (enterprise/microservices mesh):** Mandatory at every synchronous inter-service call. Use RUM-based circuit breakers with standard-deviation trend analysis. Pair with service mesh observability (open state, half-open probes, error rates) surfaced as fitness-function alerts. Tune the half-open probe ratio and standard-deviation threshold per operation, not globally.

## Agent-build note

An AI coding agent is prone to setting arbitrary timeout values and copy-pasting them inconsistently across service clients because it has no runtime memory of previous tuning decisions. Push the circuit-breaker configuration (threshold, probe ratio, trip criteria) into a single typed config file or environment schema that the agent can grep and update atomically — never scatter magic numbers across call sites. Record the timeout-derivation rationale (max-under-load × 2 or RUM + 3σ) in CLAUDE.md or an inline ADR so the agent recovers the intent on a future session without re-deriving it. Add a CI fitness-function gate (a Bash test or integration smoke test) that trips if any remote call site lacks a breaker wrapper — this converts a convention into an enforced invariant the agent cannot silently violate when generating new service clients.
