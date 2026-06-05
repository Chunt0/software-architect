# Logical vs Physical Components

**Theme:** Components & Modeling
**Tier:** All tiers

## Principle
A logical architecture describes what a system does — its building blocks (components) and how they interconnect — completely independent of how it is deployed. A physical architecture describes the deployment artifacts: services, databases, load balancers, protocols, and gateways. Conflating the two causes architects to lose sight of business behavior when staring at infrastructure diagrams.

## When to apply
Reach for this distinction whenever a diagram of boxes and lines no longer answers "where does the customer notification logic live?" or "what handles ticket assignment?" — i.e., whenever the physical view has crowded out the behavioral view. Also apply it when deciding how many services to create: define the logical components first, then decide how to deploy them.

## Example
The SysOps Squad trouble-ticket system has a physical architecture with elastic load balancers, Cassandra, SimpleDB, and iOS/Android push servers — none of which reveals where survey logic or ticket assignment lives. The logical architecture cuts across that entirely: a Customer domain (registration, profile), a Ticketing domain (create ticket, assign, notify, route, complete), and a Survey domain (sender, receiver). Those three domains can then be deployed as a monolith (all together), as coarse-grained services (one deployment per domain — service-based architecture), or as fine-grained microservices (one deployment per component). The logical view stays stable; only the physical mapping changes. In a payment-processing service, the directory `orderEntry/ordering/payment/` is the physical manifestation of the Payment Processing logical component — the leaf namespace is the component.

## Trade-off
Maintaining two views costs modeling effort. Skip the logical view and the codebase structure drifts from business intent, making it hard to answer "what does this service actually do?" Skip the physical view and you cannot reason about deployment topology, data gravity, or protocol choices. The risk of under-investing in the logical view is stealth big-ball-of-mud: developers add code to the wrong namespace because there is no authoritative map of what belongs where. The risk of over-investing is analysis paralysis before any code ships.

## Heuristic
Start every design session with the logical architecture; never let physical concerns (database choice, protocol) enter that diagram. Logical components map to directory/namespace leaf nodes in the codebase — if source code cannot be unambiguously placed in a namespace, the logical decomposition is incomplete.

- **Small:** One logical diagram is enough; skip a formal physical diagram — a README note on "deployed as a single process" suffices.
- **Medium:** Produce both views. The logical diagram is the source of truth for domain boundaries; the physical diagram tracks only the real deployment decisions made so far.
- **Big:** Both views are mandatory and should be kept in sync. Logical components drive team ownership; physical components drive operational runbooks and SLAs. Divergence is a governance signal.

## Agent-build note
An AI agent navigates by grep and directory structure, not by reading docs. This makes the logical-to-physical mapping load-bearing: the namespace/directory tree is the agent's map of what the system does. Every logical component must have a single, unambiguous home directory; "magic" routing or metaprogramming that places behavior somewhere invisible to a recursive grep is especially dangerous because the agent cannot infer intent from convention it cannot see. Encode the logical structure in enforced directory conventions (a lint rule or CI gate that rejects files placed outside their component namespace) rather than a written guideline the agent will forget between sessions. Store the logical architecture diagram or a component registry in `CLAUDE.md` so the agent has a first-class context artifact for "where does X belong?" without reading the whole repo. When using subagents to fan out work across domains, align subagent task boundaries to logical component/domain boundaries — this keeps each subagent's scope within a bounded context window and limits blast radius when a subagent makes a sweeping change.
