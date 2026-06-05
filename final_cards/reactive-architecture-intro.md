# Reactive Architecture: Introduction

**Theme:** Architecture Styles
**Tier:** All tiers

## Principle
Reactive architecture is a system-design discipline — distinct from reactive programming (a coding style) — that pursues responsiveness, resilience, and elasticity simultaneously, with asynchronous messaging as the binding force. Achieving any one of the three properties in isolation is straightforward; the hard problem is satisfying all three at once without one undermining the others.

## When to apply
Reach for reactive architecture when a system must remain fast under normal load, stay available through failures, and scale capacity up or down with changing demand — and when violating any of those three simultaneously is unacceptable. Concrete triggers: an SLO requires consistent response times even during upstream failures; throughput varies by an order of magnitude; errors in one subsystem must not cascade to the whole system.

## Example
An AI-agent-built order-processing system receives bursts of traffic during sale events (elasticity), must survive payment-service brownouts without dropping orders (resilience), and must maintain sub-second acknowledgment times throughout (responsiveness). Tying these together with asynchronous messaging — rather than synchronous HTTP chains — means the order intake channel remains responsive even when downstream workers are scaling out. The consumer supervisor pattern can then expand and contract worker pools automatically; the workflow event pattern handles transactional errors in those async flows; and the producer control flow pattern (back-pressure) lets overwhelmed downstream stages signal upstream producers to slow down rather than crash.

## Trade-off
Gaining all three properties together requires committing fully to asynchronous, message-driven communication, which eliminates simple synchronous request-response as the default interaction model. This increases operational complexity: message brokers become critical infrastructure, ordering and delivery guarantees must be designed explicitly, and debugging distributed async flows is harder than tracing a synchronous call stack. Reactive programming frameworks (RxJava, Akka, reactive extensions) can reduce implementation effort but add their own learning curve and dependency weight.

## Heuristic
**Small (homelab/local):** Don't reach for reactive patterns — a single synchronous service handles the load and the operational overhead is not justified.
**Medium (POC/internal/small-audience):** Introduce asynchronous messaging only at the one or two real bottleneck boundaries (e.g., intake → processing queue); don't build out the full pattern hierarchy until load and failure profiles are observed.
**Big (enterprise):** Apply the full reactive pattern stack (channel monitoring → consumer supervisor → workflow event → producer control flow → threshold adjust → thread delegate) at service boundaries where responsiveness, elasticity, and resilience must be maintained together. Back-pressure and self-healing behavior are non-negotiable at this tier.

## Agent-build note
A reactive system relies on many small, independently acting components (producers, consumers, supervisors) — this maps well to an agent's ability to reason about bounded modules one at a time. Encode the topology explicitly: name channels, queues, and supervisor relationships consistently so they are grep-discoverable (e.g., a prefix convention like `ORDER_INTAKE_CHANNEL`). Because the agent forgets session context, push the reactive invariants into enforced gates: a CI fitness function that fails if any new synchronous call crosses a service boundary that is designated async-only (detectable via static analysis or a module-coupling check run with Bash). Document the reactive pattern assignments (which component plays consumer supervisor, which enforces back-pressure) in CLAUDE.md so the agent can re-orient without re-reading the whole codebase. The self-healing and self-configuring behaviors the patterns enable (automatic pool expansion, back-pressure, error correction) reduce the need for the agent to be paged for operational adjustments — design those control loops to operate without agent intervention.
