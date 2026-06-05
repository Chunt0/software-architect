# The Role of a Software Architect

**Theme:** The Architect Role & Soft Skills
**Tier:** All tiers

## Principle

The architect role is a structured loop of seven interdependent activities: identify architectural characteristics (ilities / non-functional quality attributes), select or re-validate an architecture style, define and refine architectural components (the building blocks of a service), analyze trade-offs, make and document decisions, govern compliance with those decisions, and guide implementation. The first law of software architecture — everything is a trade-off — governs all of them.

## When to apply

Apply this framing at the start of a new system, when re-entering a codebase after a gap, when the business context has shifted (new scale targets, new deployment environment, new compliance requirements), or whenever accumulated decisions have never been written down. It is also the right checklist when a codebase feels "drifting" — components undefined, characteristics unquantified, decisions implicit.

## Example

An agent bootstrapping a data pipeline service should open by querying the human stakeholder for the top three architectural characteristics (e.g., throughput, recoverability, cost). It then selects an architecture style — event-driven if throughput dominates, pipeline if order and auditability matter — and documents that choice as an ADR (Architecture Decision Record) in `/docs/adr/`. It defines the component breakdown (ingest, transform, publish, dead-letter) and writes a fitness function (e.g., an ArchUnit or custom Bash script) that fails CI if a component imports across a forbidden boundary. Six months later when cloud migration is proposed, the agent re-validates: the style chosen for on-prem batch may no longer suit serverless event triggers, and a new ADR supersedes the old one.

## Trade-off

Doing all seven activities rigorously takes time and produces governance overhead. Skipping trade-off analysis produces fast early decisions that calcify into expensive constraints. Skipping documentation means intent is invisible to the next session. Skipping compliance governance means the architecture decays silently. The real trade-off is upfront discipline against downstream rework cost — the bigger the system and the longer its life, the more the upfront investment pays.

## Heuristic

- **Small (homelab/local):** Document characteristics and one ADR for the key style choice. Skip formal fitness functions; a single lint rule or module boundary guard is sufficient.
- **Medium (POC/internal/small-audience):** All seven activities, but lightweight: one-paragraph ADRs, fitness functions as simple CI Bash assertions, characteristics listed in CLAUDE.md.
- **Big (enterprise):** Full rigor: quantified characteristics with SLA numbers, versioned ADRs, automated fitness functions (ArchUnit, NetArchTest, custom gates) in CI, component ownership mapped in CODEOWNERS, periodic style re-validation triggered by roadmap reviews.

## Agent-build note

For an AI coding agent, "leading and guiding development teams" collapses to a single interaction: eliciting decisions from the human stakeholder and encoding them as durable, machine-readable constraints. Each of the seven activities maps to a concrete agent action:

1. **Identify characteristics** — ask the stakeholder explicitly; record answers in `CLAUDE.md` under a `## Architectural Characteristics` heading so every session has them in context.
2. **Select/validate style** — write an ADR; the agent can grep `/docs/adr/` at session start to recover rationale without re-asking.
3. **Define components** — enforce via directory structure and import-boundary lint rules the agent runs with `npx eslint --rule` or `mvn verify`; greppable names like `ingest/`, `transform/`, `publish/` reduce search overhead.
4. **Analyze trade-offs** — record the losing option and why in the ADR; agents forget context between sessions, so the rejected path must be written down or it will be re-explored wastefully.
5. **Make and document decisions** — ADRs in the repo are agent memory with double value: they inform the current agent and survive model upgrades.
6. **Govern compliance** — automate as fitness-function gates in CI (Bash scripts, ArchUnit, custom checks); an agent cannot rely on remembering a convention, so the gate must enforce it mechanically.
7. **Guide implementation** — the agent self-guides by reading the ADRs and characteristics it recorded; a `CLAUDE.md` section `## Architecture Guardrails` listing forbidden patterns (e.g., "never call DB directly from API layer") acts as persistent coaching.
