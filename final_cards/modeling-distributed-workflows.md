# Modeling Distributed Workflows with the Business Automation Model

**Theme:** Components & Modeling
**Tier:** All tiers

## Principle

The Business Automation Model (BAM) overlays a business workflow onto an enterprise system map to make service responsibilities, inter-service coupling, and workflow gaps visible in a single artifact. By reading which service "owns" each workflow step, you can spot missing services, duplicated responsibilities, and unnecessary inter-service calls before writing a line of code.

## When to apply

Reach for a BAM when designing or auditing a distributed system — microservices, service-based, or event-driven — where multiple services collaborate to execute a multi-step business process and it is unclear which service is responsible for each step, which services communicate with one another, or whether any step lacks a service owner at all.

## Example

A stock-trading system must validate a trade, run pre-trade compliance, route the order to a trader, assign a block, recommend a broker, and create a placement. Drawing the BAM as a grid — rows are services (Trade UI, Order Validation, Pre-Trade Compliance, Trade Router, Order Blocking, Broker Service, Placement Service), columns are workflow steps — immediately shows that Order Validation and Pre-Trade Compliance share a direct inter-service call (the only tight coupling in the graph), while Placement, Trade Router, and Broker Service are effectively standalone. If no existing service had "route order" as a natural fit, the BAM would expose that gap as a blank cell, signaling that a new service must be created. The model also surfaces that several workflow steps (accept trade, select broker, place trade) are manual UI actions, confirming where full automation ends.

## Trade-off

The BAM adds upfront modeling work — it requires assembling both a business workflow and an enterprise system inventory before any grid can be drawn, which feels heavyweight when the domain is new or unstable. The real cost is maintenance: every time a new workflow step or service is added, the grid must be updated or it becomes misleading. It does not prescribe *how* services communicate (synchronous REST, async events, choreography vs. orchestration); that decision remains separate. The benefit — explicit coupling visibility — pays back most on complex workflows where invisible coupling is the dominant failure mode.

## Heuristic

- **Small (homelab/local):** Skip the formal grid; a single annotated diagram or a CLAUDE.md workflow table is enough when the whole system fits in one deployment unit.
- **Medium (POC/internal/small-audience):** Draw the BAM once at the start of the project, or when adding a second service boundary. Keep it as a Markdown table or diagram in the repo so it can be read and updated without tooling.
- **Big (enterprise/microservices at scale):** Maintain the BAM as a living artifact checked into the repo alongside ADRs. Gate service additions on a BAM update — any new service or workflow step must be reflected in the grid before the PR merges.

## Agent-build note

For an agent working across a distributed system, the BAM's grid structure maps directly to greppable artifacts: store it as a Markdown table in `CLAUDE.md` or a dedicated `docs/bam-<workflow-name>.md`. Each row (service name) and column (workflow step) should use the exact same identifiers used in code — service class names, topic names, endpoint prefixes — so the agent can grep from the BAM entry to the implementation in one step. When a new service or workflow step is scaffolded, a pre-commit hook or CI fitness gate can assert that the BAM table has a corresponding entry, enforcing the invariant without relying on the agent remembering to update it across sessions. Because the agent is weak at inferring global coupling from scattered files, the BAM's explicit coupling cells ("Order Validation → Pre-Trade Compliance") are high-value agent context: they encode intent that would otherwise require reading every service to reconstruct.
