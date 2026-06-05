# Infinity Architecture Anti-Pattern

**Theme:** Anti-Patterns
**Tier:** All tiers

## Principle
Every architecture exists within a context. Designing for infinite flexibility (over-generalization) triggers infinite regression (the infinite regress problem): each layer of generality demands a more primitive layer beneath it, collapsing into a system that satisfies no specific need well.

## When to apply
Reach for this card when a stakeholder asks for a "generic," "reusable for everything," or "future-proof" architecture, or when you find yourself modeling a service contract as an untyped key-value map (hash map) rather than a schema-defined structure.

## Example
IBM's San Francisco Project (c. 1998) attempted to build a single distributed Java framework covering all business applications — ledger, sales, inventory, customer management — so any company could "tweak it a little." It was among the largest Java projects of its era and failed because satisfying every possible business rule required increasingly granular abstractions that recursively depended on still-more-primitive abstractions, with no stable floor. A modern parallel: a microservices agent system that passes all inter-service data as `Map<String, Object>` to avoid ever updating contracts. The contract disappears into source code; changing one key breaks unknown consumers silently.

## Trade-off
Generality promises flexibility and reuse, but delivers invisible contracts, unmeasurable characteristics, and no clear fitness criteria. A star-rating comparison of monolithic vs. distributed architectures shows each style excels in different dimensions (cost/simplicity vs. elasticity/interoperability) — there is no architecture that scores five stars everywhere. Accepting domain specificity costs some reuse but buys explicitness, measurability, and fit-for-purpose performance. For example: financial trading demands high throughput and ultra-low latency; insurance demands rules-based processing and heterogeneous integration; banking demands strict data consistency and auditability. A generic architecture cannot simultaneously optimize all three.

## Heuristic
Anchor every architectural decision to a named domain and its required characteristics before choosing a style or defining a contract.

- **Small (homelab/local):** Never generalize beyond what the current use case explicitly requires; a single focused architecture is almost always correct.
- **Medium (POC/internal/small-audience):** Define typed, schema-validated contracts for each service boundary even if data fields will grow; avoid key-value maps as a substitute for schema design.
- **Big (enterprise):** Apply domain-based architecture explicitly — catalogue the required architectural characteristics per domain (throughput, consistency, security, integration complexity) and select or partition architectural styles accordingly; treat "generic platform" requests as a red flag requiring escalation.

## Agent-build note
An AI coding agent is especially vulnerable to this anti-pattern because generalization is a locally-rational response to uncertainty: when the agent cannot foresee future requirements, widening a type or adding a config parameter feels safer than committing. The result is infinite regress in the codebase — each abstraction layer spawns a more primitive one, none with a stable floor. Two concrete defences:

- **Typed contract gate:** Require schema files (Protobuf, JSON Schema, TypeScript interfaces) for every inter-module boundary. Add a Bash lint step that fails on `any`, untyped `object`, or raw map/dict parameters in those files. The agent navigates by grep; typed contracts become its navigable scope fence, preventing the key-value-map escape hatch the source identifies as a canonical infinity anti-pattern violation.
- **Extension-point budget:** Add a fitness function that counts generic type parameters, plugin hooks, and configurable extension points per module and fails the build above a threshold (e.g., ≤3 per module). Without this hard stop, each agent session that receives a "make it more flexible" prompt will add one more indirection; the budget converts an unbounded request into a concrete pass/fail signal the agent cannot rationalize past.
