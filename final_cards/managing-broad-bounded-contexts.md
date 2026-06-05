# Managing Broad Bounded Contexts

**Theme:** Components & Modeling
**Tier:** All tiers

## Principle

When shared data forces multiple microservices to occupy the same bounded context (the data domain pattern, as opposed to a strict database-per-service pattern), you must make that grouping explicit and machine-queryable — not just noted in documentation — so the full blast radius of any data change is always known.

## When to apply

Apply this whenever a microservices system shares a database or table across more than one service: foreign-key constraints, referential integrity, shared views, or stored procedures make strict database-per-service infeasible. The symptom is: changing a schema column requires updating multiple services, but there is no authoritative list of which ones.

## Example

A payment domain has four separate microservices (e.g., credit-card, gift-card, store-credit, invoice) all reading and writing the same payment database. Each service's entry-point class is tagged with a `@BoundedContext(BoundedContextType.PAYMENT)` annotation (Java) or a `[BoundedContext(BoundedContextType.Payment)]` attribute (C#). A CLI tool walks the Git repo's AST, finds every class carrying both a `@ServiceEntryPoint` marker and a matching `@BoundedContext` value, and prints the complete list. When a DBA proposes altering the payments table, the tool instantly enumerates all four services that must be re-tested — no wiki lookup, no tribal knowledge.

## Trade-off

The annotation/attribute approach keeps coupling information co-located with the code rather than in external documentation, so it stays current as long as developers apply the marker. The cost is a thin cross-cutting concern: every service must import the shared enum of bounded-context names, creating a compile-time dependency on that enum. If the enum is in a shared library that is itself versioned poorly, it becomes a coordination bottleneck. The alternative — wiki or Confluence pages — is cheaper to set up but drifts silently and cannot be queried programmatically.

## Heuristic

**Small:** A single shared database across a handful of services is fine; skip the annotation framework and maintain a simple mapping in CLAUDE.md. The overhead of a formal tagging scheme exceeds the benefit.

**Medium:** Introduce marker annotations/attributes as soon as you have more than one bounded context with multiple services. A CLI tool that lists services per context pays for itself the first time a schema migration hits.

**Big:** Make the bounded-context annotation mandatory at service entry points via a CI fitness gate (build fails if `@ServiceEntryPoint` exists without `@BoundedContext`). Generate the service-to-context map as a build artifact; use it to scope integration-test suites automatically.

## Agent-build note

An AI coding agent is highly vulnerable to the core problem here: it lacks persistent memory across sessions and cannot intuit which services share a database boundary. Encode the service-to-bounded-context mapping in two places the agent can reliably find: (1) inline annotations/attributes on every service entry point (greppable, co-located, no doc drift), and (2) a summary table in CLAUDE.md so the agent loads scope before any schema-touching task. Add a Bash fitness gate in CI — e.g., `grep -r "ServiceEntryPoint" --include="*.java" | grep -v "BoundedContext"` exits non-zero if any entry point lacks a bounded-context tag — so the invariant is enforced without relying on the agent remembering a convention. When a schema change is planned, a subagent can run the CLI query tool and inject the resulting service list directly into the parent agent's context, keeping blast-radius analysis local and deterministic.
