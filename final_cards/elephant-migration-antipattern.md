# Elephant Migration Anti-Pattern

**Theme:** Anti-Patterns
**Tier:** All tiers

## Principle
When migrating a large monolith to microservices, extracting functionality class-by-class or feature-by-feature — "eating the elephant one bite at a time" — is an anti-pattern. The correct unit of migration is the component (a cohesive package or namespace and all its classes), and migration must be guided by a dependency radar that makes the full scope of coupling visible before the first service is cut.

## When to apply
Trigger this card the moment a migration plan sequences microservice extractions without first visualizing inter-component dependencies. If the plan says "start with the easy parts and work inward," the anti-pattern is already in motion.

## Example
A large Java monolith is being migrated to microservices. The team starts at the right side of the dependency graph — the most self-contained packages — and works inward. Several extractions in, they encounter a component with many thick inbound dependency lines (X-Ray and Sonar Graph render line thickness proportional to dependency count), meaning it is transitively coupled to most of the remaining monolith. Each subsequent extraction now drags along unplanned services, schemas, and shared libraries. With a dependency radar produced up front, the team would have seen those thick lines before committing to the extraction order, and could have sequenced work to untangle the tightest knots first or consolidate them into a single bounded service.

## Trade-off
Building the radar costs upfront time and requires tooling investment (static analysis plugins, dependency visualization). Skipping it is faster at the start but compounds cost exponentially: each "surprise" coupling discovered mid-migration forces either a rollback of already-deployed services or an emergency shared-library hack that re-couples the very services the migration was meant to decouple. The alternative — component-level analysis with explicit dependency maps — shifts pain to discovery rather than recovery.

## Heuristic
**All tiers:** Never begin extracting services without a dependency radar. The extraction unit is always a component (package/namespace + its classes), never a class or method in isolation.

- **Small (homelab/local):** The monolith is likely small enough that a single dependency diagram pass takes under an hour; still do it — the sequencing insight is worth the time even for a two-service split.
- **Medium (POC/internal):** Produce the radar before sprint 1 of the migration. Use it to rank components by coupling density; extract the loosest first to create early wins without hidden drag.
- **Big (enterprise):** Mandate the radar as a formal architecture gate. Thick-line clusters (high coupling density) are candidates for a domain service or modular monolith rather than fine-grained microservices — do not force a 1:1 component-to-service mapping on tightly coupled subsystems.

## Agent-build note
An AI coding agent executing this migration faces amplified risk: it will greedily extract the most syntactically obvious component first without cross-session memory of the dependency graph. Mitigate with three concrete steps:

1. **CLAUDE.md gate:** Record the full dependency radar output (or a summary table of component coupling counts) in `CLAUDE.md` before any extraction begins. The agent reads this at session start and cannot proceed past the first extraction task without it.
2. **Fitness function / Bash gate:** Add a CI step that runs the dependency analysis tool (e.g., `sonar-graph`, or a custom script invoking a static analysis library) and fails the build if any newly created service has imports reaching back into the monolith. This enforces the "no re-coupling" invariant without relying on the agent remembering the rule.
3. **Greppable migration log:** Maintain a file (e.g., `migration-status.json`) with a machine-readable record of which components have been extracted, which remain, and their coupling scores. The agent can grep this file to determine safe next extraction candidates rather than re-analyzing from scratch each session.
