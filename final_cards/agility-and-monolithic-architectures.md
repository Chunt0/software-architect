# Agility and Monolithic Architectures

**Theme:** Architecture Styles
**Tier:** All tiers

## Principle

Monolithic architectures win on *initial build cost and simplicity* but lose on *architectural agility* (the ability to respond quickly to ongoing change). These are separate concerns: tight time or budget constraints favor starting monolithic, while long-term speed-to-market for features, fixes, and deployments favors distributed styles. Conflating them is the source of most confusion about when to use a monolith.

## When to apply

Reach for this card whenever choosing between a monolithic and a distributed architecture style — especially at project start, during a "do we migrate?" conversation, or when a system is slowing down under change pressure. The trigger is any of: "we have a tight deadline or small budget" (favors monolith), or "changes are taking weeks to ship because of regression cycles and coordination" (signals the monolith's agility ceiling has been hit).

## Example

A startup builds an internal operations tool as a modular monolith. Initial delivery is fast and cheap: no fallacies of distributed computing to navigate, no decisions about service granularity, no contract versioning, no workflow orchestration (orchestration vs. choreography), no distributed data strategy. Six months later the team wants to ship small fixes daily, but every change touches a shared codebase, triggers a full regression suite, and goes through a code-freeze/release cycle. The deployment scope equals the test scope equals the entire system — deployability and testability (ease and completeness) degrade together. That is the agility cost materializing. A service-isolated change in a distributed architecture would have a bounded test scope and low deployment risk per service.

## Trade-off

| Concern | Monolith wins | Distributed wins |
|---|---|---|
| Initial time to working system | Yes — no distributed complexity | No — fallacies, contracts, granularity, data all add cost |
| Budget constraints | Yes — less infrastructure, fewer decisions | No |
| Ongoing agility (maintainability, testability, deployability) | No — shared codebase, full regression, high deploy risk | Yes — isolated services, bounded test scope, independent deploy |
| Operational simplicity forever | Yes, until change velocity demands otherwise | No |

The core failure mode: teams choose a monolith for speed, never plan the migration, then suffer years of slow releases as the codebase grows and coordination cost compounds.

## Heuristic

**Small (homelab/local):** Default monolith — complexity of distributed systems is pure waste at this scale. Agility cost is low because there is no team coordination overhead.

**Medium (POC/internal/small audience):** Start monolithic (modular monolith preferred); build clear domain boundaries from day one so a future service extraction is a refactor, not a rewrite. Revisit the architecture when regression cycles start extending beyond a day or deployment frequency drops below weekly.

**Big (enterprise/high-change-velocity):** Distributed styles justify their complexity cost when multiple independent change streams must move at different speeds. Do not migrate to distributed purely for prestige — migrate when agility metrics (deploy frequency, mean time to change, regression cycle length) show the monolith is the bottleneck.

## Agent-build note

An AI coding agent running as the sole builder amplifies both sides of the trade-off. On the monolith side: agents navigate by grep and file reads, so a single-repo monolith with consistent module naming is naturally searchable — the agent can locate the right file quickly. On the agility side: without a human team, coordination cost disappears, which weakens one of the classic arguments for distributed architectures. However, agents have finite context windows, meaning a sprawling monolith where a single change touches many files is genuinely harder to reason about safely. The practical guidance: favor a modular monolith with enforced domain boundaries (package/module-level linting gates in CI, enforced via `CLAUDE.md` fitness-function Bash commands) so the agent never has to read the whole codebase to make a scoped change. Document the domain boundary rules in `CLAUDE.md` — this is agent memory across sessions — rather than relying on convention alone. If the system grows to the point where a single feature change regularly requires reading more than 5–10 files, that is a concrete signal to consider service extraction.
