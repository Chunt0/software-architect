# Accidental Complexity Anti-Pattern

**Theme:** Anti-Patterns
**Tier:** All tiers

## Principle
Essential complexity is inherent to a hard problem (e.g., five-nines availability). Accidental complexity is self-inflicted: architects and developers make a problem hard when it wasn't. The anti-pattern is introducing unnecessary complexity into a solution — in code, diagrams, or design — that obscures intent without adding real value.

## When to apply
Reach for this lens whenever a design, module, or function requires minutes rather than seconds to understand; when a diagram cannot be explained without the author present; or when the system's complexity seems disconnected from the actual difficulty of the domain. It also applies when reviewing whether a chosen architecture style, integration topology, or code idiom was adopted for its own sake rather than to solve a real constraint.

## Example
Consider two methods that do identical work — double a number if even, return it unchanged otherwise. The first uses dense operator-precedence tricks and takes 1–5 minutes to parse; the second is named `doubles_if_even`, uses a simple `if x % 2 == 0` guard, and is understood in 1–5 seconds. Same output, radically different cognitive cost. The same pattern appears at the architecture level: a settlement-system information-flow diagram for a major bank became so tangled that only its author could navigate it — a direct incentive to remain indispensable rather than to solve the problem clearly.

## Trade-off
Avoiding accidental complexity means resisting the impulse to showcase technical depth. The cost is that simple, readable solutions can feel less impressive or under-engineered to reviewers who equate sophistication with quality. The real risk runs the other way: complexity you introduce today is a maintenance tax paid on every future change. The four C's — **Communication** (informing), **Collaboration** (co-creating), **Clarity**, and **Conciseness** — are the mitigation; applying them in code, diagrams, and documentation trades short-term cleverness for long-term navigability.

## Heuristic
**All tiers:** If you cannot explain the design in one clear sentence, it is too complex for its actual problem.

**Small (homelab/local):** Any complexity beyond a simple monolith or script requires an explicit, documented hard constraint. Default to the flattest, most obvious structure.

**Medium (POC/internal/small-audience):** Introduce a layer or abstraction only when a concrete, present problem — not a speculative future one — demands it. Name everything for what it does, not what it is.

**Big (enterprise):** Essential complexity is unavoidable (distributed transactions, high-availability topologies, compliance boundaries), but each added layer must be traceable to a specific architectural characteristic or constraint; decorate diagrams and ADRs with the "why", not just the "what."

## Agent-build note
Accidental complexity is acutely harmful in agent-built systems. An AI coding agent navigates the codebase through search and grep, not intuition or memory — an obscure operator-precedence trick or a tangled 12-service topology is opaque to it in exactly the same way it is to a new human hire, except the agent has no colleague to ask. Prefer names and structures that grep reveals: flat module hierarchies, one-concept-per-file organization, and function names like `doubles_if_even` rather than mathematical idioms. Push the "essential complexity is justified here" rationale into CLAUDE.md or inline comments so the agent recovers intent on re-entry without re-deriving it. Use enforced guardrails (linters, type checkers, CI fitness gates run via Bash) to reject cleverness that violates readability norms — convention documents will be forgotten between sessions, but a failing lint rule will not.
