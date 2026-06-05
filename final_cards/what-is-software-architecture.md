# What is Software Architecture

**Theme:** The Architect Role & Soft Skills
**Tier:** All tiers

## Principle

Software architecture is not merely a style label (e.g., "we use microservices"). It is the intersection of four dimensions: structure (the architectural style), architecture characteristics (the "-ilities" — availability, testability, scalability, etc.), architecture decisions (explicit rules that constrain implementation), and architectural components (the building blocks, their interfaces, and their dependencies). All four must be specified before the architecture is meaningful.

## When to apply

Apply this four-dimension framework at the start of any new system or significant feature. The concrete trigger is any moment someone asks "what does this system look like?" and the honest answer is only a style name — e.g., "we use microservices." That answer describes only the structure dimension; the other three dimensions remain undefined and the architecture is not yet specified.

## Example

An agent scaffolds a new service and labels it "event-driven microservices." That names the structure dimension only. Without capturing the characteristics (e.g., high availability, eventual consistency tolerated), the decisions (e.g., no service may query another service's database directly), and the components (order-service, payment-service, notification-service with their contracts), the agent has no actionable basis for the dozens of implementation choices that follow — queue durability, retry policy, schema ownership, deployment boundary. Each omitted dimension leaves a gap that surfaces later as a contradictory change or a regression.

## Trade-off

Being explicit about all four dimensions takes upfront time and produces artifacts (ADRs, CLAUDE.md entries, schema files) that must be kept current. The competing force is speed: skipping the dimensions gets code written faster in the short term. The failure mode is that the structure dimension is treated as the whole architecture, and every subsequent agent session rediscovers constraints from scratch, leading to drift, inconsistency, and a system that is hard to reason about even at small scale.

## Heuristic

Small: capture all four dimensions in CLAUDE.md as a single short block — a style name, three to five "-ility" priorities, two to four key decisions as bullet rules, and a component list with owners. Medium: promote decisions to ADR files and encode critical decisions as lint rules or schema constraints. Big: all four dimensions are enforced gates (fitness functions, contract tests, architectural linting via ArchUnit or equivalent) that the agent runs in CI; the CLAUDE.md references the gates rather than restating the rules.

## Agent-build note

For an AI agent, the four-dimension framework is primarily a structured elicitation checklist to drive a focused conversation with the human stakeholder before any code is written. The agent should write the answers directly into CLAUDE.md under a clearly labeled `## Architecture` section so they survive session boundaries. Architecture decisions specifically should be converted into enforced mechanisms — TypeScript types, Zod schemas, ESLint rules, or Bash-run fitness-function scripts in CI — rather than left as prose, because the agent cannot rely on recalling prose conventions across sessions. Greppability matters: name components and characteristics consistently so the agent can `grep` for them across the repo to verify decisions are being honored.
