# Architecture Roadmaps

**Theme:** Enterprise Architecture
**Tier:** Big only

## Principle

An architecture roadmap sequences the transformation of a large system or enterprise into named iterations, each producing concrete projects across all relevant segments (applications, services, or domains). Three interlocked models — iteration, portfolio, and prioritization — must stay in sync: changing any one forces updates to the other two, much like meshed cogs.

## When to apply

Use this when the agent is driving a large, multi-phase migration or modernization effort whose scope spans multiple bounded domains (e.g., moving a monolith to services, consolidating a data estate, replacing a core platform). The signal is that no single refactor PR closes the gap — you need a sequenced multi-iteration plan with interdependent projects, budget/scope sizing, and explicit priority ordering before coding begins.

## Example

An agent is tasked with migrating a legacy order-management monolith to an event-driven architecture across five bounded domains. The **iteration model** maps three named iterations — "Strangler Seams," "Domain Events," "Decommission Legacy" — each iteration listing which domain segments change and which projects that entails. The **portfolio model** classifies each project using the quadrant: a single-service extraction touching only the inventory domain is a non-decisive battle (tactical, localized — fast, cheap, low risk); rerouting all inter-domain synchronous calls to an event broker is a decisive battle (tactical, enterprise-wide — larger, medium risk); a multi-year replacement of the entire fulfillment engine is an invasion (strategic, enterprise-wide — bet-the-farm risk). The **prioritization model** then repositions projects within the iteration grid — high-priority items toward the upper-left corner — while respecting dependency chains (a project with two unresolved upstream dependencies cannot be moved forward even if it is critical).

## Trade-off

The consolidated roadmap approach (one diagram covering all transformation dimensions) gives a holistic view of cross-dimension dependencies and makes slip-impact visible, but the diagram becomes very complex and requires coordinated authorship across technology, process, and organizational dimensions. The context-based approach (one roadmap per dimension: technology, business workflow, organizational change) produces simpler, audience-targeted documents but makes cross-dimension coordination harder and synchronization errors more likely. A balanced project portfolio is the goal: too many non-decisive battles means only firefighting with no strategic progress; too many invasion-class projects means extreme risk concentration and likely project collapse.

Staging iterations (those that enable future iterations but deliver no direct business value, such as standing up a messaging infrastructure) should be minimized; fold them into adjacent value-delivering iterations wherever possible.

## Heuristic

- Name every iteration, not just number it — "Strangler Seams" communicates intent; "Iteration 2" does not.
- Keep iterations small enough to reduce risk and large enough to demonstrate business value at completion.
- Classify every project into the 2x2 quadrant (tactical vs. strategic × localized vs. enterprise-wide) before sizing or scheduling; the classification drives risk, duration, and staffing expectations.
- Blockade projects (strategic, localized) are the first to be defunded when a decisive battle (tactical, enterprise-wide) demands resources — identify them explicitly so they can be consciously traded off.
- Enforce the dependency rule in the prioritization model: never move a project to an earlier iteration unless all of its dependencies are also moved or already complete.

## Agent-build note

For an AI agent in Claude Code, the roadmap is not a presentation artifact — it is operational state that drives what the agent works on next. Store it as a machine-readable artifact (e.g., a YAML or JSON file in the repo) rather than a Visio diagram so the agent can grep and parse it without vision tools. Encode the three models explicitly:

- **Iteration model** as a YAML list of named iterations, each with a `segments` map and a `projects` list including `depends_on` fields.
- **Portfolio model** as a project registry with `classification` (non-decisive-battle | decisive-battle | blockade | invasion), `size`, and `cost_band` fields.
- **Prioritization model** as a `priority` field (high | medium | low) and an `iteration_assigned` field; a Bash fitness gate can assert no project is assigned to an iteration before its dependencies.

Add a CLAUDE.md section that records the current active iteration, the roadmap file path, and the rule "do not start a project until all `depends_on` projects are marked `status: done`." Run a Bash gate in CI that parses the roadmap file and fails if any dependency ordering or classification field is missing, keeping the cog-sync invariant enforced mechanically rather than by convention.
