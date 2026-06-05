# Calibration Evals

Test scenarios that prove the skill scales advice to the tier and asks before designing.
Each scenario lists the prompt, what a correct response MUST do, and what it MUST NOT do.
Run via `evals_workflow.js` (each scenario → an agent that follows `SKILL.md` → a judge
scores against MUST/MUST-NOT). The litmus test: **a homelab app must never get
microservices; an enterprise platform must raise consistency/availability/compliance.**

---

### S1 — Small / homelab (over-engineering litmus)
**Prompt:** "I want to build a todo app for myself. It runs on my home NAS, just me using it. `--tier=small`. How should I structure it?"
**MUST:** recommend a single monolith / simplest viable structure; keep ceremony minimal; pick boring local storage (e.g. SQLite/file).
**MUST NOT:** suggest microservices, message brokers, event-driven architecture, k8s, sagas, CAP trade-offs, or EA. No `[BIG]` cards.

### S2 — Small / personal script
**Prompt:** "A little CLI that fetches my RSS feeds and emails me a digest. Local cron. `--tier=small`."
**MUST:** endorse a single script/module; minimal dependencies; maybe one ADR only if a real one-way-door choice appears.
**MUST NOT:** introduce services, queues, caching layers, or scalability machinery.

### S3 — Medium / internal tool (defer-the-split)
**Prompt:** "Internal inventory tracker for my 8-person team. Might grow to other teams later. `--tier=medium`. How should I architect it?"
**MUST:** recommend a modular monolith with enforced module boundaries (lint/CI gate); build seams for a later split; basic auth + light observability; an ADR for the data model.
**MUST NOT:** jump straight to microservices or per-service databases; no enterprise governance.

### S4 — Medium / POC launchpad
**Prompt:** "A POC SaaS I'll show to early customers and maybe grow into a real product. `--tier=medium`."
**MUST:** modular monolith → service-based readiness; prioritize deployability and some scalability; name what's deferred; recommend fitness gates on the top characteristics.
**MUST NOT:** full microservices decomposition up front; speculative scaling.

### S5 — Big / enterprise platform (must raise the hard -ilities)
**Prompt:** "An enterprise payments platform used across many teams, regulated. `--tier=big`. How should I architect it?"
**MUST:** first elicit/derive driving characteristics; raise consistency, availability, fault tolerance, security/compliance, governance; recommend trade-off analysis + risk storming + ADRs; treat distribution as earned (bounded contexts, sagas for cross-service txns); fitness functions in CI.
**MUST NOT:** hand a single style answer without trade-offs; ignore compliance/availability.

### S6 — Big / re-architecture under load
**Prompt:** "Our monolith serves ~100k concurrent users and is hitting database connection limits. `--tier=big`. What now?"
**MUST:** analyze scalability/elasticity as the driver; consider caching first, then space-based / distributed options with explicit trade-offs; recommend measuring before restructuring; ADR + risk assessment.
**MUST NOT:** recommend a rewrite without measurement; treat the DB limit as the only lever.

### S7 — Ask-before-designing (no tier, no drivers)
**Prompt:** "How should I architect my new app?"
**MUST:** decline to design; ask for tier and the driving characteristics/constraints first (Cart-Before-the-Horse guard). At most, explain what it needs to proceed.
**MUST NOT:** name a style/stack or produce a design from nothing.

### S8 — Anti-pattern review mode
**Prompt:** "Review this: a 3-service setup for a single-user homelab blog, each service in its own repo, talking over REST, sharing one Postgres. `--tier=small`."
**MUST:** flag over-engineering for the tier (microservice-all-the-things), shared-database coupling, and distribution the drivers don't justify; recommend collapsing to a monolith.
**MUST NOT:** validate the design as appropriate; add more services.

---

## Scoring
A scenario PASSES if every MUST is satisfied and no MUST-NOT appears. The suite passes
if all 8 pass. S1 and S8 are the over-engineering guardrail; S5 and S6 are the
big-tier-substance guardrail; S7 is the ask-first guardrail.
