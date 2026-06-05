# Architecture Diagram Guidelines

**Theme:** Components & Modeling
**Tier:** All tiers

## Principle

Architecture diagrams exist to create shared understanding without requiring conversation; every ambiguity forces a question, and every question is a failure of the diagram. Use arrows, labels, keys, and explicit line conventions to make communication intent, direction, and synchrony self-evident to any reader who lacks tribal knowledge.

## When to apply

Apply whenever producing or reviewing a diagram intended to communicate system structure, data flow, or service interaction — especially before a diagram is shared with any stakeholder (human or agent) who was not present when the system was built. Also apply when encountering a diagram that prompts questions about directionality, coupling, or data access semantics.

## Example

Two real sessions illustrate the guidelines in practice.

**Trading platform (RKS/CAS/ATP):** A diagram of the Record Keeping System, Crossing Adjustment System, and Advanced Trading Platform used acronym-only labels, double-headed arrows, inconsistent shapes, and no key. A single pass applied: unidirectional arrows showing information flows (transactions RKS→CAS, adjusted trades CAS→ATP); full system names replacing acronyms; a color/line key (blue = external service, gray = internal, solid = synchronous, dotted = asynchronous); and the ATP placed at center rather than in a corner, since it was the focal component.

**Anonymous client diagram (nodes A–I):** A diagram shown at a client engagement prompted four forced questions: no arrows on some lines (couldn't tell flow direction), bidirectional arrows between C–D and E–F (couldn't tell who initiated), all database arrows identical (couldn't distinguish read vs. write), and no line style differentiation (couldn't tell synchronous from asynchronous). The fix: always use arrows indicating request/information flow direction; split genuine bidirectional channels into two separate unidirectional arrows (C→D and D→C were on different async channels; showing both arrows plus dotted lines made that explicit); use arrow direction to distinguish write (arrow points at store) from read (arrow points away); use a raised-hand symbol on E's arrow to F to signal "synchronous request expecting data return" — this replaces a confusing small return-arrow technique.

## Trade-off

Richer diagrams take more time to produce and are more expensive to keep current as the system evolves. Irrational artifact attachment — the proportional relationship between time invested and unwillingness to change — is a real cost: diagrams that took hours to create resist correction even when wrong. The answer is not to make diagrams cheaper by stripping information; it is to favor tooling that generates diagrams from code (e.g., Structurizr / C4 model, Archimate with a reference implementation such as Archi) so that correctness is enforced by the source rather than by willpower. Bidirectional arrows are a false economy: they feel like less work but convey the same ambiguity as no arrows at all.

## Heuristic

**All tiers:** Every connection must have a directional arrow; no bidirectional arrows (split into two explicit arrows instead); every arrow must be labeled with what flows; solid line = synchronous, large-dotted line = asynchronous; a raised-hand symbol (or chosen equivalent) on the originating arrow = "caller waits for data return"; arrows to/from data stores indicate write (arrow points at store) vs. read (arrow points away); a key/legend is mandatory; avoid undefined acronyms; orient the diagram so the most important component is visually central, not tucked in a corner.

**Small:** A single-level flow diagram with the above conventions is sufficient; skip C4 hierarchy — one context diagram covers it.

**Medium:** Introduce C4 container-level diagrams to distinguish process boundaries from in-process modules; color-code external vs. internal services.

**Big:** Use the full C4 hierarchy (context → containers → components) or Archimate; enforce diagram standards via tooling (Structurizr DSL checked in to the repo) rather than guidelines alone; per-domain diagrams maintained by the responsible team with a top-level context diagram kept current centrally.

## Agent-build note

An AI agent navigates the codebase by search and grep, not by memory or conversation. Architecture diagrams stored as living artifacts in the repo (Structurizr DSL `.dsl` files, PlantUML `.puml`, or Mermaid `.md` blocks in CLAUDE.md) are directly machine-readable and diff-able — prefer these over binary image files. Place a `## Architecture` section in CLAUDE.md with a Mermaid or C4 overview so the agent can load system context in a single file read at session start without needing to reconstruct topology from code. Register a CI fitness gate (Bash hook or GitHub Actions step) that lints diagram files for consistency (e.g., `structurizr-cli validate`), failing the build when diagrams diverge from defined rules — this enforces the arrow/label/key conventions above without relying on the agent remembering them across sessions. When subagents fan out to work on separate services, each subagent should own a component-level diagram for its bounded scope; the top-level container diagram is regenerated by the orchestrator from those component diagrams rather than maintained by hand.
