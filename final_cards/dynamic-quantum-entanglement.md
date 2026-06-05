# Dynamic Quantum Entanglement

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle

An architectural quantum (the smallest independently deployable unit with high functional cohesion) carries its own set of architectural characteristics — availability, scalability, responsiveness. When two quanta communicate synchronously, they entangle: the weaker quantum must now satisfy all the operational demands of the stronger one, collapsing them into a single quantum. Asynchronous (fire-and-forget) communication is the only mechanism that genuinely detangles quanta and preserves independent operational profiles.

## When to apply

Apply this analysis any time a service in one functional boundary needs to notify or trigger work in another boundary — especially when the caller has strict availability or responsiveness requirements that the callee does not share. The decision point is: does the caller need the callee's result *before* returning to the upstream client? If yes, entanglement occurs regardless of the transport used.

## Example

An order-placement service (customer-facing, requires high availability and low latency) calls a backend processing orchestrator to kick off payment and fulfillment. If the call is synchronous REST, the orchestrator's availability and response time become constraints on the customer-facing path — the backend must now be built to the same operational standard. Switching to fire-and-forget messaging (e.g., publishing an "OrderPlaced" event to a queue) detangles the two quanta: the orchestrator can process at its own pace without holding the customer response hostage. Critically, request-reply messaging — where the order-placement service sends an async request but waits on a reply queue — does NOT detangle; the caller still blocks, re-entangling the quanta even though the transport is technically asynchronous.

## Trade-off

Async fire-and-forget removes the synchronous dependency and lets each quantum scale and fail independently, but it forces the caller to give up an immediate confirmation of downstream success. The client receives an acknowledgment that the request was accepted, not that it was processed. This shifts error handling to out-of-band mechanisms (dead-letter queues, compensating transactions, polling). Request-reply messaging offers a middle ground in implementation convenience but provides none of the operational independence benefits — it is synchronous behavior wearing an async costume.

## Heuristic

Ask one question per cross-boundary call: "Does the caller wait for the result before responding to its own upstream?" If yes → synchronous entanglement, merge the quanta's operational requirements. If no → use fire-and-forget messaging to preserve independence.

- **Small (homelab/local):** A single deployable unit means there are no meaningful quantum boundaries; this pattern is not relevant — don't over-engineer.
- **Medium (POC/internal/small audience):** Identify at least two quanta when you have a user-facing path and a backend processing path. Use async messaging at that seam even if the rest of the system is simple.
- **Big (enterprise):** Map every synchronous call crossing a quantum boundary during design; treat each one as a potential blast-radius amplifier. Any synchronous cross-quantum call must be explicitly justified — not defaulted to.

## Agent-build note

An agent navigates by grep and file reads, not intuition. Encode quantum boundaries explicitly: define each quantum in `CLAUDE.md` by name, owning services, and declared architectural characteristics. Name async boundaries with a consistent prefix (e.g., `event:OrderPlaced`) so the agent can grep for cross-quantum calls and identify entanglement candidates without full end-to-end reasoning. Add a fitness-function CI gate (a Bash script or lint rule) that flags any new synchronous HTTP call from a file under `src/customer-facing/` to files under `src/backend-processing/` — this enforces the detanglement invariant without relying on the agent remembering the convention across sessions. Request-reply patterns are a common agent shortcut when polling for a downstream result; a rule in `CLAUDE.md` explicitly warning that request-reply messaging is still synchronous entanglement will prevent the agent from reintroducing it under a different name.
