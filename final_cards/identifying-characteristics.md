# Identifying & Prioritizing Architecture Characteristics

**Theme:** Architecture Characteristics
**Tier:** All tiers

## Principle

Architecture characteristics (a.k.a. non-functional requirements, quality attributes, or "-ilities") must be derived from business drivers — domain knowledge, explicit requirements, and the language stakeholders use — not from generic best-practice lists. No single characteristic is universally most important; the wrong set, or too many, will cause the architecture to fail just as surely as wrong functionality.

## When to apply

Apply this process at the start of any new system design, at the start of a significant feature that may shift system behavior, or when the system is failing to meet a business expectation (e.g., slow time-to-market, poor reliability under load, cost overruns). Also apply periodically to validate that previously-chosen characteristics still match current business direction.

## Example

A complex auction/bidding platform surfaces these drivers: a fixed six-month delivery window (feasibility), thousands of concurrent bidders where order of bids matters (concurrency), rapid growth expected (scalability), and a need for users to receive results quickly (responsiveness). The architect runs each business statement through a "translation engine": "aggressively expanding" → scalability; "user satisfaction is paramount" → performance, availability, fault tolerance, recoverability, testability; "time to market" → maintainability, testability, deployability. The resulting seven driving characteristics — feasibility, responsiveness, availability, scalability, data consistency, concurrency, and testability — replace configurability and recoverability, which move to "others considered." Stakeholders then select the top three (responsiveness, scalability, data consistency) to serve as tiebreakers in architectural decisions.

## Trade-off

Too many characteristics (above roughly seven) makes it impossible to find an architecture that satisfies all of them — every characteristic added multiplies trade-off surface. Too few risks missing real business needs or leaving the architecture underdetermined. Implicit characteristics (maintainability, security, feasibility) are always present but should not consume driving slots unless they are genuinely critical differentiators for the project. Characteristics also compete structurally: high availability and fault tolerance may both be desirable but workflow-bound systems may need only one; choosing both without justification adds unnecessary complexity.

## Heuristic

**Universal rule:** Derive characteristics from three sources only — the problem domain (what does this kind of system inherently require?), written requirements (what quantities or constraints are stated explicitly?), and business-stakeholder language (translate their words using architectural judgment).

**Cap at seven driving characteristics.** Use a worksheet with exactly seven slots; when a candidate exceeds seven, force a vote-off. Record displaced candidates in "others considered" — they can break ties.

**Identify the top three** (unordered) within the seven: these are the tiebreakers when trade-offs must be resolved.

**Category scan to avoid blind spots:** scan all three categories before finalizing — operational (runtime behavior: responsiveness, availability, scalability, data integrity, recoverability, fault tolerance), process (ease of change: maintainability, testability, deployability, extensibility, adaptability), and structural (design composition: modularity, portability, interoperability, abstraction, workflow). Missing a whole category is a common failure mode.

- **Small (homelab/local):** Implicit characteristics (maintainability, feasibility) are likely the only driving ones; skip the formal worksheet and apply the translation-engine heuristic mentally.
- **Medium (POC/internal/small-audience):** Run the worksheet but expect three to five driving characteristics; the top-three selection is still valuable as a forcing function.
- **Big (enterprise):** Full worksheet plus stakeholder collaboration session is non-negotiable; revisit the worksheet periodically as business direction shifts.

## Agent-build note

The critical failure mode for this topic in an agent-built system: the agent has no stakeholder to interview, so it will default to safe-sounding generic characteristics (performance, security, scalability) rather than the domain-derived ones the system actually needs. Guard against this by placing the completed worksheet — with the translation rationale ("aggressively expanding → scalability", "time to market → maintainability, testability, deployability") — in `docs/adr/architecture-characteristics.md` and referencing it explicitly in `CLAUDE.md`. Without the rationale, the agent cannot distinguish a driving characteristic from an implicit one and may silently promote or demote characteristics as context windows shift across sessions. Tag decision points in code with the driving characteristic they serve (e.g., `# characteristic: data-consistency`) so the agent can grep for scope when a characteristic is later voted off. When business context changes, the worksheet re-derivation must be a discrete, reviewable task — not an in-flight inference — because the agent cannot ask "is this still true?" the way a human architect can.
