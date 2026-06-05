# The Ambulance Pattern

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle

When messages of different urgency share the same queue, high-priority messages must have a guaranteed fast lane — not just a higher numeric priority header — otherwise they starve normal traffic or get starved themselves. Use a separate priority queue channel, optionally backed by a dedicated consumer instance, rather than relying on message-priority flags inside a single queue.

## When to apply

Apply when a messaging pipeline carries at least two distinct urgency classes (e.g., fraud alerts vs. routine transactions, SLA-bound requests vs. background jobs, incident notifications vs. telemetry) and you observe — or can predict — that high-priority messages are delayed or that normal messages are being starved. The trigger is heterogeneous urgency on a shared channel.

## Example

A payment system routes both real-time authorization requests and end-of-day reconciliation jobs through one queue to a processor service. Under load, reconciliation jobs fill the queue and authorizations miss their 2-second SLA. Applying the ambulance pattern, the router splits traffic: authorization requests go to a `payments.priority` queue; reconciliation jobs go to `payments.standard`. A dedicated processor instance listens exclusively to `payments.priority` and remains idle between bursts — that idle cost is the explicit price paid for latency isolation. Both queues drain concurrently and neither class blocks the other.

## Trade-off

**Message-priority headers (the naive approach):** Simple to implement, but catastrophic under sustained high-priority load — priority messages perpetually jump the queue and can fully starve normal messages, causing timeouts on transactions waiting for replies.

**Separate priority queue (better):** Eliminates starvation in both directions; normal and priority traffic process in parallel. Cost: you now manage two queues, two routing rules, and must handle the case where consumers need to be re-pointed at either queue (ideally at runtime via configuration, not redeployment).

**Priority queue + dedicated instance (best for isolation):** Adds a consumer instance exclusively serving the priority channel. Eliminates head-of-line blocking even if the shared consumer is saturated. Cost: a normally-idle instance; increased operational surface; scaling decisions must be made per channel independently.

## Heuristic

**Small (homelab/local):** Skip it. Single-queue simplicity is fine; urgency differences are negligible at low volume.

**Medium (POC/internal/small-audience):** Use two queues routed by urgency class. No dedicated instance needed — one consumer can poll both queues with priority ordering, or two lightweight consumer threads can each drain one queue.

**Big (enterprise):** Use separate queues AND dedicated consumer instances per urgency tier. Configure which queue each instance listens to at runtime (environment/config, not code). Plan independent scaling policies per tier. Gate on SLA metrics per channel in CI/CD (e.g., p99 latency fitness function per queue).

## Agent-build note

An agent's queue-routing logic must be greppable and explicit — never hidden in broker-side configuration that lives outside the repo. Name queues with a consistent, searchable suffix convention (e.g., `*.priority`, `*.standard`) and enforce the convention via a lint rule or schema validation step in CI so the agent cannot accidentally route a high-urgency message to the wrong channel across sessions. Store the mapping of message type → queue tier in one canonical file (e.g., `queue-routing.ts` or a config schema) so a subagent reading that single file can reason about all routing without scanning the full codebase. If idle consumer instances are a cost concern, add a CLAUDE.md note that priority instances intentionally idle — otherwise the agent may "optimize" them away during a cleanup pass. A Bash fitness gate asserting p99 latency per queue against SLA thresholds makes the contract machine-enforceable rather than convention-only.
