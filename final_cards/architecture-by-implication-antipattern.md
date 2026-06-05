# Architecture by Implication Anti-Pattern

**Theme:** Anti-Patterns
**Tier:** All tiers

## Principle

Starting development without explicitly deciding architecture means architecture is implied by default — it doesn't disappear, it just forms by accident. Seemingly "minor" decisions such as sync vs. async communication, monolith vs. distributed deployment, and orchestration vs. choreography each carry architectural trade-offs that silently determine whether the system meets its quality requirements. The structure of the system will fail even when its functionality works.

## When to apply

Reach for this card whenever a system is being scoped or bootstrapped and no explicit architecture decision has been recorded. The trigger is the phrase "we can just start coding and figure out the structure later" — or the equivalent: a codebase where every structural decision was made at the file level without reference to system-level constraints (elasticity, availability, throughput, responsiveness). Also triggers when reviewing a PR that makes a cross-cutting communication or deployment choice without citing a prior architectural decision.

## Example

A team builds a retail order-management service. Without an architecture phase, developers default to synchronous REST calls between every service because it's the simplest thing. Six months later, load spikes expose that synchronous chains collapse availability and kill throughput — the exact characteristics a retail system needs most. Switching to async messaging at that point requires rewiring every service boundary. The functionality always worked; the structure was wrong from day one because no one asked "what elasticity and availability stars does this need?" before choosing the communication style.

## Trade-off

Skipping an architecture phase saves time upfront and avoids "analysis paralysis" for truly small systems. The cost: every structural characteristic — elasticity, scalability, availability, responsiveness — is determined by accident rather than intent, and correcting it later requires expensive cross-cutting rework rather than targeted change. This sits on a spectrum: a youth soccer registration site (doghouse) genuinely needs no formal architecture; a finance or retail platform (skyscraper) absolutely does. The risk-driven model from George Fairbanks's *Just Enough Software Architecture* provides a calibration tool: the amount of architecture needed is proportional to the risk of getting structural decisions wrong.

## Heuristic

**Small (homelab/local, doghouse-scale):** Skip formal architecture — lightweight decisions made in a CLAUDE.md "Architecture Decisions" section are sufficient. Document the one or two load-bearing choices (e.g., "monolith, single process, no async").

**Medium (POC/internal/small-audience):** Record explicit decisions for any cross-cutting choice — communication style, deployment unit, data ownership — before writing the first service boundary. One ADR per structural choice is sufficient; unrecorded implied decisions are the debt.

**Big (enterprise, skyscraper-scale):** Full architecture phase is non-negotiable. Each architectural characteristic (elasticity, availability, throughput, responsiveness) must be rated, then mapped to style and communication trade-offs before implementation begins. Implied architecture at this scale directly causes system failure under load.

## Agent-build note

The anti-pattern is acutely dangerous for agent-built systems. An agent starts a new session with no memory of prior structural intent — it will re-derive architecture from whatever code patterns it sees, which means implied architecture compounds across sessions. Counter this with two concrete mechanisms: (1) Write explicit architectural decisions into CLAUDE.md under a dedicated "Architecture Decisions" section so every session begins with structural intent as context, not inference. (2) Encode load-bearing structural constraints as fitness functions run via Bash gates in CI — for example, a script that fails if a new synchronous HTTP call crosses a service boundary that was designated async-only. Greppable convention markers (e.g., `// ARCH: async-boundary`) let the agent locate and respect structural seams without needing to reconstruct intent from code shape alone.
