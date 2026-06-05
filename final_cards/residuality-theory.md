# Residuality Theory

**Theme:** Architecture Characteristics
**Tier:** All tiers

## Principle
No architect can predict all future change and uncertainty, and static component-and-interaction models only capture a snapshot in time. Residuality theory (Barry O'Reilly) reframes architecture as an evolving set of *residues* — structural changes made in response to stressors (unexpected external events) — treating those residues as the true building blocks of the system. Over time, accumulated residues form *attractors* (compound residue combinations) that can absorb future stressors the original design never anticipated, moving the system toward a point of criticality.

## When to apply
Reach for this frame whenever the system has already been changed in response to a surprise event, or when the team is about to make a structural change because a requirement invalidated the existing design. It is also the right lens when reviewing a *naive architecture* (the initial design, built from known knowns) and asking whether it is resilient to unknown unknowns — unpredictable shifts in business rules, regulatory requirements, technology platforms, or operational environment.

## Example
A standardized student-testing system starts with a naive architecture: a student UI, a test-taker service, an answer queue, an autograder, a cached answer-key, and a student-answer database — designed entirely for true/false and multiple-choice questions. The first stressor arrives: the education department requires short-answer questions graded by teachers. Accommodating it demands a new queue, an ungraded-answer store, a teacher grading UI, and a manual-grader service — all structural additions that constitute the first residue. A second stressor follows: essay questions are required. Because the short-answer residue already introduced the manual-grading pipeline and the ungraded-answer store, the essay requirement is handled with only minor functional changes and zero architectural change. The residue absorbed the stressor the naive architecture could not have anticipated.

## Trade-off
Residuality theory does not eliminate complexity — it redistributes it. Residues accumulate, and without discipline the architecture accretes scar tissue: orphaned services, duplicate queues, and ambiguous data flows. The benefit is genuine antifragility against unknown unknowns; the cost is that the architecture diverges from any single authoritative diagram, and the rationale for each residue must be preserved or the next change will conflict with or undo prior resilience. The naive architecture is deliberately incomplete — that is a feature, not a deficiency — but it requires accepting that today's design will be wrong in ways you cannot yet name.

## Heuristic
Treat every structural change as a first-class artifact: name it, record why the stressor forced it, and keep it as a building block, not a patch.

- **Small:** One residue at a time is fine; document the stressor and the change inline so the rationale survives. Do not over-engineer the naive architecture anticipating stressors that have not yet appeared.
- **Medium:** Begin grouping residues by domain and reviewing whether any attractor (a stable cluster of residues) has emerged that could handle a class of stressors, before adding more structure. Lightweight ADRs per residue are sufficient.
- **Big:** Formalize residue tracking: each stressor gets a recorded decision, each residue is a named, versioned structural change, and fitness functions verify that prior residues are still intact after new changes. Attractor analysis becomes a regular architectural review activity.

## Agent-build note
Residuality theory is highly advantageous for agent-built systems. Because an AI coding agent has no persistent memory of why structural changes were made, every residue *must* be externalized — not in docs that may be overlooked, but in CLAUDE.md entries that describe the stressor and the resulting structural change, inline comments at seam boundaries, and ADR files committed alongside the code change. This gives the agent recoverable intent on the next session.

Concretely: when a stressor forces a structural change, the agent should (a) add a short CLAUDE.md entry naming the stressor and the residue, (b) write or update a lightweight ADR, and (c) add or update a fitness function (a Bash-runnable test or schema assertion) that guards the residue's invariant — for example, verifying that the ungraded-answer store remains decoupled from the autograder. Hooks can enforce that no structural file (service definition, schema, queue config) is modified without a corresponding ADR or CLAUDE.md update. Greppable naming — prefixing residue-introduced services with a common token or tagging them in comments — lets the agent locate all artifacts belonging to an attractor in a single search.

The agent's tendency to make fast sweeping changes makes residue preservation especially fragile: a refactor can silently remove the manual-grader pathway added for short-answer questions, eliminating the attractor that also handles essays. Fitness gates that assert the structural presence of named residues (via file existence checks, schema validation, or integration smoke tests) are the enforced mechanism that keeps accumulated resilience intact across sessions.
