# The Fallacies of Distributed Computing

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle

Distributed systems carry eleven known false assumptions (fallacies) that cause silent failures, budget overruns, and unmaintainable codebases: the original eight from Peter Deutsch (network reliability, zero latency, infinite bandwidth, network security, static topology, single administrator, zero transport cost, homogeneous network) plus three more recent additions (versioning is simple, compensating updates always work, observability is optional). Every one of these assumptions is still false today, and every one punishes architects who treat it as true.

## When to apply

Reach for this card the moment a system crosses a process boundary — any remote HTTP call, message queue, async event, or shared-library contract between independently deployable units. Specifically: when adding a new service endpoint, when changing a contract or payload shape that has existing consumers, when a service behaves unexpectedly under load, when a latency or bandwidth budget has never been measured, or when a post-incident review can't answer "what was the system actually doing?"

## Example

A microservices trading platform posts buy orders to a stock service. Two consumers send the same endpoint but use different stock identifiers: consumer A sends a CUSIP, consumer B sends a SEDOL (Stock Exchange Daily Official List code). A contract change swapping CUSIP for SEDOL silently breaks consumer A. The fix — versioning via a vendor MIME type in the `Accept` header — looks easy until the service must branch on `if version == 1 … if version == 2 … if version == 3 …` with no defined deprecation horizon. Meanwhile, the endpoint has never measured its p95 latency or bandwidth utilization, so when inter-service fan-out across dozens of calls saturates the network, there is no data to distinguish a latency spike from a contract failure from a topology change. All three fallacies — zero latency, simple versioning, optional observability — compound in a single incident.

## Trade-off

Addressing the fallacies costs real money and complexity up front: securing every endpoint adds authentication/authorization overhead; measuring and publishing observability signals requires instrumentation effort and storage; maintaining multiple contract versions multiplies branching logic and increases cognitive load per service. The alternative — ignoring the fallacies — defers that cost until a production incident, at which point the blast radius is larger and the root cause is invisible. Transport cost (fallacy 7) is literal: hardware, licensing, and network infrastructure budgets grow as inter-service traffic grows, and this is not recoverable by refactoring call patterns alone. The fundamental tension is: distributed systems let you scale and deploy independently, but they convert what were in-process, free assumptions into paid, explicit contracts at every boundary.

## Heuristic

**Small (homelab/local):** Treat the fallacies as a checklist before adding any remote call. You will hit latency and reliability first. Skip multi-version contract management — use a single consumer and coordinate changes in lockstep. Basic logging is sufficient observability.

**Medium (POC/internal/small-audience):** Measure actual p50/p95 latency and document it in CLAUDE.md or an ADR before committing to a service decomposition. Secure endpoints at least with network-level controls. Use header-based contract versioning if you have more than one consumer, but set a hard deprecation limit (e.g., support N and N-1 only). Instrument error rates and response times; skip custom analytics pipelines.

**Big (enterprise):** All eleven fallacies are load-bearing architecture concerns. Observability is non-negotiable: instrument for metrics (request rates, error rates, latency percentiles), capture/monitor via a pipeline (e.g., Kafka → analytics layer), and derive actionable metrics (SLA attainment, trend direction). Version contracts explicitly at the schema level with vendor MIME types, enforce a formal deprecation and communication process across teams, and audit version dependency graphs. Budget for topology and transport costs explicitly — do not treat network infrastructure as free.

## Agent-build note

An AI coding agent is acutely exposed to all eleven fallacies. The agent has no persistent memory of what latency was measured last session, what versions are live, or whether observability was wired up — so every protection must be enforced mechanically, not by convention:

- **Latency and bandwidth:** Add a fitness-function CI gate (a Bash-run load test with `k6` or `wrk`) that fails the build if p95 latency exceeds a threshold. Store the measured baselines in `CLAUDE.md` so the agent can read them at session start.
- **Versioning:** Keep a `contracts/` directory with versioned JSON Schema files. A pre-commit hook (configured in `.claude/settings.json`) runs schema validation on every change; the agent cannot accidentally break a consumer silently. Name files `contract-v1.json`, `contract-v2.json` — greppable, not magic.
- **Observability:** Wire structured logging and a metrics endpoint (e.g., `/metrics` with Prometheus format) at service scaffold time, not after. The agent can run `curl /metrics` as a Bash-based smoke test after any deploy. Without this, the agent has no way to answer "what happened?" when debugging across sessions.
- **Security:** Encode authentication requirements in OpenAPI specs or middleware that the agent reads and regenerates from; a lint gate that flags any new endpoint missing an auth annotation prevents fallacy 4 regressions.
- **ADRs:** Record which fallacies were explicitly addressed (and which were consciously deferred) in an ADR in `docs/adr/`. The agent recovers intent by reading the repo — these notes are agent context, not just team documentation.
