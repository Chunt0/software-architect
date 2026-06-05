# Compensating Updates

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle

In a distributed transaction, compensating updates (also called compensating transactions — reverse operations issued to undo prior commits when a later step fails) are the standard substitute for ACID rollback, but they are fallacy number 10 of distributed computing: they do not always work, and even when they succeed they can produce unrecoverable side effects because distributed transactions lack isolation. The reliable mitigation is datum/request state management — attaching explicit lifecycle state to each request or data item so that downstream consumers can distinguish in-flight (uncommitted) data from finalized data, simulating the isolation that ACID provides for free.

## When to apply

Reach for this card whenever a unit of work spans more than one independently committed database transaction across service boundaries — any saga, multi-service workflow, or choreographed event chain where a failure partway through would require undoing earlier committed steps. Concrete triggers: a payment is charged before inventory is confirmed; an order record is inserted before fulfillment is reserved; a ledger entry is posted before all downstream confirmations arrive.

## Example

An order placement service orchestrates three steps: (1) insert order 123, (2) charge the customer $90 via a payment service, (3) decrement inventory from 68 to 67 units. Each step commits independently. If step 3 fails, the naive fix is to issue a compensating update reversing the $90 charge. Two things go wrong: first, accounts receivable may have already queried the payment table during step 2 and posted $90 to its own ledger, triggering downstream reports — the compensating update to payment cannot reach those side effects. Second, the compensating update itself may fail, leaving the order inserted, the customer charged, and inventory unchanged simultaneously, with no safe message to send the customer. The state-management fix assigns the order an `accepted` state after step 1, `paid` after step 2, `inventory-adjusted` after step 3, and only `placed` (visible to all consumers) after the full workflow succeeds — accounts receivable is gated on `placed` state and never sees the intermediate $90 commit, eliminating the side-effect problem.

## Trade-off

Compensating updates are cheap to write and feel natural — they mirror the happy path in reverse — but they trade an invisible latent risk for perceived simplicity. The real cost surfaces only during failure: a reversal that itself fails leaves data in an indeterminate state with no automated recovery path, and side effects from other services reading uncommitted data cannot be undone at all. Datum/request state management eliminates both problems but adds architectural weight: all participating services must share knowledge of request state, which in practice requires an in-memory replicated cache (Hazelcast, Apache Ignite, Coherence, GemFire) to propagate state changes across all service instances in near-real time. This is meaningful infrastructure to add and operate. The alternative — accepting the fallacy risk and building manual reconciliation jobs — is viable only when the business cost of inconsistency is low and detectable (e.g., nightly batch reconciliation is acceptable for low-stakes workflows).

## Heuristic

**Small (homelab/local):** If the entire workflow lives in one service with one database, use a real database transaction — no compensating logic needed. If you cross even one external service boundary, document the failure modes explicitly in `CLAUDE.md` and accept the inconsistency risk rather than investing in replicated caching infrastructure.

**Medium (POC/internal/small-audience):** Use compensating updates only across real service boundaries, never as a substitute for intra-service transactions. Add a status/state column to the primary entity (e.g., `order.status = accepted | paid | placed | failed`) stored in your existing database — this approximates datum state management without requiring a separate cache tier. Gate downstream reads on `placed` status. Compensate only as a best-effort cleanup; log every compensation failure as a critical alert for manual resolution.

**Big (enterprise):** Implement full datum/request state management backed by an in-memory replicated cache shared across all services participating in the distributed transaction. State transitions must be atomic within each service and immediately propagated to all cache replicas. Downstream consumers — reports, ledgers, analytics pipelines — must be explicitly gated on terminal state before consuming data. Compensating updates are a last-resort fallback for non-recoverable failures, not the primary recovery mechanism; prefer restartability (retry from last known good state) over reversal.

## Agent-build note

An AI coding agent is especially vulnerable to the compensating-update fallacy because it will naturally implement the happy path and its reversal symmetrically — the code looks correct and complete. The two failure modes (side effects from lack of isolation, and compensations that themselves fail) are invisible in the code and only emerge at runtime under specific sequencing. Enforce guardrails mechanically:

- **State column as a gate:** Scaffold every multi-step workflow entity with a `status` enum and a database CHECK constraint or enum type enforcing valid transitions. A pre-commit hook (`.claude/settings.json`) can run a schema linter that flags any new cross-service workflow missing a `status` column.
- **Compensation failures must be observable:** Any compensating update call must log its own outcome as a structured event with `workflow_id`, `step`, `result`, and `compensation_outcome` fields. Wire an alert on `compensation_outcome=failed`. The agent can add `grep -r "compensat" src/` as a Bash fitness gate to find all compensation call sites and verify each one has failure logging.
- **Greppable state transitions:** Name state values consistently — `ORDER_ACCEPTED`, `ORDER_PAID`, `ORDER_PLACED` — so the agent can grep the full state machine across files without reading every service. Document the valid transition graph in `CLAUDE.md` so it is recovered at each session without re-deriving from code.
- **Restartability over reversal:** In `CLAUDE.md`, record the architectural decision to prefer retry-from-state over compensating rollback. The agent will otherwise default to writing symmetric undo logic, which looks clean but embeds the fallacy. An ADR capturing "we use datum state management; compensating updates are last-resort only" prevents the agent from silently regressing to the naive pattern across sessions.
