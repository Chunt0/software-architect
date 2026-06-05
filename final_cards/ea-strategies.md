# Enterprise Architecture Strategies

**Theme:** Enterprise Architecture
**Tier:** Big only

## Principle

Enterprise architecture (EA) strategy defines where standards are created and governed — ranging from fully centralized to fully distributed — and the right choice is determined by business unit autonomy, required synchronization between units, cost tolerance, and rate of change. Traditional model-first or initiative-first EA roadmaps fail because they cannot handle the volatility of a continuously changing landscape; modern EA should be incremental (small improvements toward a vision), value-driven (every transformation tied to a concrete business objective), and adaptive (systems evolve in response to change rather than chasing a fixed future state).

## When to apply

Apply when the system under development is part of a multi-business-unit or multi-domain enterprise where the agent must make or elicit decisions about: which technology/architecture/methodology/process standards apply to each domain, who owns and governs them, and whether domains need to interoperate. Trigger questions: "Do separate business units need to share data or communicate?" and "How much autonomy does each domain need?"

## Example

A large manufacturing conglomerate with two autonomous lines of business — say, commercial windows and residential windows — shares financial reporting and manufacturing systems centrally but each segment manages its own order and distribution systems. Because the segments are minimally diverse and relationships between business and IT are good, a **prescriptive strategy** (one centralized EA team imposing a single standards set) keeps costs low and maximizes reusable assets (shared security frameworks, common ADR templates, standardized data schemas). By contrast, a large international bridge consulting and software company with geographically distributed offices that are competing in a fast-changing market requires a **durable interface strategy**: each business unit governs its own stack, but a shared API/gateway contract ensures the consulting unit and the software product unit can exchange customer relationship data to enable cross-sales. Forcing the consulting and software units under a prescriptive strategy would kill the innovation and agility each unit needs to survive.

## Trade-off

| Strategy | Governance | Flexibility | Cost | Synchronization |
|---|---|---|---|---|
| Prescriptive (centralized, single standard set) | Highest; strong governance required | Lowest; one-size forces poor fit | Lowest | Full |
| Classic Alternatives (centralized, approved options menu) | High | Moderate; right tools for job within limits | Moderate (licensing + PoC time) | Full |
| Distributed (decentralized, minimal shared standards) | Hard to hold; creep toward prescriptive | High per unit | Very high | Minimal; best when units are fully autonomous |
| Durable Interface (decentralized, only integration contract shared) | Interface contract alone; hardest to change | Maximum per unit | Highest | Via gateway/API contract only |

Traditional model-driven EA (model everything first, then act) wastes time because the model is obsolete by delivery. Initiative-driven EA (model only when a project triggers it) is faster but produces no comprehensive picture and model synchronization across teams is fragile. Both fail to handle volatility. The incremental + value-driven + adaptive triad supersedes them: move toward a vision in small justified steps, and design systems that can evolve as the landscape shifts rather than targeting a fixed future state.

## Heuristic

- Match the EA strategy to business unit autonomy and synchronization need before touching technology choices.
- Fully autonomous, diverse business units with no need to share data → distributed or durable interface. Stable, low-diversity, tightly coupled units → prescriptive or classic alternatives.
- Never define "minimal enterprise standards" without a governance gate — without enforcement, distributed strategies drift back into a de-facto prescriptive one.
- Tie every EA-level architecture transformation to a concrete business value (cost, time-to-market, satisfaction) before committing; if no value can be articulated, don't do it.
- Prefer incremental improvements over big-bang future-state migrations; an ever-changing business landscape invalidates long roadmaps before they land.

## Agent-build note

When an AI agent is the sole builder, the EA strategy question reduces to: "Which standards need to be enforced uniformly across all domains, and which can vary per domain?" The agent should elicit this from the human stakeholder at project inception and capture the answer in `CLAUDE.md` as a standing constraint — otherwise the agent will silently apply its own defaults across sessions. Enforce whichever cross-domain standards are chosen through schema contracts (OpenAPI, Protobuf, or JSON Schema committed to the repo) and a Bash-run fitness gate in CI (e.g., `spectral lint` on all API specs, a schema-compatibility check before merging). This is the durable interface strategy made agent-executable: the integration contract lives as a versioned, lintable artifact the agent checks on every change, not as a convention held in team memory. For "minimally shared" enterprise standards (security policies, data classification rules), encode them as policy-as-code (OPA rules, custom lint rules) the agent runs via hook or CI gate — never as prose-only documentation the agent cannot verify. The adaptive approach maps naturally to agent-built systems: design domain boundaries wide enough that the agent can evolve internals without crossing them, and make the inter-domain contracts the only thing that requires coordinated change.
