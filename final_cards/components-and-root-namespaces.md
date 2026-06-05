# Components and Root Namespaces

**Theme:** Components & Modeling
**Tier:** All tiers

## Principle
Every class must belong to a named component (namespace/package/directory with a role and responsibility); no code may exist in a root namespace — a namespace that is extended by a child namespace becomes a root and must be kept empty. Orphaned classes (those stranded in a root namespace) are invisible to component-level coupling and cohesion analysis and silently erode the architecture.

## When to apply
Apply whenever you are laying out a new module, reviewing an existing package structure, or preparing a codebase for migration (to microservices or otherwise). The trigger symptom is source files sitting in a namespace that is also the parent of sub-namespaces — e.g., `app.order` contains both classes and the child `app.order.history`.

## Example
A credit-card application has the namespace `cc.apply` extended by `cc.apply.creditcheck` and `cc.apply.notification`. Four metadata classes live directly in `cc.apply` — they are orphans. A developer further adds `cc.apply.notification.sms`, making `notification` a root with five stranded email/letter classes. Fix: (1) collapse `sms` by moving its three classes into `notification` and deleting the sub-namespace; (2) create `cc.apply.metadata` and move the four orphaned metadata classes there; (3) if `cc.apply` holds shared interfaces used by both `creditcheck` and `notification`, create `cc.apply.shared`. The result is three well-defined components (`creditcheck`, `notification`, `metadata`/`shared`) — all visible to architectural analysis and, when the time comes, each a candidate service.

## Trade-off
The rule occasionally forces the creation of a thin component (e.g., `shared`) just to give orphans a home, which can feel like ceremony in small codebases. The competing pressure is developer habit: compartmentalizing utilities or metadata at the root level is convenient and low-friction. The cost of ignoring the rule compounds over time — orphaned classes are excluded from coupling/cohesion metrics, making architectural fitness invisible, and they become ambiguous baggage during any service extraction or migration.

## Heuristic
Golden rule: **no code shall exist in a root namespace.**

- **Small (homelab/local):** Apply it from day one — the overhead is near-zero on a small codebase and prevents drift before the structure hardens.
- **Medium (POC/internal/small-audience):** Enforce it; the codebase will likely grow or be handed off. Use a linter or structural test to catch root-namespace violations before they accumulate.
- **Big (enterprise):** Non-negotiable. Root namespaces with orphans invalidate component-level metrics and block clean service decomposition. Run a fitness function in CI that fails the build if any class file sits in a namespace that has child namespaces.

Refactoring moves, in order of preference: (1) collapse a shallow sub-namespace upward (delete the child, move classes to parent-now-leaf); (2) create a new named child namespace (`metadata`, `shared`, `util`) and move orphans there; (3) never leave classes in a namespace that also has children.

## Agent-build note
This principle has double value for agent-built systems. An AI coding agent navigates by grep and file-tree traversal; a class stranded in a root namespace has no grep-discoverable component identity — the agent cannot reliably reason about what it belongs to or how changing it affects a component's cohesion. Enforced structure (consistent namespace depth, no root-level code) is far more reliable than a convention documented only in CLAUDE.md. Concretely: add a Bash fitness gate in CI (or a Claude Code hook) that runs a script checking for source files in any directory that also contains subdirectories — fail the build on violation. Record the rule and its rationale in CLAUDE.md so that every new session starts with the constraint visible. When a subagent is tasked with adding a feature, the enforced namespace structure tells it exactly which component owns the new code without requiring broad codebase reasoning.
