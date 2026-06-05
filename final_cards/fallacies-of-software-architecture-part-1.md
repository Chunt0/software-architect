# Fallacies of Software Architecture (Part 1)

**Theme:** The Architect Role & Soft Skills
**Tier:** All tiers

## Principle

Three pervasive false beliefs undermine sound architecture work: (1) architects don't write code, (2) there is a perfect solution to every problem, and (3) architects make decisions unchallenged. The truth is: architects stay hands-on through proof-of-concept code and fitness functions; every architectural choice is a trade-off, so the goal is the least-worst solution, not the perfect one; and virtually every significant architectural decision will face pushback from stakeholders, developers, or peer architects.

## When to apply

Reach for these three corrections at three distinct moments: (1) when scoping what hands-on work belongs in the architecture role (POC, debt paydown, fitness functions); (2) when you find yourself waiting to decide until a "perfect" option appears rather than comparing concrete trade-offs now; and (3) before communicating a significant structural decision — specifically when the decision forces change on other components or teams and resistance is predictable.

## Example

A CRM system is accessed directly by a dozen other applications, creating security gaps (PII exposed to systems that shouldn't see it), near-impossible schema changes during mergers, and SLA (service level agreement) violations from uncontrolled reporting queries. The architect's correct fix is to enforce application silos: only the owning CRM can query the CRM database; everyone else calls a defined API. This resolves all three problems. Yet every dependent system immediately objects: they must change their data-access code, agree on a remote protocol (REST, messaging), and figure out how to pull report-volume data through an API. The decision is architecturally sound and the least-worst option — but it is not perfect, and it will be challenged. The architect who believed decision-making was unchallenged will be blindsided; the one who anticipated pushback and prepared the trade-off case will not.

## Trade-off

**Hands-on coding vs. becoming a bottleneck:** Architects who own critical-path code delay the team when pulled away. The balance: contribute to lower-criticality features, pay down technical debt, investigate production outages, and write fitness functions (architectural tests) — staying fluent in the codebase without blocking delivery.

**Perfect solution vs. least-worst:** Searching for the perfect solution is analysis paralysis in disguise. Every choice sacrifices something — performance for security, simplicity for extensibility. The cost of chasing perfection is decision latency and missed delivery windows; the cost of accepting least-worst is that you must clearly communicate what you gave up and why.

**Unchallenged developer decisions vs. challenged architect decisions:** A developer choosing a design pattern affects their own class file; no one objects. An architect enforcing a database ownership boundary forces change on every connected system. The blast radius of architectural decisions is why they attract scrutiny. Designing for justifiability — clear trade-off reasoning, visible fitness criteria — reduces the cost of that scrutiny.

## Heuristic

When evaluating options, stop asking "which is perfect?" and ask "which trade-offs can we live with?" Document that reasoning so it is recoverable later.

**Small (homelab/local):** Write POC code before committing to a library or topology; keep it production-quality because it will become the reference. No stakeholder negotiation needed, but capture the trade-off reasoning in a comment or ADR so you can re-derive intent in a future session.

**Medium (POC/internal):** Anticipate that a structural boundary decision (ownership, API contracts, access control) will need to be justified to at least one other stakeholder. Prepare a one-paragraph trade-off summary before announcing the decision.

**Big (enterprise):** Expect formal challenge from stakeholders (cost, timeline), peer architects (alternative approaches), and developers (implementation burden). Build the trade-off case into the ADR before socializing; frame the decision as "least-worst given these constraints" and make the constraints explicit.

## Agent-build note

For an AI coding agent as sole builder, the human-team dynamics of fallacy 3 (challenges from stakeholders/developers/other architects) collapse to a single concern: the one human stakeholder may challenge or override architectural decisions, and the agent needs enough documented rationale to support that conversation.

The more operationally relevant recasts are:

**Fallacy 1 (architects don't write code):** Fully dissolves — the agent IS the coder. The relevant residue is the bottleneck risk: the agent should never put itself in a position where a long-running architectural change blocks quick delivery of other features. Prefer bounded, sequenced changes with verifiable fitness gates over sprawling refactors.

**Fallacy 2 (perfect solution exists):** Heightened for agents. The agent has no persistent memory across sessions, so if it defers a decision pending a "perfect" option, that context is lost. Prefer committing to the least-worst choice, recording the trade-off reasoning in CLAUDE.md or an inline comment greppable by future sessions (e.g., `# ARCH-DECISION: chose REST over messaging here because ...`), and moving on.

**Fitness functions as the hands-on coding equivalent:** Fitness functions (architectural tests using tools like ArchUnit, NetArcTest, TSArc, or custom Bash scripts) are the best way for an architect to stay hands-on without becoming a bottleneck. For a Claude Code agent this is doubly valuable: fitness functions are runnable CI gates the agent can execute after any change to verify architectural invariants hold (e.g., `bash scripts/check-db-ownership.sh` asserting no service except the owner queries the CRM schema). Store these scripts in a discoverable location (`scripts/arch/`) and reference them in CLAUDE.md so the agent re-runs them across sessions without needing to rediscover them.

**POC code quality:** When the agent writes exploratory/POC code, it should write it at production quality — it will likely end up committed as a reference implementation and be read in future sessions where context about its provisional status is absent.
