# Sacrificial Architecture

**Theme:** Decisions & Governance
**Tier:** All tiers

## Principle

Design every system with the explicit expectation that it will be discarded or partially replaced — not patched indefinitely. Optimize for removability over maintainability: a system whose pieces can be surgically extracted and replaced survives the inevitable discovery that its initial design was wrong. The initial architecture is a first draft, not a final word.

## When to apply

Reach for this pattern at the very start of a project whenever requirements are poorly understood, the domain is new, or cost and speed demand a fast first solution. Revisit it at natural inflection points: significant user-scale jumps, new integration demands, or when the cost of bolting on features (stovepipe architecture anti-pattern) exceeds the cost of a clean replacement. The symptom is a system that increasingly looks like a Frankenstein — layers of compensations on top of a structural mismatch.

## Example

A startup builds a monolithic Ruby on Rails app to ship quickly and cheaply. After two years of growth the system needs to integrate Oracle Financials and custom reporting — integration scenarios Rails handles poorly. Rather than bolting on adapters, the team sacrifices the entire Rails application and rewrites in Java as a modular monolith. Five years later, scale and team growth make the modular monolith a bottleneck; they sacrifice it again and migrate to a service-based architecture (coarse-grained independently deployed services) using Java, Node.js, and .NET. Each sacrifice was a deliberate transition point, not a failure. The same principle applies at a smaller scope: a microkernel architecture (plug-in host) allows a single plugin to be swapped without touching the core; a microservices architecture allows one bounded service to be rewritten and redeployed without disrupting others.

## Trade-off

Sacrificial architecture accepts up-front waste — the initial build will be thrown away — in exchange for speed-to-market and the ability to make the right structural decision after discovering real requirements. The cost is real: full replacement means lost code, potentially lost institutional knowledge, and a painful migration window. The competing force is the stovepipe anti-pattern: trying to preserve every prior decision by layering workarounds produces a system that is expensive to change, dangerous to touch, and impossible to reason about. Modular replacement (swapping a layer or a service) is cheaper than full replacement and is possible only when the architecture has visible, enforced seams — layered, microkernel, or service-based styles provide this naturally; a big-ball-of-mud does not. The lesson to internalize: we make the most significant decisions when we are least informed, so encoding them as permanent commitments is a structural bet against discovery.

## Heuristic

Design for removal from day one: every seam is a potential sacrifice boundary.

**Small (homelab/local):** Accept a throwaway monolith. Prioritize speed and simplicity; do not over-engineer for future replacement. When the pain point arrives, rewrite rather than patch.

**Medium (POC/internal):** Choose an architecture style with visible module boundaries (modular monolith, layered, microkernel) so individual layers or plugins can be sacrificed without a full rewrite. Document the expected sacrifice boundary in an ADR at project start so the decision to replace is not debated from scratch under pressure.

**Big (enterprise):** Apply modular replacement at the service level. Use service-based or microservices architecture so any single service can be sacrificed and replaced independently. Full replacement of large enterprise systems is prohibitively expensive; invest in seam discipline and bounded-context isolation to keep replacements modular. Pair each sacrifice decision with an architecture story so the structural change gets proper sprint prioritization.

## Agent-build note

Sacrificial architecture is especially important for agent-built systems because an agent operates under a finite context window and cannot reason reliably across a sprawling, entangled codebase. A system optimized for removability is also optimized for the agent: bounded modules that can be changed by reading a small number of files, consistent seam boundaries that are greppable, and no invisible coupling through metaprogramming or global shared state.

Concrete Claude Code implementation:

1. **Encode sacrifice boundaries in CLAUDE.md:** Name the intended seams explicitly — "the UI layer is a sacrifice boundary; all business logic lives below the service interface." The agent reads this at session start and will not accidentally couple across the boundary.

2. **Enforce seams with structural fitness functions:** Use TSArch, ArchUnit, or equivalent to assert that no code in the replacement zone imports from the stable core directly. Wire the check as a Bash gate (`bash scripts/check-seam.sh`) the agent can run after any edit. A failing gate is an immediate, deterministic signal that the blast radius of a change has crossed a sacrifice boundary.

3. **Pre-commit hooks to prevent Frankenstein drift:** Configure a Claude Code hook that runs the seam-integrity check on every commit. Without this, the agent may incrementally thread dependencies across boundaries across sessions without noticing — producing exactly the stovepipe architecture the pattern is trying to avoid.

4. **ADR at project start:** Record the expected sacrifice timeline and rationale in ADR-001. The agent recovering intent from the repo in a future session reads the ADR, understands the current architecture is intentionally temporary, and avoids over-engineering it or adding hard-to-remove dependencies.

5. **Bounded module size for context-window fitness:** Size each sacrifice unit so its full implementation can be read within a single agent context window. If a module has grown too large to reason about in one session, that is a signal the module has outgrown its intended scope — a trigger for modular sacrifice.
