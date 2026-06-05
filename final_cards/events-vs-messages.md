# Events vs Messages

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle

Events advertise something that already happened (past tense: "order placed") and are broadcast to any interested consumers, while messages are commands or queries directed at a specific receiver ("apply payment"). These differ not just in semantics but in channel type, ownership of the channel, and ownership of the contract.

## When to apply

Reach for this distinction whenever you are wiring services together asynchronously and must decide: should the sender broadcast a fact and let consumers react, or should the sender direct a specific service to perform an action? The wrong choice creates hidden coupling — callers conforming to a contract they shouldn't own, or a choreography that's impossible to reason about when order matters.

## Example

In an order-processing pipeline, "order placed" is an event published to a topic; payment, inventory, and notification all subscribe independently and react in parallel. The event channel and its schema are owned and versioned by the order service. If instead the pipeline must guarantee payment happens before inventory adjustment, order placement sends a point-to-point message ("apply payment") to payment's queue. Payment owns that queue name and its contract; order placement must conform. Payment sends an async acknowledgment back on a separate queue, and order placement then sends the next message to inventory. This orchestration pattern (message-based) trades the loose coupling of choreography for explicit, auditable processing order.

## Trade-off

Events (choreography) maximize decoupling — producers don't know or care who reacts — but sacrifice visibility into processing order and make it hard to guarantee sequencing without re-engineering subscriptions. Messages (point-to-point, command/query) give explicit control and clear ownership of the contract on the receiver side, but introduce tighter coupling: the sender must know the target queue, conform to the receiver's schema, and manage acknowledgment channels. Mixing both in the same system is valid but adds cognitive overhead: every channel must be clearly labeled as an event topic or a command queue to avoid confusing the two models.

## Heuristic

**Small (homelab/local):** Use events (pub/sub) for everything unless you have a strict sequencing requirement; the overhead of managing separate command queues is rarely justified.

**Medium (POC/internal/small-audience):** Default to events. Switch to messages only at explicit service boundaries where processing order is a hard constraint or where a service needs a direct request-reply handshake.

**Big (enterprise):** Use events as the default broadcast mechanism for state changes across domains; use messages for intra-domain orchestration where sequence, auditability, and contract stability are owned by a specific team. Always make channel ownership explicit in service contracts and infrastructure-as-code.

Across all tiers: if you catch yourself writing an event in present imperative ("process payment"), rename it to a message and route it point-to-point. If you catch yourself writing a message that every service needs to consume, convert it to an event on a topic.

## Agent-build note

An agent navigates by grep and file reading, not tribal knowledge. Store channel ownership explicitly: annotate each queue or topic definition in code with a comment or schema metadata field marking it as `type: event | command` and `owner: <service>`. This lets the agent grep `type: command` to find all point-to-point channels when debugging sequencing issues. Place contract schemas (JSON Schema, Avro, Protobuf) in the owning service's directory — event schemas under the producer's tree, command schemas under the consumer's tree — so a single-file read tells the agent who owns what. Add a CI fitness gate that lints topic/queue names against a naming convention (`*.events` vs `*.queue`) to catch misclassified channels before they spread. Record the ownership rule in CLAUDE.md as a constraint with an example: "event schemas live under the producer's directory; command schemas live under the consumer's directory" — this directly encodes the ownership inversion that is the most counterintuitive part of this pattern, and prevents the agent from silently reversing it when scaffolding new channels.
