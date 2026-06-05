# Domain vs Technical Partitioning

**Theme:** Coupling & Modularity
**Tier:** All tiers

## Principle
Technical partitioning (layered, pipeline) structures modules by technical role — presentation, business, persistence — scattering a single domain across the entire application and making the deployment unit the whole app. Domain partitioning (modular monolith, service-based, microservices) structures modules by business capability, so the change scope collapses to a single domain and its deployment unit shrinks accordingly. Choose the partitioning axis that matches where your changes actually live.

## When to apply
Reach for this decision when defining the top-level module or service structure of a new system, when diagnosing why a "small" feature change requires touching and redeploying unrelated parts of the application, or when evaluating whether to extract services. The trigger question is: do most changes cross multiple technical layers to serve one domain, or do they cross multiple domains to serve one technical concern?

## Example
Adding an expiration date to wishlist items in a layered (technically partitioned) architecture forces changes in the database layer (new column), persistence layer (modified SQL), services layer (date-formatting utility), business layer (expiry rules), and presentation layer (screen update) — and then redeploys the whole application, including unrelated shipping and payment domains. In a service-based (domain-partitioned) architecture, the same change touches only the customer service and its paired UI, deployed independently. Namespace structure reveals the choice: `app.presentation.customer` vs `app.customer.presentation` — the second node in the package path signals which axis is primary.

## Trade-off
Domain partitioning tightens the change-scope and reduces blast radius but requires upfront investment in identifying and stabilizing domain boundaries; premature domain decomposition creates false seams that couple more than they isolate. Technical partitioning is simpler to start with and remains the right choice when the dominant change type is technical rather than domain-level — for example, swapping a database engine or replacing a UI framework, where a single technical layer is the natural unit of replacement. Hybrid architectures (event-driven, space-based, microkernel) sit on a spectrum and inherit properties of both.

## Heuristic
Let the dominant change driver govern the partitioning axis.

- **Small (homelab/local):** Technical partitioning (layered monolith) is fine; the single-process context means full redeployment is cheap. Use domain-named packages internally so a later extraction is straightforward.
- **Medium (POC/internal/small-audience):** Default to domain partitioning via a modular monolith or service-based architecture; the independent deployability payoff exceeds the boundary-design cost as soon as more than one domain is actively changing.
- **Big (enterprise):** Domain partitioning is required at the coarse-grained service level; enforce it via package/module lint gates that prevent cross-domain imports and flag any class or namespace whose second path node is a technical layer rather than a domain name.

## Agent-build note
Domain partitioning directly addresses the agent's bounded-context window problem: a domain-partitioned module contains all the files needed for a feature change, so the agent can complete a task by reading a small, coherent subtree rather than traversing presentation, business, and persistence folders across the whole repo. Encode the chosen axis in CLAUDE.md ("top-level packages are domain names; technical sub-layers live beneath them") so it is recovered as agent context on every session. Add a lint or fitness-function gate (run via Bash in CI) that rejects any new top-level package whose name is a technical role (e.g., `controllers`, `repositories`, `utils` at root level) rather than a domain name — this turns the architectural decision into an enforced invariant rather than a convention the agent can drift from. When scoping a refactor, the agent should grep for the domain name as the second namespace node to confirm change scope before making sweeping edits.
