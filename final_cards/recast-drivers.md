# Eliciting Drivers & Questioning Requirements

**Theme:** The Architect Role & Soft Skills
**Tier:** All tiers

## Principle

Stated requirements are frequently disguised solutions. The architect's first job is to surface the underlying business driver by asking "why" until the real need emerges, then translate that need back into architecture characteristics (the "-ilities": availability, agility, testability, etc.) using the business's own vocabulary — not architectural jargon — so that trade-offs can be negotiated with full information on both sides.

## When to apply

Trigger this whenever a stakeholder-supplied requirement feels either infeasible or suspiciously over-specified. Concrete signals: a single hard number stated as an absolute ("five nines of availability," "zero downtime," "lightning fast"), a requirement that implies major structural change with no stated justification, vague grammar ("I need that yesterday"), or a business concern expressed in "-ility" terms the stakeholder clearly does not own. Also trigger it when surfacing architectural change requests back to stakeholders — cost or delay claims land only if framed as trade-offs in business terms, not as technical burden.

## Example

A product owner states: "The new customer ordering system requires 99.999% (five nines) availability." The architecture cost to achieve five nines system-wide is prohibitive. Drilling down with "why" reveals the actual requirement: customers must always be able to place an order. That is a scoped availability requirement. The architect can decompose the order domain into a high-availability customer-facing placement service (five nines, isolated) and standard three-nines commodity services for payment processing, shipping, and returns. The stated requirement is infeasible; the underlying requirement is fully achievable — and cheaper. The same pattern appears in the F-16 design story: the Air Force asked for Mach 2.5 top speed (a solution) when the real need was combat escape, which maps to acceleration and maneuverability. Asking "why" unlocked a feasible design.

## Trade-off

Questioning requirements takes time and political capital; accepting them at face value is faster in the short run. The cost of not questioning is building to the wrong specification — or a technically infeasible one — and discovering the mismatch late when structural rework is expensive. The opposite failure mode is over-questioning: challenging every requirement signals distrust and slows delivery. The discipline is to question specifically when a stated requirement is either infeasible given constraints, or visibly a proposed solution rather than a true need.

A secondary trade-off exists in translation: individual architecture characteristics do not map one-to-one to business concerns. "Agility" alone does not equal "time to market" — the business concern is only satisfied by the combination of agility + testability + deployability together. Presenting only one characteristic as a proxy for a business concern will lose the conversation.

## Heuristic

**All tiers:** When a requirement is infeasible or over-specified, ask "why" iteratively until a concrete business concern surfaces. Treat that concern — not the original statement — as the requirement.

**All tiers (translation):** Map architectural characteristics to business concerns in clusters, never individually. Time-to-market = agility + testability + deployability. User satisfaction = performance + availability + fault tolerance + testability + deployability + agility. Mergers and acquisitions readiness = agility + scalability + learnability + interoperability + adaptability. Competitive advantage = agility + testability + deployability + scalability + availability + fault tolerance + adaptability.

**All tiers (communication):** Use "demonstration defeats discussion" (DDD) — show a metric, graph, or prototype rather than debating in the abstract. Frame all architectural change requests in business-value terms, not capability terms ("improves time to market" not "increases testability and deployability"). Decode vague grammar ("zero downtime," "lightning fast," "I need it yesterday") as signals pointing to the right architecture characteristic cluster, then negotiate concrete thresholds.

**Small:** Informal "why" conversation with the single stakeholder is sufficient; no process needed. Feasibility is the dominant filter — rule out the infeasible first.

**Medium:** Capture the driver-to-characteristic mapping in a brief written note or ADR before committing to an architecture; async stakeholder review of trade-offs replaces live negotiation.

**Big:** Use the driver-to-characteristic mapping as input to structured trade-off analysis (ATAM-style). Stakeholder negotiation about trade-offs is a formal gate before structural decisions are locked.

## Agent-build note

For an agent operating as the sole builder, "the business" collapses to the single human stakeholder who issues prompts. The specific failure mode for this topic: an agent presented with "five nines availability for the whole system" will tend to silently satisfy the literal spec — adding retry loops, circuit breakers, and redundant replicas everywhere — rather than pushing back and decomposing. The result is over-engineered commodity services with no corresponding reduction in cost or complexity. The agent should instead surface the conflict: "This requirement implies system-wide five-nines infrastructure. The underlying need may be narrower — confirm which operations must be continuously available before I proceed."

Add a CLAUDE.md section with two specific entries: (1) the project's ranked business drivers (e.g., `PRIMARY_DRIVER: time-to-market; SECONDARY: user_satisfaction`) so the agent can evaluate any new requirement against stated priorities without re-asking each session; (2) the characteristic-to-business-concern cluster table from the Heuristic section, so the agent can grep it when justifying an architectural recommendation and always cites the full cluster rather than a single "-ility."

CI fitness gates cannot enforce "asked why." The only enforceable mechanism is the CLAUDE.md entries above — the agent reads them at context load and can apply them without human prompting.
