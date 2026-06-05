# ADRs & Architecture Stories

**Theme:** Decisions & Governance
**Tier:** All tiers

## Principle

Every architecturally significant decision — one that affects overall style, quality characteristics (the "-ilities"), service/component dependencies, APIs, or construction techniques — deserves a short, numbered text file recording what was decided, why, what alternatives were rejected, and what consequences follow. When that decision requires structural change to the running system, pair the ADR (architecture decision record) with an architecture story: a story-card-format artifact that makes the decision actionable in iteration planning. The ADR documents and justifies the decision; the architecture story schedules and implements it.

## When to apply

Write an ADR whenever a decision: (a) changes the overall architectural style or topology; (b) picks between two or more meaningful alternatives (cost of reversal is non-trivial); (c) carries consequences a future reader would need to understand to maintain the system safely; or (d) would otherwise be invisible — embedded in code, lost when a team member leaves, or just "the way it's always been." For existing systems, write an ADR retroactively whenever you encounter a structural choice you cannot explain — either to document the discovered rationale or to record a proposed change to it.

Write an architecture story whenever an accepted ADR requires code changes: breaking up a service, altering a database schema, adding a shared library, migrating a deployment unit. Frame it as "As an architect, I need to [action from the ADR decision] to [justification from the ADR justification section]." Put the ADR reference number on the card; put the implementation constraints (from the ADR's consequences section) in the conditions of satisfaction on the back.

## Example

A payment service accepts credit card, PayPal, and gift card; plans exist to add reward points, Apple Pay, and World Pay, with frequent changes expected to gift-card and reward-point rules. ADR-033 ("Separate services for each payment type") records: context — single service, high change frequency, three payment types today; decision — "We will use separate services for each payment type" (exact, affirmative phrasing); justification — better extensibility and agility, isolated deployability per payment type; consequences — existing payment database must be split into separate schemas (tables are already segregated by type, no shared tables, low effort), shared code moves to a custom library. Status is "accepted."

The corresponding architecture story reads: "As an architect, I need to break apart the existing single payment service into separate services, one for each payment type, to increase architectural extensibility and agility when adding and modifying payment types. Ref: ADR-033." The conditions of satisfaction on the back list: each service gets its own schema, new API endpoints are created, common code moves to a shared library. The story goes into the sprint backlog; the ADR stays in the repo as immutable history.

For an existing system — a student testing platform in place for five years — this same flow applies retroactively: ask why questions and answers are in separate databases (discovered reason: answer keys are only reachable by the autograder, which has no network path from students — a security decision). Write the ADR to document that rationale. If no rationale can be found, write an ADR proposing consolidation, see if it is challenged, then write an architecture story if the change proceeds.

## Trade-off

**ADR vs. no documentation:** Without ADRs, rationale is lost when people leave; future architects repeat debates or undo sound decisions. Cost of ADRs: a few minutes per significant decision; the constraint that each file covers exactly one decision (which forces clarity). The alternative — a single "architecture document" — collapses under the weight of superseded decisions and becomes untrustworthy.

**Superseding vs. mutating:** When a decision is reversed, do not edit the old ADR. Create a new ADR that supersedes it (use `adr new -s <old-number>`) and mark the old one "superseded by ADR-N." History is preserved; the current decision is unambiguous.

**Architecture story vs. technical debt story:** Technical debt stories are about cleaning up source code — refactoring a class. Architecture stories are about structural changes that serve a business driver (extensibility, fault tolerance, scalability). Calling a service-split a "tech debt story" invites product owners to defer it indefinitely; calling it an architecture story with an explicit business justification opens it to proper negotiation and sprint inclusion.

**Over-granularity in existing systems:** Starting ADRs on an existing system with maximum coverage is counterproductive. Begin with major structural decisions — why certain services are separated, why a database topology was chosen — and layer in finer-grained ADRs as decisions are made or changed. Completeness is a goal, not a prerequisite.

## Heuristic

One ADR per decision, never per system. Affirmative voice in the decision section: "We will…" not "We should consider…"

**When to supersede vs. amend:** Never amend a closed ADR. Create a superseding ADR. The old record is historical evidence; the new record is the current truth.

**Small (homelab/local):** A flat `/docs/decisions/` directory with numbered Markdown files is sufficient. Tooling (adr-tools CLI) is optional. Even two or three ADRs covering the major style choice and a key trade-off pay for themselves when you return to the project months later.

**Medium (POC/internal):** Use adr-tools or an equivalent CLI to enforce sequential numbering and auto-link superseded records. Store ADRs in the repo alongside code. Add architecture stories to the backlog as first-class items, with explicit ADR references.

**Big (enterprise):** Full ADR practice with status lifecycle (proposed → RFC (request for comment) → accepted/superseded), architecture review board approval tracked in the metadata section, and fitness function references in a "measurements" section of each ADR. Architecture epics map to one or more ADRs; architecture stories reference the parent epic. Large structural decisions generate epics that fan out into multiple architecture stories, all linked back to the ADR.

## Agent-build note

ADRs are doubly valuable for agent-built systems because the agent has no persistent memory across sessions — the repo is its only long-term brain. An ADR is not documentation for absent humans; it is structured context the agent can grep and read to reconstruct intent before making a change.

Concrete Claude Code implementation:

1. **CLAUDE.md index entry:** Maintain a table in CLAUDE.md of the form `| ADR-N | short title | status | affected component |`. The agent reads this at session start to know which decisions govern the system without scanning every ADR file. A consistent file naming convention (`adr-NNN-slug.md` under `/docs/decisions/`) makes all ADRs greppable by number, slug, or affected component.

2. **Affirmative decision as a grep target:** Because the decision section always starts with "We will…", the agent can run `grep -r "We will" docs/decisions/` to extract the current set of accepted decisions in seconds, without reading full context for every file.

3. **Enforced supersession, not deletion:** The agent's tendency to simplify can lead it to delete or overwrite ADRs when asked to "update" a decision. Add a lint rule or pre-commit hook that prevents any edit to an ADR whose status is "accepted" — forcing the agent to create a new superseding record instead.

4. **Architecture story as a bounded work unit:** An architecture story defines a single structural change with explicit conditions of satisfaction. This is the right granularity for an agent subagent or a well-scoped session: the agent reads the story card (and the referenced ADR for full context), executes the change, and verifies the conditions of satisfaction. Large ADRs that would produce multi-sprint human epics should fan out into multiple architecture stories, each runnable as a discrete agent task.

5. **Measurements/fitness-function section:** Add a measurements section to each ADR describing how compliance will be verified. For agent-built systems, this section should reference a runnable Bash command or CI gate (e.g., `bash scripts/check-payment-schemas.sh`) that the agent can execute to confirm the architectural invariant holds after any change in the affected area.

6. **Retroactive ADRs unlock refactoring:** When the agent encounters a structural pattern it cannot explain (separate databases, an unexpected service boundary), the correct action before changing it is to generate a draft ADR proposing the change and commit it for review — not to silently refactor. This prevents the agent from undoing deliberate, justified decisions it happened not to encounter in the current session context.
