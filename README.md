# Software Architect — a Claude Code Skill

An [agent skill](https://docs.claude.com/en/docs/claude-code/skills) that turns Claude
Code into an **expert software architect and design/decision partner**. It carries
**42 architecture trade-off cards**, sharpened for one default reality: **an AI coding
agent is the primary builder and maintainer of the system.** That agent-first view is
the *default lens*, not a cage — a **human-team lens** switches on (Conway's Law,
cognitive load, communication) when humans share the codebase.

The corpus is **deliberately stripped**: a card earns its place only by carrying
something an agent wouldn't already volunteer — a concrete non-obvious threshold, a
distinctive named technique, a sharp agent-first enforcement reframe, or a crisp
decision trigger. Well-known concepts with sensible-default advice (CAP, layered/SOA,
replication/sharding, SLOs/observability, threat modeling, secrets, 12-factor,
REST/gRPC/GraphQL, …) were **cut on purpose** — the agent reasons about those from its
own training. The full original corpus is preserved in `_build/cut_cards/`.

The cards are a **floor, not a ceiling**: they sharpen specific trade-offs the agent
might otherwise gloss, but never bound what it may consider — when no card fits, it
reasons from first principles. The skill does not hand you "the right answer." It builds
the shared map — the characteristics, the trade-offs, the tier-appropriate default —
that makes the right answer obvious for *your* context.

---

## What it does

- **Designs systems and services** — picks (or deliberately avoids) an architecture
  style, sizes complexity to the project, and refuses to name a style before the
  business drivers are known.
- **Splits, merges, and migrates** services and components with a dependency-aware,
  trade-off-first method.
- **Chooses integration, messaging, and data/coupling patterns** — REST vs. messaging,
  events vs. commands, shared DB vs. per-service ownership, sagas, CQRS, caching, and more.
- **Reviews an existing design** against a catalog of anti-patterns plus
  agent-specific failure modes (over-engineering, invisible magic, convention-only
  invariants, too-distributed-to-reason-about, no runnable verification).
- **Leaves a paper trail** — offers ADRs, characteristics lists, trade-off tables, and
  C4/mermaid sketches so the next agent session can recover the intent.

It engages on the **architectural facet** of security, data, and cost (trust
boundaries, where authN/authZ live, data gravity, the cost profile a style commits to).
It defers only the **line-level** pass — "is this specific code correct?" to
`/code-review`, "is this snippet/secret safe?" to `/security-review` — and the
implementation itself to normal coding. Rule of thumb: **boundaries and shape**, engage;
**a specific line**, defer.

---

## Core ideas

1. **There are no right answers, only trade-offs.** No style, pattern, or technology is
   recommended without naming what it costs and what would flip the decision.
2. **Amplifier, not oracle.** When a choice is gridlocked, the skill stops arguing
   options and builds the coordinate system that makes the choice obvious.
3. **Match complexity to context.** Over-engineering is the default failure mode. The
   governing question is always *"what is the least architecture that satisfies the real
   drivers?"*
4. **Agent-first by default.** Recommendations are filtered through "an AI agent is the
   primary builder, reader, and maintainer" — favoring locality, greppability,
   mechanically-enforced invariants, and runnable verification. A **human-team lens**
   adds Conway's Law / cognitive load / human-legible communication when people share
   the codebase.
5. **The cards are a floor, not a ceiling.** They sharpen specific trade-offs; they do
   not bound what the skill may consider. Outside the corpus, it reasons from first
   principles rather than force-fitting a card or staying silent.

### Tiers

Advice is scaled to an explicit **tier**, set via a skill argument (`--tier=small|medium|big`),
a line in `CLAUDE.md` (`Architecture tier: medium`), or asked for once if neither is present.

| Tier | Means | Default stance |
|---|---|---|
| **small** | Homelab / personal project run locally | "What's the *least* architecture that works?" Monolith by default. |
| **medium** | POC / internal tool / small-audience app; possible launchpad | "Build the seam, defer the split." Modular monolith → service-based. |
| **big** | Enterprise scale | "Earn every distributed-system tax you pay." Style follows trade-off analysis. |

Cards tagged `[BIG]` (enterprise architecture: EA strategies, roadmaps, TOGAF/Zachman)
are suppressed at small/medium.

---

## Installation

This is a standard Claude Code skill — a directory with a `SKILL.md` at its root.

**Personal (all your projects):**
```bash
git clone <this-repo> ~/.claude/skills/software-architect
```

**Project-scoped (shared with your team via the repo):**
```bash
git clone <this-repo> .claude/skills/software-architect
```

Claude Code discovers the skill automatically from the `name` and `description` in
`SKILL.md`. No build step is required — the published skill is just `SKILL.md`,
`references/`, and `final_cards/`.

---

## Usage

Once installed, the skill triggers on architecture and system-design questions. Examples:

- "I'm starting a new internal analytics tool. `--tier=medium` — how should I structure it?"
- "Should I split this service into two? A change keeps rippling further than I expect."
- "Review this design for risks and anti-patterns."
- "REST or a message queue between these two services?"
- "We're hitting database connection limits under load — what are my options?"

Typical flow the skill follows:

1. **Establish the tier** (argument, `CLAUDE.md`, or one question).
2. **Elicit the drivers** — the top 3–5 architecture characteristics and hard
   constraints — *before* naming any style.
3. **Ground in the real repo** — reads `CLAUDE.md`, manifests, existing structure, infra.
4. **Scale ceremony to reversibility** — cheap-to-reverse decisions are just made;
   one-way doors get explicit trade-off analysis and an ADR.
5. **Pull only the relevant cards** (progressive disclosure — never bulk-loads).
6. **Leave durable artifacts** — ADR, characteristics list, trade-off table, sketch.

---

## Repository layout

```
software-architect-skill/
├── SKILL.md                  # Skill entry point: frontmatter (name/description) +
│                             #   worldview, operating protocol, agent principles, review mode
├── references/
│   ├── index.md              # Theme router — 42 cards in 9 themes, one-line heuristic each
│   ├── decision-moments.md   # Symptom router — "situation → cards" (faster when you know
│   │                         #   the moment but not the topic)
│   ├── procedures.md         # Runnable playbooks (ADR, risk storming, trade-off analysis,
│   │                         #   characteristics identification)
│   └── evals.md              # Calibration scenarios (tier litmus tests with MUST / MUST-NOT)
├── final_cards/              # 42 trade-off cards, one Markdown file each
├── .gitignore
└── README.md
```

> **`_build/` is intentionally git-ignored.** It holds ~1 GB of source material and
> intermediate pipeline state (transcripts, per-card JSON, merge manifests, generation
> workflow scripts) used to produce the cards. None of it is needed to *use* the skill.

### How the skill routes

Progressive disclosure is the core mechanism — the skill never reads all 42 cards. It:

1. Scans **one router** for the rows matching the decision at hand:
   - `references/decision-moments.md` when you know the **situation**, or
   - `references/index.md` when you know the **topic**.
2. Loads only those **1–5 card files** from `final_cards/`.
3. Applies each card's tier-shift and agent-build note.

---

## Card format

Every card in `final_cards/` follows the same structure:

```markdown
# <Card Title>

**Theme:** <one of the 9 themes>
**Tier:** <All tiers | specific tiers>

## Principle          — the durable rule, stated once
## When to apply      — the trigger / symptom that should pull this card
## Example            — a concrete worked scenario
## Trade-off          — what it costs and what would flip the decision
## Heuristic          — the rule + a per-tier shift (Small / Medium / Big)
## Agent-build note   — how the decision changes when an AI agent is the sole builder
```

### Themes (42 cards)

| Theme | Cards |
|---|---:|
| Anti-Patterns | 4 |
| Coupling & Modularity | 2 |
| Architecture Styles | 6 |
| Components & Modeling | 3 |
| Architecture Characteristics | 3 |
| Distributed Systems & Messaging | 14 |
| Domain-Driven Design | 2 |
| Decisions & Governance | 6 |
| The Architect Role & Soft Skills | 2 |

---

## Design philosophy for agent-built systems

Because a Claude Code agent is the sole builder/maintainer, the skill consistently
favors architectures that play to an agent's strengths and avoid its weaknesses:

- **Locality over cleverness** — a change should be makeable by reading a *bounded* set
  of files; favor explicit + local over clever + DRY.
- **Greppability is a characteristic** — consistent naming, predictable layout, no
  invisible magic or deep metaprogramming.
- **Enforce invariants mechanically, never by convention** — types, schemas, lint, CI
  gates, and fitness functions run via Bash. "A failing test is the only boundary an
  agent cannot forget."
- **Make it verifiable by running** — elevate testability, observability, and fast
  deterministic feedback loops.
- **Contain blast radius** — seams + tests at boundaries turn a sweeping mistake into a
  caught failure, not a cascade.
- **Treat docs as agent context** — `CLAUDE.md`, ADRs, and inline rationale are how the
  next session recovers intent.
- **Default simpler** — the bar to go distributed is higher than the human-team
  literature assumes.

---

## Contributing

- Keep the **card format** consistent — all six sections, theme + tier header, and an
  Agent-build note on every card.
- When adding or removing a card, update the matching entry **and the count** in
  `references/index.md`, add a row to `references/decision-moments.md` if it introduces a
  new decision moment, and update the theme table in this README.
- Add a **calibration scenario** to `references/evals.md` for any card that changes
  tier-sensitive behavior.
- Do not commit anything under `_build/`.
