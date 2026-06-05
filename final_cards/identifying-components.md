# Identifying Components (Actor-Action & Workflow; avoid Entity Trap)

**Theme:** Components & Modeling
**Tier:** All tiers

## Principle

Derive architectural components from *what the system does* — its workflows and actors' actions — not from the domain entities it stores. Naming a component after a noun (Customer Manager, Ticket Handler) signals the Entity Trap: a dumping ground with no clear responsibility and a name that tells you nothing. A self-describing, action-oriented name (Ticket Creation, Customer Notification, Survey Receiver) is both a design goal and a litmus test.

## When to apply

Apply at the start of any new system or major feature when you need to identify an initial set of logical components (the "naive architecture" — first draft) and have few or no requirements yet. The clearest trigger: you find yourself naming a component with words like *manager*, *handler*, *controller*, *supervisor*, *engine*, *coordinator*, *processor*, or *helper*. Stop, back up, and switch approaches.

## Example

Using the SysOps Squad trouble-ticket system: the Entity Trap produces three components — Customer Manager, Ticket Manager, Expert Manager — none of which describes what it actually does, and Ticket Manager becomes a catch-all for creation, assignment, routing, notification, survey sending, and survey receipt. Applying the **Workflow Approach** instead, walk the happy-path flow (register → create ticket → assign → route → notify → complete → send survey → receive survey) and ask, for each step, whether an existing component can own it; if not, create one. This yields: Customer Registration, Ticket Creation, Ticket Assignment, Ticket Routing, Customer Notification, Ticket Completion, Survey Sender, Survey Receiver. Applying the **Actor-Action Approach** instead, enumerate actors (Customer, Field Expert, System) and each actor's plausible actions, then map actions to components — multiple related actions (create profile, update profile) can collapse into one component (Customer Profile). Both approaches converge on the same domain groupings: Customer, Ticketing, Survey.

## Trade-off

The Workflow and Actor-Action approaches produce an intentionally incomplete and mutable first draft. Components will be split when they grow too large, merged when they are too thin (one or two classes), and added as new requirements arrive — this is expected, not a failure. The Entity Trap feels faster upfront (one component per noun) but creates hard-to-decompose monoliths and makes it impossible to assign clear ownership or SLOs. If you genuinely need only CRUD scaffolding — no meaningful workflows, no distinct actions — the Entity Trap is not a trap at all; it is simply the right answer.

## Heuristic

**Naming litmus test (all tiers):** Challenge every component name with "What does it do?" If the answer is circular ("it manages tickets") or vague, rename or redesign.

**Small (homelab/local):** One or two workflows cover the whole system — run through the workflow steps once; map to 3–6 components; skip domain grouping unless it emerges naturally.

**Medium (POC/internal/small-audience):** Use the Workflow Approach as the primary driver; supplement with Actor-Action if the system has multiple distinct user roles. Expect one round of component splits/merges when first real requirements land.

**Big (enterprise):** Use both approaches in parallel as cross-checks; align domain groupings (Customer, Ticketing, Survey) with bounded contexts (DDD) and service ownership boundaries. Treat the naive architecture as the input to an explicit architecture kata exercise before committing to deployment units.

## Agent-build note

The Entity Trap is especially dangerous for an AI agent because vague "manager" components destroy greppability: the agent cannot determine what code to read or edit without scanning the entire component. Self-describing, action-named components (e.g., `ticket-creation/`, `survey-sender/`) make the agent's grep/search reliable and contain the blast radius of any change to a bounded module.

Encode the naming litmus test as a lint rule or a CI fitness function — for example, a Bash gate in CLAUDE.md that fails if any module directory or top-level export matches `/[Mm]anager|[Hh]andler|[Hh]elper|[Pp]rocessor|[Ee]ngine|[Cc]ontroller$/`. Because the agent forgets conventions across sessions, the gate must be enforced mechanically, not remembered. Record the initial naive architecture and its rationale in CLAUDE.md (or an ADR) so the agent can reconstruct component intent when iterating; without this, the agent may re-derive the wrong component boundaries from code shape alone.
