# Architecture as Code (ADL)

**Theme:** Decisions & Governance
**Tier:** All tiers

## Principle

Architecture should be expressed as executable artifacts — structural rules, fitness functions, and operational assertions — not just diagrams or documents. ADL (Architecture Definition Language, a pseudocode schema) provides a structured, generatable specification that bridges the gap between intended architecture and actual implementation, enforced by tests that fail the moment they diverge.

## When to apply

Reach for this whenever a structural decision needs to survive future changes without human memory holding it together: defining which components belong in which domain or namespace, recording a performance contract (e.g., "5,000 concurrent users at ≤650 ms"), or onboarding a new build context that must understand existing boundaries. The trigger is any constraint that would otherwise live only in a diagram or a document that no one checks.

## Example

An order-entry system has two domains — `ordering` and `processing` — with components `order.fulfillment` and `order.shipment` under `processing`. The ADL asserts all classes reside within those namespaces, and a generated ArchUnit (Java) test enforces it. When a developer adds a new `tracking` subdirectory to handle shipment tracking, the test immediately fails. That failure forces the architect to update the ADL (adding `component order_tracking as tracking`), regenerate the test, and update the architecture diagrams — all three staying in sync through a single, greppable source of truth. The same ADL mechanism captures the scalability contract for the order-submit API: `const MAX_USERS = 5000`, `assert response_time ≤ 650ms at MAX_USERS`, feeding directly into an observability fitness function.

## Trade-off

ADL buys living, testable architecture documentation at the cost of an additional layer to maintain: every structural refactor requires updating the ADL, the generated test, and the diagrams. If the ADL is authored but the generated tests are never wired into CI, the mechanism provides description but not governance — the enforcement is the valuable half. Archimate/Structurizer exports and diagram-based approaches give richer visual communication but are not executable; they can describe architecture to an LLM but cannot catch drift at build time. Pure convention (README-based boundaries) is cheaper to start but relies on memory that is lost between sessions or team members.

## Heuristic

**Small (homelab/local):** Skip formal ADL. Use a single CLAUDE.md block listing namespace-to-domain mappings; add one ArchUnit-style test if the language supports it trivially.

**Medium (POC/internal):** Define domains and critical components in ADL pseudocode. Generate tests for the highest-risk boundaries (cross-domain access). Wire the test to CI so drift is caught within one build cycle.

**Big (enterprise):** Full ADL coverage — structural, operational, and process assertions. ADL is the primary artifact architects maintain; diagrams and code are derived from it via generative tooling. Fitness functions run continuously, not just on commit.

## Agent-build note

ADL is exceptionally high-value for agent-built systems. An AI coding agent has no persistent memory of why a boundary exists, so structural constraints encoded as failing tests (ArchUnit, NetArch Test, PyTestArch, TSArch) are the only reliable enforcement mechanism — they survive context-window resets. Store the ADL pseudocode in CLAUDE.md or a dedicated `architecture/adl/` directory at the repo root so the agent can grep it in a single read. Whenever the agent adds a component, it should also update the ADL assertion and regenerate (or update) the corresponding test; a Bash-run CI gate that fails on boundary violations becomes the agent's own conscience. For operational fitness functions, express the assertion in ADL first, then generate the test — the ADL serves as an inline rationale the agent can re-read to understand the intent without external context.
