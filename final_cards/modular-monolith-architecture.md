# Modular Monolith Architecture

**Theme:** Architecture Styles
**Tier:** All tiers

## Principle

A modular monolith is a single deployment unit where functionality is organized by domain area (domain partitioning) rather than by technical layer. Each domain module owns its full vertical slice — UI through persistence — so that a domain-scoped change touches exactly one module and nothing else.

## When to apply

Reach for this style when: (1) most anticipated changes are domain-driven rather than cross-cutting technical changes (e.g., swapping the database engine or replacing the UI framework system-wide); (2) budget and time constraints favor simplicity over operational sophistication; (3) teams (or, for agent-built systems, agents) are organized around domains rather than technical layers. It is the natural evolution beyond a layered architecture when you've recognized that layered partitioning forces every domain change to ripple across every layer.

## Example

A small e-commerce system has three top-level namespace segments: `inventory`, `payment`, and `wishlist`. A "add expiration date to wishlist items" change touches only the `wishlist` module — data model, business logic, and persistence all live there. In a layered architecture that same change would require edits in the presentation layer, business layer, and persistence layer. Optionally, each domain can live in its own Git repository and be compiled into a separate artifact (JAR, DLL, gem) that the build system assembles into a single deployable unit, using modularity frameworks such as Java Jigsaw/OSGI or Prism for .NET.

## Trade-off

What you gain: low cost, simplicity, fast onboarding, clean domain isolation, and improved maintainability over layered when changes are domain-scoped (maintainability rates one star higher than layered). What you give up: all the operational weaknesses of a monolith remain — elasticity, scalability, and fault tolerance are all rated low (one star). If the dominant change pattern is technical rather than domain (e.g., recurring UI replacement, constant database migrations, or sweeping business-rule refactors that span all domains), this style fights you: those changes still touch every module. It is also a poor fit when you need fine-grained independent deployability or high elasticity.

## Heuristic

- **Small (homelab/local):** Default choice — single deployment unit, no infrastructure overhead, all benefits apply. Stop here unless you have clear elasticity/scalability requirements.
- **Medium (POC/internal/small-audience):** Strong default. Separate domain modules into distinct packages from day one. Resist coupling modules to each other; enforce module boundaries via package-visibility rules or linting. Migrate to service-based or microservices only when a specific domain demonstrably needs independent scalability.
- **Big (enterprise):** Use as a stepping stone toward distributed styles, not a permanent destination. Structure modules as independent artifacts (separate repos/build artifacts) now so the migration path to services is a deployment split, not a code restructure. Avoid it if elasticity, fault isolation, or independent deploy cadence per domain is already a real requirement.

## Agent-build note

Domain partitioning is the correct default for agent-built systems. An agent navigates by grep and file reads; a module structure where `src/inventory/` contains everything for inventory means any domain change requires reading only that subtree. A layered structure forces the agent to hold the full vertical stack in context simultaneously.

Enforce module boundaries with a linting gate (e.g., `import-boundaries` ESLint plugin, ArchUnit for JVM, or a custom Bash fitness function in CI) so the agent cannot accidentally introduce cross-module coupling without a failing gate. Put the module boundary rule in `CLAUDE.md` and in the enforced gate — do not rely on the agent remembering a convention across sessions.

If using multi-repo modules, a subagent per domain is a natural mapping: each subagent operates within a bounded context, reducing context window pressure. Assemble artifacts in a top-level build agent that only needs to know the interface contracts, not the internals.
