# Architectural Quantum Trade-offs

**Theme:** Architecture Characteristics
**Tier:** All tiers

## Principle

Architectural characteristics (scalability, availability, fault tolerance, etc.) live at the architectural quantum (the smallest independently deployable artifact with high functional cohesion and synchronous dynamic coupling) level, not at the system level. Splitting a system into multiple quanta lets different parts carry different operational profiles, but every split introduces a trade-off — splitting costs you something (user experience, data consistency, operational complexity), and that cost must be weighed against the benefit.

## When to apply

Reach for this analysis when two functional areas of a system have genuinely different operational requirements — for example, a customer-facing path that needs high availability and scalability versus a backend processing path that serves only a small number of internal users. If the operational profiles are identical, splitting adds cost with no benefit. The trigger is divergence in characteristics, not divergence in domain logic alone.

## Example

In the SysOps Squad trouble-ticket system, customer login/profile and ticket creation share a single UI and database with the backend routing and completion services, making the whole system one quantum — the weaker backend must now satisfy the demanding customer-facing SLAs. Two resolution options exist: (1) split the customer-facing UI into a separate deployment so customer and backend functionality become independent quanta, or (2) extract ticket creation into its own database and sync to the backend asynchronously. Option 1 disrupts user experience by requiring two separate UIs and complicating session-state sharing. Option 2 preserves the UX but introduces data consistency and data integrity challenges via the async sync process. Both achieve the quantum split; neither is free.

## Trade-off

Forming a separate architectural quantum enables each part to own its own scalability, fault-tolerance, and availability targets — a backend that serves ten experts no longer needs to be built to customer-facing scale. The costs are: (1) splitting the UI degrades user experience and complicates session management; (2) splitting the database introduces eventual consistency and requires a synchronization process, opening a window for data integrity failures. Leaving the system as a single quantum is simpler and consistent, but forces the lowest-common-denominator characteristics on every component — the cheap backend must be built as if it were customer-facing.

## Heuristic

Ask: do the two functional areas have materially different architectural characteristics? If no, keep them in one quantum. If yes, evaluate the split cost against the benefit of independent operational profiles.

- **Small (homelab/local):** Never split. A single quantum is almost always correct; adding seams for quantum independence is over-engineering at this scale.
- **Medium (POC/internal/small audience):** Split only when one path genuinely has different availability or scalability demands from another (e.g., user-facing API vs. nightly batch). One quantum boundary is fine; more than two is suspicious.
- **Big (enterprise):** Explicitly identify and document every quantum and its owned characteristics during design. Each synchronous coupling between quanta is a potential entanglement — audit and justify each one. Data-sync strategies at quantum seams (eventual consistency, sagas, async events) must be designed upfront, not retrofitted.

## Agent-build note

An agent cannot hold an entire distributed system's dependency graph in context across sessions, so quantum boundaries must be structurally enforced rather than documented by convention. Define each quantum explicitly in `CLAUDE.md` — name, services/databases it owns, and the characteristics it is responsible for (e.g., `quantum: customer-facing | owns: [ui, ticket-creation-svc, customer-db] | characteristics: [availability:99.9%, scalability, fault-tolerance]`). Add a CI fitness-function gate (a Bash script) that fails if any file under a customer-facing quantum's directory introduces a synchronous call to a backend quantum's directory — this forces the agent to confront the entanglement cost before merging. When the agent is choosing between option 1 (split UI) and option 2 (split database), encode the chosen trade-off rationale as an ADR in the repo; the agent will rediscover it on the next session and will not re-litigate or inadvertently reverse the decision. Data-sync logic between quanta is a common blast-radius amplifier — name sync jobs consistently (e.g., `quantum-sync-*`) so the agent can grep them when a data integrity issue appears.
