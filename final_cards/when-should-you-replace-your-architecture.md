# When Should You Replace Your Architecture?

**Theme:** Architecture Styles
**Tier:** All tiers

## Principle

Architecture vitality — how viable your current architecture remains over time — is continuously eroded by three forces: shifting business drivers, changes in the technology environment, and reorganization of team structure. When the architecture characteristics (the "-ilities") demanded by the current business no longer align with what the existing architecture style can deliver, replacement is justified. A mismatch between business-required characteristics and architecture-supported characteristics is the signal; everything else is noise.

## When to apply

Apply this analysis whenever the business changes its core concerns: a startup pivoting from "ship cheaply and fast" to "scale to high volume with fast time-to-market," a company undergoing merger/acquisition pressure, a shift to DevOps or cross-functional team structure, or a major change in deployment environment (on-prem to cloud, containerization adoption). Use the architecture characteristics star-rating matrix to make the mismatch concrete and defensible.

## Example

A startup chooses a modular monolith (layered or microkernel style) because the dominant characteristics are cost and simplicity — both receive high star ratings in monolithic styles. Two years later the business declares: "We are successful and must scale to high customer volumes and ship features quickly to stay competitive." The required characteristics shift to scalability and agility. Monolithic architectures score one star on both. Microservices and service-based architectures score five stars on agility; microservices and space-based architectures score five stars on scalability. The intersection points directly at microservices or service-based as the replacement target. The original architecture is not broken — it is simply no longer fit for the new business reality.

## Trade-off

Replacing an architecture carries high cost and risk: data migration, team re-training, parallel operation during transition, and potential service disruption. The cost of NOT replacing is slower time-to-market and inability to scale, which compounds over time as the business grows. The star-rating framework provides a way to make this trade-off visible and defensible rather than intuitive: if the gap between required and supported characteristics is large (e.g., 1-star vs. 5-star on a core driver), the case for replacement is strong; if the gap is small, evolution or incremental refactoring may suffice. Technology environment and organizational structure changes add further justification dimensions — business drivers alone are not the only trigger.

## Heuristic

**All tiers:** Map your top two or three business-required characteristics against the star-rating matrix for your current architecture style. If any required characteristic scores 1–2 stars in your current style and 4–5 stars in an alternative style, that is an architectural replacement trigger.

**Small (homelab/local):** The cost of replacement almost never justifies itself at this scale. Document the mismatch for awareness, but stay with the current style unless the system is being promoted to a real product.

**Medium (POC/internal/small-audience):** Replacement is warranted when a business pivot changes the dominant characteristic (e.g., "now needs to be highly available") and the current style cannot be incrementally evolved to support it. A modular monolith can absorb many pivots; use that headroom before replacing.

**Big (enterprise):** Formally score the architecture characteristics gap before any replacement proposal. Use the star-rating matrix as the business-facing justification artifact — it translates "the architecture is wrong" into a quantified mismatch stakeholders can evaluate. Factor in technology environment and organizational structure drivers alongside business drivers.

## Agent-build note

An agent cannot sense architectural drift intuitively across sessions — it must be encoded as a measurable gate. Represent the required architecture characteristics and their minimum acceptable star ratings in a structured file (e.g., `arch/characteristics.json`) that the agent can read. Write a Bash-invokable fitness function that compares the current architecture style's known ratings against those requirements and exits non-zero when a gap exceeds the threshold; run it in CI as an architectural fitness gate. This turns "is my architecture still viable?" from a periodic human judgment call into a deterministic check the agent can execute on demand or on a schedule.

Store the current architecture style label and the business drivers that selected it in `CLAUDE.md` or an ADR. When the agent revisits design decisions it cannot rely on conversational memory — the ADR is its only context for why this style was chosen and what business characteristics it was optimized for. When business drivers shift, the agent can re-run the fitness gate, detect the mismatch, and surface the replacement decision rather than silently accumulating technical debt.
