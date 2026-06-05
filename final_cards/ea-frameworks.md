# EA Frameworks (TOGAF & Zachman)

**Theme:** Enterprise Architecture
**Tier:** Big only

## Principle
Zachman and TOGAF address complementary problems: Zachman is a static taxonomy (a 6x5 grid of models answering What/How/Where/Who/When/Why across five perspectives) that documents the current state of an enterprise, while TOGAF's ADM (Architecture Development Method) is an initiative-driven process that drives change from a business goal to a delivered architecture. Neither alone is sufficient for large-scale transformation; they compose well — Zachman's Why model embeds into TOGAF's preliminary phase.

## When to apply
Reach for this when the agent is operating at enterprise scale: a single initiative touches multiple business domains, multiple data stores, multiple teams/service owners, and requires a governed multi-phase delivery roadmap. Concrete triggers: an app-modernization effort decomposing a monolith into microservices across a large org; a CIO/CTO onboarding who needs a full inventory of systems and capabilities; any initiative whose scope requires formal stakeholder sign-off and phased migration planning.

## Example
A large insurer wants to modernize claims processing from a monolith to microservices. Using Zachman, the agent first populates the What/Architect grid (inventory of applications and databases) and the Why/Architect grid (justifications for the microservices decision — a particularly useful model). TOGAF's ADM then drives the transformation: Phase A locks the architecture vision and gets stakeholder buy-in; Phase B captures workflow changes to the claims team topology; Phase C models the monolithic database decomposition into per-service databases; Phase D specifies new cloud infrastructure; Phases E–F produce a phased roadmap with dependencies, cost, and risk qualification; Phase G defines acceptance criteria and fitness functions; Phase H governs risk throughout each iteration.

## Trade-off
Zachman's comprehensiveness is also its cost: filling every cell of a 30-cell grid is a large upfront documentation burden, and the What/How/Where/Who/When cells at the engineering and technical rows can overlap or feel redundant. TOGAF's ADM is heavyweight by design — its eight-phase cycle is appropriate for large initiatives but is overkill for contained feature work or single-service changes; its value is proportional to the breadth of organizational change required. Both frameworks originated in human-team contexts; as pure documentation artifacts for an AI-agent-built system, much of the organizational/people content (team topology, staffing, offshore groups) is not applicable and should be omitted or redirected to capturing stakeholder constraints instead.

## Heuristic
- Use Zachman's Why model (motivations/justifications) everywhere, even if you skip all other Zachman cells — it is the one universally applicable piece regardless of scale.
- Customize TOGAF's ADM before starting: explicitly declare which phases apply to the current initiative and which are skipped; an uncustomized full ADM run on a small initiative wastes effort.
- Treat Zachman as the snapshot (what exists) and TOGAF ADM as the engine (how to change it) — never confuse the two.
- The order of TOGAF phases B, C, D (Business, Information Systems, Technology architecture) is not mandatory; they can run concurrently when the domains are independent.

## Agent-build note
For an AI agent in Claude Code, these frameworks serve primarily as structured elicitation and documentation scaffolds, not process ceremonies. Practically:

- **Zachman Why/Architect cell → CLAUDE.md**: The agent should record every architectural justification (why microservices, why event-driven, why cloud-native) as a named ADR or inline rationale block in CLAUDE.md. This is the agent's durable memory across sessions and directly implements the Why model.
- **Zachman What/Architect cell → grep-friendly inventory**: Maintain a machine-readable component/service registry (e.g., a `services.json` or a structured section in CLAUDE.md) so the agent can answer inventory questions without reading the entire codebase from scratch.
- **TOGAF Phase G fitness functions**: The agent should translate acceptance criteria from Phase G into runnable Bash-invocable fitness functions (architecture tests, dependency-boundary checks, contract tests) wired to CI gates — enforced mechanisms, not documentation.
- **TOGAF ADM phases as subagent tasks**: On large multi-domain initiatives, map each ADM phase to a bounded subagent fan-out: one subagent per domain (business, data, technology) with scoped context, synthesized back to a master plan.
- Neither framework's organizational content (staffing, offshore teams, team topology governance) applies to an agent-only build. Replace those cells with the single human stakeholder's constraints, captured as explicit requirements in CLAUDE.md before the initiative begins.
