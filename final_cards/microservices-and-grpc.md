# Microservices and gRPC

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle

gRPC (Google Remote Procedure Call) offers up to 10x lower latency than REST for inter-service communication by combining HTTP/2 persistent connections with Protocol Buffers (protobuf) as the serialization IDL. That performance gain comes at a direct cost: a client stub must be co-deployed with the calling service, increasing structural coupling between the two services. The decision is always performance versus coupling/cost, never a free win.

## When to apply

Reach for gRPC when a measurable latency budget is being exceeded on a hot inter-service call — for example, a wishlist service that must attach customer name on every retrieval and a 100 ms REST round-trip is too slow. Also the natural fit when fronting a shared data repository with a data service microservice, where the tight binding already exists and the performance penalty of REST is the remaining pain point.

## Example

A Customer Wishlist service must enrich every response with the customer name owned by a Customer Demographics service. The REST round-trip runs ~100 ms. Switching to gRPC drops that to ~10 ms or better. However, the Wishlist service now carries a gRPC stub representing Demographics, coupling the two. With multiple Demographics replicas, plain gRPC cannot load-balance — the persistent connection goes to one host. This requires switching to gRPC-LB (load-balanced gRPC), adding a per-service LB policy sidecar and a gRPC-LB-aware load balancer such as Traefik (T-R-A-E-F-I-K), which continuously polls replica health and directs the stub to the correct instance. That sidecar infrastructure is real cost and real operational complexity.

## Trade-off

- **Performance vs. coupling:** gRPC stubs hardwire a calling service to the interface contract of the called service. REST over a gateway keeps services more independent.
- **REST vs. gRPC-LB complexity:** Standard gRPC works peer-to-peer; horizontal scaling requires gRPC-LB with a sidecar policy server and a compliant load balancer. REST can route through standard HTTP load balancers with no extra components.
- **Cost:** Persistent HTTP/2 connections and sidecar processes per service instance add resource overhead that grows with replica count.
- **Best-fit zone:** Data services fronting shared databases (already tightly coupled) get gRPC's performance benefit with little additional coupling cost — this is the sweet spot.

## Heuristic

- **Small (homelab/local):** Avoid. A single replica needs no gRPC-LB; REST or in-process calls are far simpler and the latency budget rarely demands it.
- **Medium (POC/internal/small-audience):** Use gRPC only when a concrete latency problem exists on a specific call path, and only between two services — skip gRPC-LB complexity by running single replicas or accepting the limitation.
- **Big (enterprise):** gRPC is viable with discipline: instrument and justify the target call paths, deploy gRPC-LB sidecars, use a gRPC-LB-aware proxy (e.g., Traefik), and codify protobuf contracts with versioning gates. Prefer REST everywhere else.

Regardless of tier: data services fronting shared databases are always the strongest gRPC use case — tight coupling is already present; gRPC adds performance without adding new coupling.

## Agent-build note

An AI coding agent is particularly exposed to gRPC's coupling hazard because it makes fast sweeping changes across the repo. If a protobuf contract changes (field rename, type change, message removal), the agent may update the server-side definition and miss stale stubs in other services, silently breaking callers. Mitigate by: (1) keeping `.proto` files in a single canonical directory (e.g., `proto/`) that the agent can grep as a single source of truth; (2) adding a CI fitness gate (a Bash hook or pre-commit check) that regenerates all stubs and runs the build — compilation failure then flags contract drift automatically; (3) recording the gRPC-vs-REST decision per service boundary in CLAUDE.md with the rationale, so the agent doesn't re-litigate the choice each session. For gRPC-LB sidecar configuration, encode it in infrastructure-as-code (e.g., Helm values or Compose files) rather than ad-hoc scripts — the agent can read and diff structured files reliably. Avoid placing load-balancer routing logic in comments or docs; encode it as config the agent can parse and verify by running.
