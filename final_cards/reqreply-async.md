# Request/Reply vs Async Notification

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle

Request/reply messaging (pseudo-synchronous messaging) uses two queues — a request queue and a reply queue — so a caller sends a message asynchronously but then blocks on the reply channel, meaning the original business request cannot complete until the response arrives and the services are tightly coupled by that dependency. Async notification (fire-and-forget with callback) uses two entirely separate single-queue channels: the sender fires the message, immediately completes the business request to the caller, and later receives a notification on a second channel when the downstream work finishes. The choice turns entirely on one question: does the caller need the result before it can respond to the originating business transaction, or can it proceed now and act on the outcome later?

## When to apply

Reach for this card at any messaging boundary where a service both sends a message and needs a result back. The trigger is the phrase "I need to know if X succeeded before I can respond to the customer / complete the transaction." If yes, request/reply. If the caller can finish its own transaction now and handle the outcome asynchronously (whether that is milliseconds or hours later), choose async notification. Also apply when you see a single "request + reply-to" queue pair being used where two independent event channels would decouple the services further.

## Example

An order-placement service and a payment service illustrate both patterns. When payment is required to complete the order — the customer cannot be told "your order is confirmed" until the charge succeeds — order placement sends a message to the payment request queue and blocks on the reply queue filtered by a correlation ID (or a temporary queue created per-request and torn down after the reply arrives). The customer waits; the services are tightly coupled; if payment is down, order placement is stalled. Contrast this with a model where payment is started at order time but need not complete before the order is acknowledged. Order placement fires a message to payment's input queue and immediately responds "you're all set" to the customer. Payment later posts the result to a second notification channel; order placement picks it up, then triggers inventory decrement and fulfillment. If payment is down, the message persists on the queue and is processed when payment recovers — neither service needs to be up at the same time, and no correlation ID filtering is required on the reply side.

## Trade-off

| Dimension | Request/Reply | Async Notification |
|---|---|---|
| **Coupling** | Tight — caller depends on callee being available and responsive | Loose — caller only depends on the message contract and queue durability |
| **Latency to caller** | Caller blocks until reply arrives; customer waits | Caller completes immediately; customer is not held up |
| **Channel topology** | Single logical channel split into two queues (request + reply-to), correlated by ID or temporary queue | Two independent single-queue channels; no correlation needed on the reply path |
| **Failure behavior** | If callee is down, caller is stalled | If callee is down, message persists on queue; both sides can be independently unavailable |
| **Complexity** | Correlation ID management or temporary-queue lifecycle; blocking wait logic | Two-channel topology; caller must handle the case where the notification never arrives (timeouts, dead-letter queues) |
| **Use case fit** | Data is required to complete the business request | Data is needed eventually to trigger follow-on actions, but not to respond to the originating request |

The key failure mode for async notification is the missing or delayed notification: the caller has already told the customer "you're done," so any error must be surfaced out-of-band (e.g., email, status polling). Request/reply avoids that problem but at the cost of blocking the caller.

## Heuristic

**Small (homelab/local):** Default to request/reply — the tight coupling is acceptable when both services are co-located and always up, and the simpler one-channel mental model reduces cognitive overhead for a solo builder.

**Medium (POC/internal/small-audience):** Use request/reply only when the calling service genuinely cannot respond to the client without the result. If the caller can respond first and handle the outcome later, prefer async notification — the added resilience is low ceremony to implement and pays off quickly as soon as one service becomes unreliable or slow.

**Big (enterprise):** Default to async notification across service boundaries whenever the business process permits it; tight coupling via request/reply at scale creates cascading stall chains. Reserve request/reply for hard synchronous business constraints (payment authorization before order confirmation, fraud check before account creation). Treat every request/reply boundary as a potential bottleneck that needs an explicit SLA, circuit breaker, and timeout.

**Cross-cutting rule:** Ask "does the customer / originating transaction have to wait?" If yes, request/reply is required. If no, async notification is almost always the better choice.

## Agent-build note

An AI coding agent building this pattern faces two specific risks:

- **Invisible blocking waits.** An agent generating request/reply code will naturally produce a blocking `receive()` call on the reply queue with no timeout. Without an enforced timeout and dead-letter strategy, this silently hangs the process when the downstream service is slow or absent. Add a Bash-run fitness gate in CI that asserts every reply-queue consumer has a configurable timeout and a dead-letter queue configured — the agent will not remember to add these across sessions unless they are enforced.

- **Correlation ID hygiene.** In request/reply over a shared reply queue, each message must carry a correlation ID and the consumer must filter by it. An agent doing a fast sweep to "simplify" the messaging code may collapse the correlation ID logic and break fan-out correctness. Keep the correlation ID generation and message-selector logic in a single named utility (e.g., `messaging/correlation.py` or `lib/correlationId.ts`) so it is greppable and the agent edits one place rather than touching every call site.

- **Channel topology as enforced structure.** The two-channel vs. one-channel decision is invisible to grep — both look like queue sends. Document the topology in CLAUDE.md with a note like "payment notification uses TWO separate channels — do not merge into a single request/reply channel." Optionally encode it as an integration test that asserts the two queues exist and are distinct, so a future agent session cannot accidentally collapse the topology while refactoring.

- **Async notification error paths need explicit modeling.** When the caller has already responded to the user and the downstream notification never arrives, the system is silently inconsistent. The agent will not spontaneously add a "notification timeout" or compensation path unless prompted. Add a TODO comment or CLAUDE.md entry specifying the maximum acceptable notification delay and the required compensating action (e.g., order cancellation email, retry escalation), and back it with a test fixture that simulates a missing notification.
