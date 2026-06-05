# Risk Storming for Architects

**Theme:** Decisions & Governance
**Tier:** All tiers

## Principle
Risk storming is a structured, collaborative technique for identifying architectural risk by having participants assess independently first (to prevent anchoring bias), then converge in a group session to surface consensus and resolve disagreements. Risk is rated by multiplying overall impact (1–3) by likelihood (1–3), yielding low (1–2), medium (3–4), or high (6–9) scores. Running it periodically — not just at architecture inception — keeps the risk picture current as the system, technology, or business evolves.

## When to apply
Trigger risk storming whenever an architecture is being designed, significantly changed, or has absorbed meaningful technology or business changes. Run a focused session scoped to a single architectural characteristic (e.g., availability, scalability, security) rather than the whole system at once. Also trigger when any team member — or agent — encounters an unfamiliar or unproven technology in the design; unknown technology automatically receives a high-risk rating.

## Example
A system uses an elastic load balancer, a Squid proxy tier, push-notification servers (PPNS), Redis cache, and Cassandra storage. In phase one, one participant marks the elastic load balancers as high risk (score 9); two others mark them medium (score 3). In phase two, the disagreement surfaces: all parties agree the impact is high, but historical metrics show the load balancers have never gone down, making likelihood low — consensus lands at medium (3). Separately, a developer asks "what is Redis?" — revealing the architect assumed team familiarity with the technology. That unfamiliarity alone elevates Redis to high risk (6–9) regardless of the technology's actual reliability, because unproven or unknown technology is inherently high risk.

## Trade-off
Risk storming trades time for reduced subjectivity: a session with 3–6 people takes roughly an hour per scoped characteristic. Limiting sessions to a single criterion (e.g., one session for availability, a separate one for security) keeps them tractable but means full coverage requires multiple sessions over time. Skipping phase one (individual analysis) collapses the process into a group discussion that suffers anchoring bias — whoever speaks first dominates the risk map. Including developers costs coordination overhead but surfaces implementation-level risks that architects miss, and generates architectural buy-in from the development team.

## Heuristic
Scope every risk storming session to one architectural characteristic at a time. Use the impact × likelihood matrix: 1–2 = green (low), 3–4 = yellow (medium), 6–9 = red (high). Any unknown or unproven technology automatically starts at red. Run phase one individually before the group session — no exceptions.

- **Small (homelab/local):** A solo 15-minute review against the impact × likelihood matrix is sufficient; no group session needed, but still separate the "identify" pass from the "rate" pass to avoid self-anchoring.
- **Medium (POC/internal/small-audience):** Run a lightweight two-phase session with 2–3 stakeholders; scope to the one or two characteristics that matter most (e.g., reliability, security). One session at design time plus one after the first major change is usually adequate.
- **Big (enterprise):** Run full risk storming sessions with 3–6 participants (including architects, operations, data, and developers) for each significant characteristic. Schedule sessions periodically as part of architecture governance — not just at project inception.

## Agent-build note
When an AI coding agent is the sole builder, the "individual phase" of risk storming collapses — there is no team of people to bias. Instead, encode the risk matrix and known high-risk triggers directly as a fitness function the agent runs via Bash: a script that scans the architecture diagrams, dependency manifests, or CLAUDE.md for flagged conditions (unproven dependencies, single points of failure in critical paths, missing circuit breakers) and outputs a risk score per characteristic. Store the current risk map in CLAUDE.md so it survives context resets; the agent can re-read it at the start of any architecture-modifying session. Because the agent cannot ask a developer "have you used this technology?", add an explicit check in CI or a pre-commit hook that flags any new dependency not listed in a known-technologies allowlist in the repo — that gate replicates the "unknown technology = high risk" rule without relying on human conversation. For big-tier systems, consider a subagent fan-out where separate agent invocations independently assess different architectural characteristics (availability, security, scalability) before a synthesis pass, preserving the spirit of independent individual assessment.
