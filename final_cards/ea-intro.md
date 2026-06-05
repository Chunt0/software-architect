# What Enterprise Architecture Is (and Why It Fails)

**Theme:** Enterprise Architecture
**Tier:** Big only

## Principle
Enterprise Architecture (EA) is the planning and design layer that bridges a business's strategic goals against its current IT capabilities — its sole purpose is to facilitate change by producing a consolidated roadmap that closes that gap. EA fails not from lack of modeling effort but from communication breakdown: artifacts become shelfware, silos prevent feedback from reaching the architects who need it, and value never gets demonstrated in stakeholder-legible terms. Lean modeling — storing lists and relationships in a queryable store rather than static diagrams — keeps the model alive by making it maintainable rather than decorative.

## When to apply
Apply when the system spans multiple domains, platforms, or business functions that each have their own change cadence and ownership — i.e., when a single-service or single-team architecture decision is insufficient because business goals require coordinating changes across accounting, order management, data warehousing, infrastructure, and similar heterogeneous capabilities simultaneously. The trigger is a recognized gap: the business has a strategic goal (e.g., become the top online insurer) and the current IT portfolio cannot serve it without cross-cutting structural change.

## Example
A business stakeholder tells EA "we need to fully automate the order-entry process." EA analyzes the gap between that goal and current IT capabilities, produces a roadmap whose elements become discrete projects, and hands those projects to application architects who own the system-level details. Each application architect sees only one project slice; EA's consolidated roadmap is what ensures the projects are sequenced so no team does rework. The lean-modeling complement: instead of maintaining static diagrams of all affected systems, a relational store tracks `applications → business_functions → data_stores` relationships so the query "which applications are responsible for order entry?" returns a live answer — not a diagram last updated two quarters ago. A secondary metric check: if the business goal is "become the #1 online insurer" (currently ranked 10th), EA tracks rank progression (#8, #6…) as the KPI proving value — not diagrams produced.

## Trade-off
Heavy EA produces detailed roadmaps and governance artifacts that become obsolete the moment implementation diverges from plan; the cost is diagram maintenance overhead and shelfware risk. Lean modeling trades visual completeness for queryability — you get precise impact-analysis queries but lose the at-a-glance cross-domain picture some stakeholders want. Skipping EA entirely leaves each application team optimizing locally, which compounds integration debt and produces capability mismatches (IT builds what it can build, not what the business needs). The sweet spot: minimum viable governance — lightweight roadmaps kept in version control, lean-model data in a relational store, metrics that track business KPIs (e.g., market-rank progression) rather than architecture-internal artifacts.

## Heuristic
- The output of EA is a **roadmap**, not a diagram library; if your deliverable is not actionable sequenced projects, it is not EA.
- If any stakeholder asks "what does EA actually do?", treat it as a system warning — value is not being communicated, not a stakeholder failure.
- Prefer **queryable lists over drawn diagrams**: a relational or structured store that answers "which apps use DB2?" or "who is impacted if billing changes?" is worth more than any static architecture diagram.
- Communicate progress via **business KPIs** (rank, cost reduction, automation rate), not architecture milestones — the business measures outcomes, not diagrams produced.
- Silo = decay: if information flows are unidirectional (business → EA → dev), the model will drift from reality; enforce bi-directional feedback at every boundary.

## Agent-build note
For an AI agent as sole builder, the human-stakeholder communication problem in the source lessons recasts as a **context-retrieval and elicitation problem**. Specifically:

- **Gap analysis is agent-initiated.** At the start of any cross-cutting initiative, the agent should query `CLAUDE.md` for the stated business goal, then grep the codebase for all affected services and schemas. The gap between goal and current capability must be made explicit in a written ADR before generating code, not discovered mid-implementation.
- **Lean modeling maps directly to structured metadata.** Instead of diagrams, maintain a machine-readable inventory file (e.g., `architecture/lean-model.json` or a SQLite store) with lists: services, data stores, business functions, and their join relationships. The agent can query this file to answer impact questions ("which services own order-entry data?") without reading every module.
- **Roadmaps live in `CLAUDE.md` as sequenced milestones** with completion status. Each milestone should be a Bash-runnable gate (e.g., `make ea-gate-1`) that the agent can verify before proceeding to the next phase. This is the agent-native equivalent of a consolidated roadmap.
- **Shelfware prevention:** Any artifact the agent cannot read and execute is shelfware. Diagrams in image files are agent-opaque; prefer structured text, ADRs, and schema files the agent can `grep`. EA governance maps to CI fitness-function gates (lint, schema-validation, contract tests) — not review-board approval.
- **Stakeholder elicitation:** When a business goal is vague (e.g., "improve performance"), the agent must ask the human stakeholder 2-3 scoped questions before writing a roadmap — mirroring the warning that EA fails when architects don't understand the business. Store the clarified goal verbatim in `CLAUDE.md` as the authoritative intent anchor for the session and future sessions.
