# Problem-Solving Discipline

**Theme:** The Architect Role & Soft Skills
**Tier:** All tiers

## Principle
Hard problems stall not from lack of intelligence but from unexamined assumptions, skipped steps, and over-applied logic that crowds out creative synthesis. A structured discipline — enumerate assumptions, work Polya's four-step checklist (understand → plan → execute → retrospect), deploy redirection when stuck, and encode non-automatable invariants as short checklists — converts vague stuck-ness into tractable forward progress.

## When to apply
Reach for this discipline whenever forward motion stops: a design requirement seems impossible, a solution feels obvious but unverified, a recurring defect keeps escaping, or a new system or session starts without institutional context. It is also the right frame when scoping a feature whose cost, legality, or feasibility has been declared a hard limit without examination.

## Example
An agent tasked with reducing API response time from 2,300 ms to 500 ms (the source uses this exact problem as its motivating case) hits a claimed constraint: "caching is impossible because the data changes." Step 1 (understand the problem) prompts the agent to draw a dependency graph and explicitly list all constraints — which may reveal the "no caching" claim is a limiting assumption, not a physical law. Step 2 (devise a plan) can now explore options the assumption had foreclosed. After executing, Step 4 (retrospect) asks: did we use every constraint? Can we re-derive the result differently? This last check is where the checklist earns its cost — the source's bear-at-the-North-Pole riddle demonstrates that a solution which seems correct can collapse the moment "re-derive differently" is applied (South Pole also satisfies the geometry; the checklist forces you to prove it doesn't apply).

## Trade-off
The discipline adds upfront time: listing assumptions, drawing a diagram, running the retrospect loop. The failure mode of skipping it is far costlier — implementing the wrong solution confidently, or shipping code that satisfies most constraints but silently violates one. The redirection technique (walking away from a stuck problem) has near-zero cost but is counterintuitive when time pressure is acute; skipping it usually extends total time because the prefrontal-logic loop keeps recycling the same failing approach. Checklists specifically carry a law-of-diminishing-returns risk: too many items and they stop being used; the discipline requires pruning them ruthlessly and automating anything automatable.

## Heuristic
**All tiers:** Before declaring a requirement impossible, write down the limiting assumption and ask whether it is a physical law or merely difficult. Use Polya's four steps for any non-trivial problem: (1) state the unknown and all constraints explicitly; (2) devise a plan, drawing a diagram where possible; (3) execute, checking every constraint was used; (4) retrospect — verify the result, check the math, re-derive differently.

**Small:** One short release checklist and one code-review checklist are sufficient. Keep each under 10 items; automate everything automatable; delete items that have never caught anything.

**Medium:** Add a developer onboarding checklist capturing project-specific rules (e.g., "never delete an entity field — deprecate it"). Keep checklists in the repo so the agent can read them at session start.

**Big:** Layer in a deployment/release checklist that grows with every production incident. Gate releases on it via CI. Checklists here are the primary defense against configuration drift, missed migrations, and forgotten third-party library updates.

## Agent-build note
An AI coding agent benefits more from this discipline than a human team, because it has no persistent memory across sessions and cannot rely on accumulated institutional knowledge. Concretely:

- **Assumption enumeration belongs in CLAUDE.md or inline ADR comments**, not in verbal discussion. When the agent identifies a limiting assumption (e.g., "budget prevents X" or "law prevents Y"), it should write the assumption and its counter-question into the nearest decision record so that the next session can re-examine it rather than inherit it silently.
- **Polya's Step 1 (draw a diagram) maps directly to generating an architecture diagram or dependency graph** before writing code on any non-trivial problem. The act of generation forces constraint enumeration.
- **Redirection is not applicable** in the literal sense (the agent has no prefrontal cortex fatigue), but the functional equivalent is: break the stuck task into a subagent fan-out — dispatch parallel sub-problems and let results surface new angles rather than forcing a single linear reasoning thread.
- **Checklists must be enforced mechanically, not remembered.** Convert every checklist item that can be automated into a lint rule, schema constraint, type check, or CI gate. The residual non-automatable items belong in CLAUDE.md under a "before marking done" section, or as a Bash-run fitness function the agent invokes explicitly. A checklist that lives only in a Markdown file the agent might not read is worthless — hook it to a pre-commit hook or a required CI step so the agent is forced to engage it.
- **Greppability:** name checklist gates and assumption records with consistent prefixes (e.g., `ASSUMPTION:`, `CHECKLIST:`) so the agent can locate all open assumptions across the codebase with a single grep, rather than reconstructing context by reading every file.
