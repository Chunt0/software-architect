# Frozen Caveman Anti-Pattern

**Theme:** Anti-Patterns
**Tier:** All tiers

## Principle

The Frozen Caveman anti-pattern occurs when past trauma or temporal stagnation causes an architect to make decisions based on fears or technologies that are no longer relevant to the current context. Risk assessment must distinguish between genuine technical risk and perceived risk rooted in outdated experience.

## When to apply

Reach for this when you notice a design choice that is justified primarily by "we got burned once" or "this is what I know," rather than by current constraints, benchmarks, or failure modes. Trigger phrases include rejecting an approach outright because of a single prior incident, or defaulting to a technology stack without evaluating modern alternatives.

## Example

An architect was once caught off-guard when stores lost network connectivity during peak activity — a genuine crisis at the time. A decade later, the same architect insists "what if the network drops between stores?" is the primary concern on every project, even ones with no stores involved, adding unnecessary complexity. A second manifestation: an architect with deep SOA and ESB (enterprise service bus) experience proposes those patterns for a greenfield service and dismisses React in favor of JSP and Struts simply because the newer options are unfamiliar — not because they are technically inferior.

## Trade-off

Caution has real value: hard-won operational experience should inform designs. The cost is that misapplied caution adds accidental complexity, blocks adoption of better tools, and narrows the solution space. The risk of under-caution (repeating a genuine past failure) must be weighed against the risk of over-caution (building for a problem that no longer exists or is already solved by the platform). Choosing REST-only everywhere to avoid "async complexity" is a canonical example: it eliminates one risk class while creating coupling, latency, and throughput constraints.

## Heuristic

Before rejecting an approach, ask: "Is this risk still real given current infrastructure, tooling, and scale — or am I pattern-matching to a past incident?"

- **Small (homelab/local):** Never let a past production war story block a simpler modern choice; the failure modes rarely apply at this scale.
- **Medium (POC/internal/small-audience):** Accept the technology when the underlying risk can be validated quickly with a spike or proof-of-concept; one sprint of evidence beats one decade of memory.
- **Big (enterprise):** Prior incidents carry more weight because blast radius is real — but encode the risk in a fitness function or load test, not a blanket veto. A documented, measurable concern is legitimate; an undocumented feeling is a Frozen Caveman.

## Agent-build note

An AI coding agent is especially susceptible to the "frozen in time" variant: its training-data cutoff means it may reach for patterns or libraries that were best-practice at training time but are now superseded. Counter this by pinning technology choices in `CLAUDE.md` with an explicit rationale and a review date, so the agent can surface outdated selections on re-read. For the "burned in the past" variant, the agent has no persistent memory across sessions, so it cannot accumulate trauma — but it can inherit it from comments in the codebase. Audit inline `// never use X because of incident Y` comments periodically; if Y no longer applies, remove the comment or the agent will continue to route around the blocked approach indefinitely. Fitness functions (Bash-run CI gates) are the right place to enforce hard-won constraints: they make the risk concrete, measurable, and revisable rather than invisible and permanent.
