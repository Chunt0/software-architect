# A Framework for Stressor Analysis

**Theme:** Decisions & Governance
**Tier:** All tiers

## Principle
Stressor analysis — part of residuality theory — uses wide, randomized scanning of the forces surrounding your architecture to surface unknown unknowns before they force reactive change. You do not need to find every stressor; finding enough that are spread across the problem space means other stressors attracted to the same state (attractor) will be covered by the same architectural residue (the change you already made).

## When to apply
Reach for stressor analysis at the start of a new architecture, before a major restructuring, or whenever the business environment feels volatile and you sense that the current design was built on assumptions that may not hold. The trigger is: "What am I not thinking about?"

## Example
A team building a microservices platform for an e-commerce system focuses on the known load spikes at checkout. Stressor analysis using the nine architectural intersections expands the scan: under "architecture + systems integration," they ask whether a future acquisition could force rapid third-party payment-processor integration; under "architecture + team topologies," they ask what happens if offshore capacity disappears overnight; under "architecture + Gen AI," they ask how AI-driven pricing recommendations might change write throughput. The Godzilla heuristic — imagining the most absurd failure (Godzilla burns the data center) — is deliberate: extreme randomness forces thinking outside the familiar circle. Each surviving scenario becomes a candidate residue to evaluate and possibly implement now.

## Trade-off
Stressor analysis costs design time and may produce residues that are never triggered by real events — effectively over-engineering. The countervailing risk is under-engineering: an architecture built entirely on known knowns that fractures under the first unknown unknown. The framework guards against over-engineering by insisting you only seek likely stressors, not all conceivable ones, and by relying on attractor theory to give unlisted stressors coverage "for free."

## Heuristic
Run stressor analysis by walking the nine architectural intersections (architecture × implementation, infrastructure, integration, team topologies, Gen AI, etc.) and asking "what stressors might emerge here?" for each.

- **Small:** A lightweight pass — 15–30 minutes with the intersections as a checklist — is enough. Log findings in CLAUDE.md or an ADR; do not act on low-likelihood residues.
- **Medium:** Dedicate a short design spike to stressor analysis before freezing the first stable architecture. Capture the top three to five candidate residues as ADRs with explicit "we decided NOT to implement this now" entries so the reasoning is recoverable.
- **Big:** Make stressor analysis a recurring governance ritual (e.g., quarterly), not a one-time exercise. Residues that were deferred should be revisited as the business environment evolves.

## Agent-build note
An AI coding agent has no persistent memory across sessions and no intuition built from lived operational experience — the two main sources humans use to sense unknown unknowns. Compensate explicitly: store the stressor inventory and the decided/deferred residues in CLAUDE.md and in ADR files so the agent can rediscover them by reading the repo. Use fitness functions (Bash-run gates in CI) to enforce any architectural invariant that a chosen residue introduced — for example, if a stressor analysis led to strict service boundary isolation, a lint or dependency-graph gate enforces it automatically rather than relying on the agent remembering the decision. When kicking off a new module, a subagent fan-out can be used to run a stressor-analysis pass across each architectural intersection in parallel, with each subagent writing its candidate stressors to a scratch file for the orchestrating agent to consolidate.
