# Bounded Contexts & Context Mapping

**Theme:** Domain-Driven Design
**Tier:** All tiers

## Principle
A bounded context is an explicit boundary within which one domain model and one ubiquitous language are internally consistent; the same word ("order", "account", "user") can legitimately mean different things across different contexts. Context-mapping patterns define how two contexts integrate: partnership, shared kernel, customer/supplier, conformist, anticorruption layer (ACL), open-host service, published language, and separate ways. The boundary is the unit of ownership, deployment, and isolation — not the class, not the service, not the repo.

## When to apply
Apply when the codebase contains the same term carrying different meanings in different parts of the system, or when one team's model is leaking into another's and causing coupling. The trigger is: "Two areas of the system use the same word to mean subtly different things, and changes in one keep breaking the other." Do NOT apply when the domain is genuinely uniform and small — forcing context splits on a single coherent model adds indirection with no payoff.

## Example
An e-commerce system has a `Customer` in Sales (a prospect with a lifecycle and a credit limit) and a `Customer` in Fulfillment (a shipping destination with an address). Treating these as the same entity means every field change in one context ripples into the other. Drawing an explicit boundary puts a translation layer — an ACL — between them. The Fulfillment context receives an event from Sales and maps it to its own `ShippingRecipient` type. Each side can evolve independently; the contract is the published event schema, not shared classes.

## Trade-off
Explicit boundaries cost translation logic at every integration point. An ACL that is too thick becomes its own maintenance burden. Shared kernel reduces translation but creates tight coupling between teams. The gain — independent evolvability and model clarity — is only worth the overhead when the models genuinely diverge; premature context splitting creates seams with no semantic difference on either side.

## Heuristic
**Small:** One bounded context per project is almost always correct. Use a single coherent model. Add a second context only when two genuinely alien sub-domains share a codebase (e.g., billing grafted onto a logistics tool). Name the context explicitly in a top-level directory and a short CLAUDE.md entry.
**Medium:** Identify two to four contexts via event-storming or a vocabulary audit. Draw the context map before splitting services — context boundaries are the right input to service boundaries, not the reverse. Enforce the boundary with package/module rules and a lightweight ACL at integration points.
**Big:** Context mapping is a first-class architectural artifact. Every context has an explicit relationship type with every other context it touches. ACLs and published languages are versioned and owned. The context map is reviewed at architectural fitness-function gates before merges that touch integration code.

## Agent-build note
A bounded context is the natural locality boundary that fits an agent's context window: the agent can reason coherently about one model without needing to load the entire system. But agents leak models mechanically — they pattern-match on shared field names and silently reuse a class from the wrong context. Prevent this with enforced module boundaries: a linter rule or import-restrict config that fails CI when code from Context A imports directly from Context B's internal packages. Make the context map machine-readable — a `context-map.yaml` at the repo root that names each context and its integration pattern — so a single grep shows the full picture. Put the ubiquitous language for each context in its CLAUDE.md so the agent uses the right vocabulary when generating code. Every ACL between contexts should be a named, typed adapter class or schema file the agent can locate by grep, not an implicit convention buried in prose documentation. When an agent adds a field to a shared type, a fitness function that checks context-boundary violations should catch the leak in CI before it reaches review.
