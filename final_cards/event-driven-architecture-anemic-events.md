# Event-Driven Architecture: Anemic Events

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle

An anemic event is an event whose payload lacks enough information for downstream consumers to process it — regardless of whether it carries a full data payload or only a key. The real design question is not "key-based vs. full-data" but "what do consumers actually need to act?" Events must carry the context required for independent processing, including deltas (old and new values) when the nature of the change matters.

## When to apply

Reach for this whenever designing or reviewing an event schema in an event-driven system. The specific trigger: a consumer of an event must query the database *or* call another service just to determine (a) what changed, (b) whether it even needs to respond, or (c) what the prior state was. Any one of those three symptoms means the event is anemic and the schema needs richer payload.

## Example

A `ProfileUpdated` event is published after a customer changes their profile (45+ attributes in the underlying table). Three downstream services consume it. With a key-only payload (`customer_id: 123`), service 1 cannot tell which fields changed, service 2 cannot evaluate conditional logic without knowing the values, and service 3 cannot compute a diff because it has no prior state. Even switching to a full-data payload (all 45 attributes) still fails: the event does not convey *what changed* or *what the old values were*. The fix is a targeted delta payload: `{customer_id, address: {old: X, new: Y}, phone: {old: X, new: Y}, ...}` — only the changed fields with before/after values. Now every consumer gets exactly the context it needs without querying the database.

## Trade-off

A richer, delta-carrying event schema solves the anemic-event problem but introduces its own costs. It requires careful schema design: you must decide what "old vs. new" means for complex nested objects, how to version the contract as fields are added or removed, and whether all change types are represented. It can produce a hybrid payload that is neither purely key-based nor full-data, which complicates tooling and consumer code. Full-data payloads avoid database round-trips (better scalability, no bottleneck on the DB) but create multiple systems of record, stamp coupling, and bandwidth pressure. Key-based payloads give a single system of record and simple contracts but force every consumer to query, hurting scalability. The delta approach sits in between: moderate bandwidth, single source of truth in the DB, and enough context for consumers to act independently.

## Heuristic

Ask three questions about every event schema before shipping it: (1) Can a consumer determine *what* changed? (2) Can a consumer determine *whether* it needs to respond? (3) Can a consumer determine *what the prior state was*? If any answer is "no," the event is anemic — enrich the payload with deltas or targeted context fields.

- **Small (homelab/local):** Key-based is fine unless any of the three questions above fails; then add only the specific delta fields that unblock consumers. Full schema versioning overhead is not worth it at this scale.
- **Medium (POC/internal/small-audience):** Evaluate per event type. High-throughput paths stay key-based to avoid DB bottleneck; mutation events (updates, deletes) almost always need delta payloads to pass the three-question test.
- **Big (enterprise):** Enforce delta payloads for all mutation events via schema registry and CI contract validation. Full-data contracts require explicit justification (performance-critical read paths); key-only contracts require explicit justification (creation events where no prior state exists). All event schemas are versioned and deprecation windows are defined.

## Agent-build note

An AI coding agent is prone to the "key-based by default" failure mode: generating a minimal event payload during initial scaffolding, then never revisiting it as consumers multiply. Mitigate this with enforced guardrails rather than conventions. Define event schemas in a single schema file (e.g., JSON Schema or a typed contract module) and add a CLAUDE.md note that reads: "Every mutation event MUST include old/new delta fields for changed attributes — see `schemas/events/` for examples." Add a Bash-run fitness gate in CI that greps event schema files for `"type": "update"` events and asserts they contain an `old` and `new` field structure. Greppability matters: name events consistently (`*Updated`, `*Deleted`) so the agent can locate all mutation events with a single glob. Because the agent forgets context across sessions, the three-question test belongs in CLAUDE.md as a checklist the agent re-reads when generating or modifying event schemas, not as tribal knowledge.
