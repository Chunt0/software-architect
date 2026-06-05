# Workflow Event Pattern

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle
In asynchronous event-driven systems, error handling must be delegated out-of-band so the primary consumer stays responsive. The Workflow Event Pattern routes errored messages to a dedicated workflow processor that attempts programmatic repair and resubmission, escalating only unfixable messages to a human dashboard — embodying the reactive-architecture mandate to delegate, isolate, contain, and fix.

## When to apply
Apply when an asynchronous event consumer encounters transaction errors that it cannot resolve inline without stalling the pipeline. The trigger is: "this consumer is blocking on a bad message while valid messages pile up behind it." Common forms include malformed payloads, type-coercion failures, or constraint violations where a repair rule can be codified (e.g., strip an alphabetic suffix from a numeric field).

## Example
A trading client sends a basket of buy/sell orders to a message channel. The trade processor receives an order where the share count is `"1331 shares"` (a string) instead of a `long`. Without the pattern, the processor halts and blocks the queue. With the pattern, it immediately forwards the bad message — including exception type and context — to an error channel, then continues with the next trade. A workflow processor receives the error, recognizes the "trailing word" pattern, strips `"shares"`, and resubmits the corrected message to the original channel. An order with an unrecognizable error (e.g., `"-1000"` shares) instead triggers an audible alert on a senior trader's dashboard, who edits the payload and resubmits manually.

## Trade-off
The primary cost is **message ordering is not preserved**. A resubmitted message rejoins the tail of the queue, arriving after messages that were enqueued after it. In order-sensitive domains (trading by account, inventory reservation), the processor must detect the in-flight error, freeze subsequent messages for that context in a FIFO side-queue, and drain that queue only after the repaired message processes successfully — adding meaningful complexity. Additionally, the workflow processor holds codified repair logic that must be maintained; if repair rules drift from actual error patterns, messages silently accumulate on the error channel.

## Heuristic
**Small:** Use simple dead-letter queues (DLQ) with manual inspection; a full workflow processor is over-engineering for a homelab or single-process system.
**Medium:** Introduce the pattern at real async service boundaries where one bad message would stall a queue. Implement programmatic repair only for the two or three error types your logs actually show — don't generalize prematurely.
**Big:** Apply broadly across event-driven pipelines; invest in a reusable workflow processor framework with codified repair strategies, SLA tracking on the error channel, and a proper operations dashboard. Audit production logs for error patterns that could be promoted to automated repair rules.

## Agent-build note
The pattern's core structural invariant — the consumer never repairs, only delegates — is exactly what an agent under refactoring pressure will violate. When asked to "simplify error handling," an agent will naturally inline a repair directly into the consumer, collapsing the separation that makes the pipeline responsive. Guard against this with a CI fitness function that asserts no repair logic (no `repair_` calls, no field-manipulation code) appears inside the consumer module; the consumer file should contain only the delegation call and nothing else. Separately, store each repair strategy as a named, individually-tested function (`repair_<error_type>`) in the workflow processor module so the agent can add or modify a strategy without touching consumer code. Include a `workflow_attempt` header field in the message schema so resubmitted messages are distinguishable by grep and the agent doesn't treat them as fresh originals. Document in CLAUDE.md: the error channel name, the dashboard escalation contract, and the FIFO side-queue requirement for order-sensitive contexts — these three items are the structural decisions an agent will silently discard on a rewrite.
