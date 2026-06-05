# Managing Architecture Decisions

**Theme:** Decisions & Governance
**Tier:** All tiers

## Principle

Architecture Decision Records (ADRs) are never edited to reverse a decision — accepted decisions are superseded by new ADRs, preserving the full history of what was decided and why. An RFC (Request for Comment) status with a hard expiry date governs the review period before a decision is finalized.

## When to apply

- Any time an architectural choice is made that would be costly or confusing to silently reverse later (technology selection, integration style, deployment model, data ownership boundary).
- When a previously accepted decision needs to change due to new requirements or new information.
- When a decision is uncertain enough that peer review is warranted before acceptance.

## Example

An ADR (ADR-67) documents the adoption of a federated service bus, status `accepted`. Six months later new scalability requirements make a single service bus preferable. The wrong move is to edit ADR-67. Instead, create ADR-82 describing the new decision and its justification, mark ADR-67 `superseded by ADR-82`, and mark ADR-82 `supersedes ADR-67`. Anyone who later reads ADR-67 immediately sees it is historical; ADR-82 explains the reversal. If the new ADR is still uncertain, set its status to `RFC by <date>` first — once that date passes with no blocking objections, advance it to `proposed` or `accepted`.

## Trade-off

Immutable-append semantics create ADR sprawl over time: a long-lived system may accumulate dozens of superseded records that must be skimmed past. The payoff is audit trail and context recovery — without it, a decision's original rationale disappears and the same debate recurs. Editing in place is faster but destroys history and confuses anyone who cross-referenced the old ADR number. Minor clarifications (adding context, tightening justification) that do not reverse the decision are the exception: edit the existing ADR freely.

## Heuristic

**Small:** Keep a single `decisions/` folder with numbered markdown ADRs; even a 3-file system benefits from the supersede chain so you don't re-litigate choices you already made.

**Medium:** Add the RFC-with-expiry status to gate decisions that affect more than one service or team; require at least one async review cycle before accepting.

**Big:** Enforce the full lifecycle (`RFC → proposed → accepted | superseded`) via an Architecture Review Board (ARB) or architecture guild; automate a lint/CI check that rejects any ADR whose status field is not one of the allowed values, and that flags `accepted` ADRs older than a configured age for review.

## Agent-build note

ADRs are high-value agent context: every session the agent starts cold, and a well-named, numbered `decisions/` directory is directly grep-able for rationale. Store ADRs in the repo root so the agent finds them without being told where to look. Reference ADR numbers in inline code comments near the code they govern (`// See ADR-67`) so a grep for the file reveals the decision without the agent needing to read the full doc tree. Use a CLAUDE.md entry pointing to the `decisions/` folder and naming the allowed status values — this makes the lifecycle an enforced convention the agent follows rather than one it invents. A Bash fitness gate (e.g., a pre-commit hook that validates ADR frontmatter schema with a small JSON Schema check) prevents the agent from accidentally producing malformed or status-less ADRs during fast sweeping changes. When an agent subagent is tasked with a large refactor, instruct it explicitly to create a new superseding ADR rather than edit an existing one, because the agent's default is to modify in place.
