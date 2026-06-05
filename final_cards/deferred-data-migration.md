# Deferred Data Migration

**Theme:** Architecture Styles
**Tier:** All tiers

## Principle
When migrating a monolith to microservices, migrate the functional portion of each service first and let the data portion of the bounded context (the data ownership boundary for a service) evolve separately, only pulling the trigger on the data migration once the service granularity has stabilized. Data is the company's most important asset — migrating it before granularity is confirmed invalidates backups and eliminates the ability to back out cleanly.

## When to apply
Apply this pattern whenever a service or database schema migration is coupled to a structural refactoring — specifically when the target service boundaries are not yet proven stable in production. The trigger is: "We are moving data AND we have not yet confirmed the service granularity is correct." It is most critical during the initial monolith-to-microservices migration and during subsequent service consolidations (merging two under-scoped services into one) or service splits (decomposing an over-coarse-grained service into two).

## Example
A team begins migrating an order-management monolith to microservices. They deploy two new services to production with the functionality migrated but intentionally leave the data in the original shared schema — the bounded contexts are prepared but not yet separated. They run the system through a month-end and quarter-end cycle (when unusual business load exposes integration problems) and observe too much inter-service communication on the left-hand pair. They consolidate those two services into one — a straightforward code-only refactoring with zero data risk. Only after the service topology is stable do they execute the schema migration. Without this deferral, the team would have performed three data migrations: the initial split, the consolidation, and a final cleanup — each one erasing backup validity and compressing the rollback window.

## Trade-off
The cost is that the system temporarily lacks true bounded contexts: services share schema ownership, which creates data coupling and may require join logic or cross-service queries that would not exist in the end state. This is intentional short-term debt, not a design flaw. The failure mode is holding this intermediate state too long — the deferred migration must be treated as a planned, time-boxed phase (target natural business cycle checkpoints such as month-end or quarter-end), not an indefinite deferral. Extended shared-schema periods also complicate independent deployability, which is one of the primary microservices benefits.

## Heuristic
**Small (homelab/local):** Data migration risk is low and rollback is trivial — defer only if the service design is actively in flux; otherwise migrate data with the service.

**Medium (POC/internal/small audience):** Apply the pattern selectively: deploy services functionally first, run through at least one realistic usage cycle, then migrate data. One business-cycle wait (1–4 weeks) is usually sufficient before pulling the trigger.

**Big (enterprise/production):** Always defer data migration behind at least one production business cycle. Target natural checkpoints (month-end, quarter-end) that exercise edge-case business logic. Treat the data migration as a separate, scheduled release event with its own rollback plan.

## Agent-build note
An agent is highly susceptible to the exact problem this pattern prevents: it will eagerly complete a refactoring in a single session, migrating both code and data simultaneously without observing production behavior first. Encode the constraint explicitly. Add a CLAUDE.md rule like "Never migrate schema and service boundaries in the same change set — always separate them into distinct PRs/phases." Use a CI fitness gate (a Bash check or lint rule) that detects schema migration files committed alongside service-boundary changes (e.g., new service directories) and fails the build with an explicit message. Since the agent navigates by grep, name migration files with a consistent prefix (`migrate_schema_*`) and service refactoring PRs with a separate prefix so co-occurrence is trivially detectable. The time-box constraint ("wait until month-end") cannot be mechanically enforced, but a CLAUDE.md note flagging that deferred-migration stubs must carry a `# TODO: schema migration pending — do not merge without sign-off` comment keeps the open debt visible across sessions.
