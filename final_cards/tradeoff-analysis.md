# Trade-off Analysis

**Theme:** Decisions & Governance
**Tier:** All tiers

## Principle

Everything in software architecture is a trade-off. Architectural decisions are not made by finding the "best" option in isolation but by surfacing competing architecture characteristics (the "-ilities": performance, scalability, maintainability, deployability, etc.), anchoring them to concrete business drivers, and explicitly choosing which forces to favor — and which to sacrifice. Attempting to maximize every characteristic simultaneously produces systems that fail in all directions, just as the 17th-century warship Vasa sank because its architect tried to combine unprecedented size, firepower, and troop transport without accepting any trade-off.

## When to apply

Reach for trade-off analysis whenever a structural decision has more than one plausible option and the options pull in different directions on architecture characteristics. Classic triggers: service-boundary decisions (one service vs. many), consistency model choices (ACID transactions vs. eventual consistency), communication style (synchronous vs. asynchronous), or deployment topology. Also apply when stakeholders name conflicting needs — "lightning-fast response time" alongside "the whole company will use this" — to expose the implicit conflict before committing to an approach.

## Example

A payment system must decide between a single consolidated `PaymentService` and separate per-type services (credit card, PayPal, gift card). The primary business driver is time-to-market, which maps to the agility composite characteristic: maintainability, testability, and deployability. Scenario analysis reveals the split wins on all three — changing credit-card logic touches only one service, adding a new payment type (reward points) is additive with zero blast radius, and each service deploys independently. However, the split loses on performance and data consistency: multi-payment-type orders now require an orchestrator service, multiple network hops, and distributed transactions with no atomic rollback. Tying back to the business driver (agility over raw performance), the separate-services architecture is the clear choice — not because it is universally better, but because it fits the stated priorities.

## Trade-off

No architectural option is free. Common opposing pairs:
- **Availability vs. performance** — adding redundancy and failover adds latency.
- **Scalability vs. cost** — five-nines availability (99.999%) vs. four-nines (99.99%) may not be worth the infrastructure cost; CBAM (Cost Benefit Analysis Method) quantifies the delta.
- **Separation vs. consistency** — splitting services gains deployability and extensibility but loses atomic transactions and introduces distributed transaction complexity (sagas, compensating updates).
- **Completeness vs. speed** — maximizing architectural thoroughness upfront (full ATAM process) delays delivery and assumes a stable requirement set that rarely exists.

The Vasa failure mode is trying to max every axis at once. The CBAM failure mode is optimizing technical characteristics without pricing them against business cost.

## Heuristic

**All tiers:** Always anchor the analysis to concrete business drivers first, then derive the architecture characteristics those drivers require — these are the axes your trade-off actually lives on. Never compare options in the abstract.

**Quantitative vs. qualitative (all tiers):** Use **quantitative analysis** (metrics, observability data — response time, timeout rates, CPU/memory trends) when you have a running system to verify or compare. Use **qualitative analysis** (structured star ratings, saga pattern comparison matrices, architecture style comparisons) when you are designing a new system or changing direction and metrics don't yet exist. Both are valid; choose by what's available.

**Small:** Skip formal ATAM ceremonies. One-pager (business driver → characteristics → options → explicit sacrifice) is sufficient. Cost is always a first-class axis — CBAM thinking matters even at homelab scale.

**Medium:** Run lightweight scenario analysis: enumerate 2–3 concrete change scenarios per option and extract the trade-off table before committing. Stakeholder buy-in via async written review rather than live sessions.

**Big:** Apply an agile ATAM loop — repeated, not one-time. Multiple architecture views (stakeholders, developers, operations). Combine ATAM (characteristic trade-offs) with CBAM (cost-benefit) as a single unit. Use risk storming to surface and mitigate architectural risks explicitly.

## Agent-build note

The specific failure mode for agent-built trade-off decisions is **context collapse**: when the agent revisits a boundary or protocol choice later, it sees only the current code, not the rejected alternatives or the business driver that made the sacrifice acceptable. It will re-derive the decision under whatever context is locally visible — and if requirements have shifted even slightly, it will pick a different option without flagging the change. The mitigation is an ADR (Architecture Decision Record) committed alongside the code that names (a) the business driver, (b) the losing option and why it lost on that driver, and (c) the explicit sacrifice — not in prose comments that get deleted, but in a structured file the agent can locate and cite.

Where a trade-off produces a measurable structural invariant (e.g., "no service may call the payment orchestrator directly" — the invariant that preserves the consistency sacrifice made when splitting payment types), encode it as a runnable Bash or ArchUnit check rather than a convention comment. The agent will run the gate and get deterministic feedback rather than relying on remembered policy.

For qualitative analysis at design time (no metrics yet), record the star-rating or saga-matrix reasoning in an ADR so the agent can reproduce the selection logic when asked to revisit the decision. Quantitative thresholds (latency budgets, timeout rates, growth curves) belong in observability dashboards the agent can query via Bash-invoked scripts — not in prose that becomes stale.
