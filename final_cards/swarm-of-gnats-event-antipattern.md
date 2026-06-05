# Swarm of Gnats Event Anti-Pattern

**Theme:** Anti-Patterns
**Tier:** All tiers

## Principle

In event-driven architecture, derived events (events emitted by a service after processing) must be granular enough to reflect distinct outcomes, not individual internal state mutations. Too many fine-grained events saturate the system and force every consumer to parse the payload to decide whether to act; too few force the same unnecessary work from the opposite direction.

## When to apply

Apply this check whenever a service emits more than one derived event per logical operation, or whenever downstream consumers must interrogate an event payload to decide whether to respond. Both symptoms signal the wrong event granularity.

## Example

A customer updates their billing address, shipping address, and phone number in one form submission. A naive implementation fires three separate derived events — `bill_to_address_updated`, `ship_to_address_updated`, `cell_number_updated` — one after each database write. If any of those writes rolls back, events have already escaped. Downstream services are flooded with three events for what is one logical outcome. The fix is one `profile_updated` event carrying before/after values for all changed fields. Contrast this with the fraud-detection case, where splitting into `fraud_detected` and `no_fraud_detected` is correct: each outcome has a distinct set of consumers, so consolidating into one `fraud_checked` event forces the credit-card-locking service and the customer-notification service to parse and discard the event on every charge where no fraud occurred.

## Trade-off

Consolidating events reduces noise and makes workflow traces readable, but can introduce stamp coupling (payload bloat) when consumers only need a subset of the payload. Splitting events by outcome improves consumer efficiency and traceability but risks proliferating events when the designer mistakes internal steps for outcomes. The wrong granularity in either direction also undermines replay and audit: too-fine events commit partial state before a transaction is complete; too-coarse events hide which outcome actually occurred.

## Heuristic

Focus on the **outcome** of the service's processing, not the individual actions taken to reach it. Ask: "Does each distinct outcome drive a meaningfully different set of consumers?" If yes, split. If all consumers respond to the same event and filter by payload, consolidate.

- **Small (homelab/local):** Almost always consolidate — one event per logical operation. The tracing and consumer-efficiency arguments for splitting rarely matter at this scale, and fewer events keep the system comprehensible.
- **Medium (POC/internal/small audience):** Consolidate within a single bounded context; split only when two or more consumers have genuinely divergent behavior per outcome (e.g., fraud detected vs. not detected). Resist splitting for convenience.
- **Big (enterprise):** Outcome-based splitting across real service boundaries is justified and often necessary for observability, but enforce the naming convention (`<noun>_<past-tense-outcome>`) as a schema contract and gate it with a schema registry check in CI to prevent event proliferation creep.

## Agent-build note

An AI coding agent is especially vulnerable to this anti-pattern: when generating event-driven code, it naturally mirrors the imperative steps it writes ("updated X, so emit X_updated; updated Y, so emit Y_updated"). Counteract this with an enforced naming convention and a fitness function. Add a lint rule or CI gate (runnable via `Bash` in a hook) that flags any derived event whose name ends in a past-tense field mutation (e.g., `*_field_updated`, `*_value_changed`) rather than a past-tense outcome noun. Document the outcome-naming contract in `CLAUDE.md` so the agent rediscovers it at the start of each session — agent memory does not persist, so the rule must be in the repo, not only in a previous conversation. For greppability, prefix all derived event names consistently (e.g., `EVT_`) so the agent can `grep -r "EVT_"` to audit granularity across the codebase without reading every file.
