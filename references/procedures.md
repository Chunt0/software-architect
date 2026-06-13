# Architect Procedures (Runnable Playbooks)

Invokable, step-by-step procedures the agent runs during design/review. Each links to
the card(s) that justify it. All are tier-aware — scale the ceremony to the tier and to
how reversible the decision is (two-way vs one-way door).

---

## 1. Identify & prioritize architecture characteristics
*Run this FIRST on any new design — before naming a style. Avoids Cart-Before-the-Horse.*
Cards: `identifying-characteristics`, `recast-drivers` (Eliciting Drivers), `tradeoff-analysis`.

1. **Gather drivers from three sources only:** the problem domain (what this kind of
   system inherently needs), explicit written requirements (stated quantities/constraints),
   and the human stakeholder's own words.
2. **Translate stakeholder language → characteristics.** "Aggressively expanding" →
   scalability. "User satisfaction is paramount" → performance, availability, fault
   tolerance. "Time to market" → maintainability, testability, deployability.
3. **Category scan** to avoid blind spots — walk every category, not just the obvious one:
   - **operational** — responsiveness, availability, scalability, integrity, fault tolerance
   - **process** — maintainability, testability, deployability, extensibility
   - **structural** — modularity, portability, interoperability, evolvability
   - **cross-cutting (easy to forget — scan these explicitly):**
     - **security** — what trust boundaries exist, where authN/authZ must live, what data is sensitive (STRIDE at design time — reason from your own knowledge)
     - **cost** — the recurring cost profile this design commits to; cheapest design that meets the drivers (idle cost is a design constraint)
     - **observability / operability** — can it be debugged and measured in production (logs/metrics/traces + correlation ID, SLOs/error budgets)
     - **data gravity** — where the data lives and what it pulls toward it (choose a store by access pattern, not familiarity)
   For an **agent-built** system, also weigh the agent-facing characteristics implicitly: greppability, locality (fits the context window), and runnable verifiability are real drivers even when no stakeholder names them.
4. **Cap at 7 driving characteristics.** If more, force a vote-off; record the rest as
   "others considered" (they break ties).
5. **Pick the top 3** (unordered) — these are the tiebreakers for every later decision.
6. **Output:** write the list (and the top 3) to the ADR or to `CLAUDE.md` so the next
   agent session inherits the drivers. *Small:* do this mentally. *Medium:* a real
   worksheet, expect 3–5. *Big:* worksheet + stakeholder session, revisit periodically.

---

## 2. Trade-off analysis
*Run when a decision has 2+ plausible options pulling different directions.*
Cards: `tradeoff-analysis`, `identifying-characteristics`.

1. **Anchor to a concrete business driver** — never compare options in the abstract.
2. **Derive the competing characteristics** that driver requires (the axes the trade-off
   lives on).
3. **Enumerate 2–3 concrete change scenarios** per option (e.g. "add a new payment type",
   "credit-card rule changes"). Walk each option through each scenario.
4. **Build the trade-off table:** option × characteristic, marking win/lose and *what is
   sacrificed*. Name the sacrifice explicitly — every option has one (the Vasa sank from
   refusing to pick).
5. **Choose by fit to the driver**, not by "best overall."
6. **Quantitative vs qualitative:** if a system is already running, use metrics
   (response time, error rates, CPU/mem). If designing fresh, use structured qualitative
   comparison (star ratings, comparison matrix). Pick by what data exists.
7. *Small:* a one-pager (driver → characteristics → options → explicit sacrifice).
   *Medium:* scenario table + async written review. *Big:* iterative ATAM + CBAM
   (cost-benefit) together; feed into risk storming.

---

## 3. Risk assessment & risk storming
*Run on significant structural decisions, before high-load/compliance territory, and on a recurring cadence.*
Cards: `risk-storming-for-architects`, `a-framework-for-stressor-analysis`, `residuality-theory`.

1. **Scope** to one architecture characteristic at a time (availability, scalability,
   security…) and one context level (per-service for resolution, per-domain for
   cross-cutting workflow risk).
2. **Build the matrix:** (context scope) rows × (characteristics) columns.
3. **Score each cell = impact × likelihood**, each 1–3 → low (1–2), medium (3–4),
   high (6–9). **Unknown/unproven technology is automatically high risk**, regardless of
   its actual reliability — for an agent, "have I built with this before in this repo?"
   is the relevant unknown.
4. **Assess independently first, then converge** (the storming step prevents anchoring).
   In a solo-agent context, generate the assessment, then *adversarially re-score* it from
   a skeptical second pass — or spawn a subagent to re-rate independently and reconcile.
5. **Sum rows and columns** — the highest totals are your priority investments (often
   invisible without the aggregated view).
6. **Wire fitness functions** for high cells (score ≥ 6) so risk is measured continuously,
   not as a stale snapshot — see Procedure 5.
7. *Small:* 3×3 matrix, manual spot-checks. *Medium:* full matrix + threshold gates on
   ≥6 cells, review per milestone. *Big:* living matrix in-repo, trend + threshold fitness
   functions in CI, any score-9 cell triggers a mitigation workstream.

---

## 4. Write an Architecture Decision Record (ADR)
*The single highest-value artifact. Run after any non-trivial / hard-to-reverse decision.*
Cards: `adrs`, `arch-as-code`.

1. **One ADR per decision**, numbered, in `docs/adr/NNNN-title.md` (flat `docs/decisions/`
   is fine at small tier).
2. **Sections:** Context (forces, constraints, what's true today) · Decision (affirmative
   voice — "We will…", never "We should consider…") · Alternatives rejected · Consequences
   (what becomes true, including required structural work) · Status
   (proposed → accepted → superseded).
3. **Never mutate a closed ADR.** Reverse by writing a *new* ADR that supersedes it; mark
   the old "superseded by ADR-N". History stays intact — and the next agent session reads
   the chain to recover intent.
4. **Pair with implementation** when the decision requires structural change: capture the
   work as a concrete task referencing the ADR number (the "architecture story" — framed
   "I need to [action] to [justification], Ref: ADR-NNNN").
5. **Big tier:** add a "measurements" section linking the fitness functions that enforce
   the decision; track review-board approval in metadata.
6. **Agent note:** the ADR is how a future session knows *why* — without it the agent will
   re-litigate or silently undo sound decisions. Treat ADRs as load-bearing agent memory,
   alongside `CLAUDE.md`.

---

## 5. Turn a decision into an enforced guardrail (fitness function)
*Run whenever an ADR restricts structure/placement/access, or a characteristic risks silent regression.*
Cards: `fitness-functions`, `arch-as-code`.

1. **Only gate measurable, significant characteristics at real risk of silent regression** —
   don't gate everything.
2. **Pick the mechanism the agent cannot bypass:** a type/schema, a lint rule, an
   ArchUnit/NetArchTest-style structural test, or a Bash-run check in CI. "A failing test
   is the only boundary an agent cannot forget."
3. **Triggered vs continuous:** triggered (run in CI on change) for structural/process
   rules — layer dependencies, module boundaries, contract schemas. Continuous (against
   live data) for operational metrics — latency p95, error rate — that need production
   signal.
4. **Wire it into Claude Code:** add the check to CI and/or a hook in
   `.claude/settings.json` so it runs automatically; record the baseline/threshold in
   `CLAUDE.md` so the agent reads it at session start.
5. **Name files greppably** (`contract-v2.json`, `arch-rules.test.ts`) — discoverable by
   search, no magic.
6. *Small:* a single Bash assertion or test is plenty. *Medium:* threshold gates on the
   top risks in CI. *Big:* trend + threshold fitness functions across the matrix, tied to
   ADR "measurements".
