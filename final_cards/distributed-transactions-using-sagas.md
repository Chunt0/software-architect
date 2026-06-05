# Distributed Transactions Using Sagas

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle
Once a call crosses a remote access protocol boundary, ACID transactions (atomicity, consistency, isolation, durability) are no longer available. Sagas replace the illusion of a distributed ACID transaction with an explicit state machine: each participating service advances an order/record through defined states (e.g., `created → approved → rejected`) via fire-and-forget async messages, so the transactional unit of work is modeled in state rather than held in a lock.

## When to apply
Apply whenever a single business operation — order placement, order cancellation, new-customer onboarding — must touch two or more independently deployed services and the caller cannot hold a database lock across that boundary. The trigger is: "I need multiple services to succeed or fail together, but they communicate over async messaging (or any remote protocol)." Do NOT apply if the entire operation lives inside one service; that service gets a real ACID transaction.

## Example
An order placement service receives a request and immediately inserts the order with state `created`. It fires a one-way async message to a payment service. If the payment service finds an expired card or insufficient funds, it fires a reply message back; the order service sets state to `rejected` and can notify the customer. On the happy path, the payment service applies the charge and replies with approval; the order service sets state to `approved` and releases the record for fulfillment. The payment service participates in two sagas: `order_placement` (apply charge) and `order_cancel` (apply refund). No two-phase commit, no cross-service lock.

## Trade-off
You give up true atomicity: partial failures leave intermediate states (`created`, `pending_refund`) visible in the database until compensating messages arrive. Compensation logic (undoing prior steps) is the most problematic part — it adds branches, error paths, and complexity proportional to the number of saga participants. Async messaging also makes end-to-end tracing harder; a rejected order may sit in `created` state for seconds before the reply arrives. The gain is decoupling and resilience: neither service blocks the other, and either can be restarted independently without poisoning the transaction.

## Heuristic
**Small:** Skip sagas entirely — keep operations inside one service with a real database transaction. If you feel the pull toward sagas, that is a signal you may have over-split your services.
**Medium:** Use sagas only when a true service boundary exists and async messaging is already in place. Model state explicitly in the database (`status` column with a small enum), annotate or tag each saga participant so the boundary is visible in the code, and limit sagas to the handful of operations that genuinely span services (for example, three sagas out of dozens of operations).
**Big:** Sagas are the standard tool across microservice boundaries. Invest in a saga registry (annotation-driven or schema-driven) that enumerates every cross-service transaction and the services involved. Use this registry to gate deployments — if service X is tagged as a saga participant, a mid-afternoon deploy carries known risk to connected operations.

## Agent-build note
An agent navigates by grep, not memory, so the saga scope problem (which services are involved in which transactions?) is acute. Encode saga membership in a machine-readable way — a `@Saga` annotation, a `saga:` field in service manifest YAML, or a typed constant in a shared schema — so the agent can run a single grep/query to enumerate all participants without reading every service. Add a Bash fitness gate in CI (or a CLAUDE.md hook) that asserts every cross-service transaction has a saga tag and every saga references at least two distinct services; this catches drift across sessions without relying on the agent remembering the convention. State machines for saga status (`created`, `approved`, `rejected`) should be enforced by a type/enum at the schema level (not free-text strings), so the agent cannot introduce a novel state silently. When the agent adds a new operation that touches multiple services, the fitness gate will fail until the saga annotation is added — making the pattern self-enforcing rather than doc-dependent.
