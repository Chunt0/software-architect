# Is SOA Dead?

**Theme:** Architecture Styles
**Tier:** All tiers

## Principle

SOA (Service-Oriented Architecture) is not dead — it is a viable but narrow-fit style whose sweet spot is heterogeneous interoperability: many disparate systems (mainframes, legacy stacks, modern services) that must share core functionality through a high level of abstraction via an Enterprise Service Bus (ESB). Its demise on the hype curve came not from fundamental unsoundness but from overuse, misidentification with generic "web services," and the crushing coordination cost of enterprise-wide sharing.

## When to apply

Reach for SOA when the system must integrate many heterogeneous platforms (mainframe COBOL, AS/400 RPG, modern REST, etc.) in complex cross-system workflows, AND the organization already has or can sustain a large shared-services infrastructure. The trigger is: "multiple incompatible platforms must interoperate through a managed, versioned contract layer with protocol translation."

## Example

A large insurance company processes a claim that must call a mainframe for policy lookup, a C# service for compliance checks, a Java service for fraud scoring, and an AS/400 system for actuarial tables — all within one workflow. The ESB handles protocol transformation (SOAP to REST to proprietary binary), contract decoupling (each system evolves its interface independently), and orchestration of the multi-step workflow. Without the ESB abstraction layer, every consumer would need to know each provider's protocol and versioning policy directly.

## Trade-off

SOA earns five-star ratings for abstraction, complex workflow management, and integration/interoperability — better than any other architectural style on those dimensions. It earns one star for simplicity, agility, cost, and elasticity. The abstraction layer that enables heterogeneous integration also degrades performance (more hops, more transformation overhead) and slows change velocity: a single request can involve business users, enterprise shared-services teams, application teams, and infrastructure teams all coordinating to avoid breaking shared consumers. Budget and time overruns are the historical pattern, not the exception.

## Heuristic

- **Small:** Never. Complexity and ESB overhead dwarf any benefit at small scale.
- **Medium:** Only if the core problem is genuinely heterogeneous protocol/platform integration with shared enterprise services — not just "multiple services talking to each other" (that is microservices territory). Default to a simpler style.
- **Big:** Consider SOA specifically when the domain shape is "core shared functionality consumed by many heterogeneous enterprise systems." If the shape does not match, do not force it. If it does match (large insurance, large bank, legacy-heavy enterprise), SOA's abstraction and interoperability advantages are real and justify the cost.

## Agent-build note

SOA's coordination overhead is fundamentally a human-org problem — business owners, enterprise teams, application teams, and infrastructure teams synchronizing. An AI coding agent eliminates that human coordination friction, but the ESB complexity remains a genuine liability: deep abstraction stacks are hard to trace across a finite context window, metaprogramming in ESB configuration is nearly ungreppable, and multi-hop protocol transformation chains require end-to-end integration tests that are slow and brittle. If building SOA-like integration in a Claude Code context, encode the service taxonomy (business / enterprise / application / infrastructure service types) as explicit directory structure and naming conventions enforced via lint rules in CLAUDE.md, not informal documentation. Use fitness functions (Bash-run contract compatibility tests in CI) to catch breaking changes in shared enterprise services before they propagate. Prefer explicit orchestration code the agent can read and modify over implicit ESB routing rules buried in configuration files.
