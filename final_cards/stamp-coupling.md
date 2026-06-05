# Stamp Coupling

**Theme:** Coupling & Modularity
**Tier:** All tiers

## Principle
Stamp coupling occurs when a consumer receives an entire composite data structure but uses only a subset of its fields. The unused fields create a hidden dependency: any contract change to those fields — even ones the consumer never reads — can force the consumer to retest and redeploy, and every inter-service call wastes bandwidth proportional to the gap between payload size and what is actually needed.

## When to apply
Reach for this heuristic whenever one service (or module) calls another to retrieve a record and then plucks out one or a few fields. Also applies when reviewing any shared data contract (REST response body, gRPC message, event payload, shared struct/DTO) that crosses a service or module boundary — if the receiver doesn't consume the whole structure, stamp coupling is present.

## Example
A Wishlist service needs only a customer name. It calls the Profile service's standard REST endpoint, which returns a full 500 KB profile contract (ID, name, email, address, state_cd, etc.). At 2,000 requests/second the wishlist forces 1 GB/s of network traffic; the required payload is 200 bytes, producing 400 KB/s — a 2,500x overage. Worse, when the Profile team renames `state` to `state_cd` in their contract, Wishlist must adopt the new schema and redeploy even though it never touches that field. Both costs — bandwidth and unnecessary coupling to contract churn — stem from sharing the full composite structure.

## Trade-off
Dedicated narrow contracts (a purpose-built inter-service endpoint or messaging channel returning only `{id, name}`) eliminate both the bandwidth waste and the contract-change cascade, but add a new endpoint to maintain per consuming relationship, increasing surface area on the provider side. Field-selector query parameters (e.g., `?fields=name`) solve bandwidth but leave stamp coupling intact — the consumer still depends on the same schema versioning. GraphQL resolves stamp coupling and partially addresses bandwidth, but requires a GraphQL server and shifts schema governance complexity. There is no option that is free: the real trade-off is provider complexity vs. consumer isolation.

## Heuristic
Pass only what the receiver needs across any hard boundary.

- **Small (homelab/local):** Stamp coupling inside a monolith or local-process boundary is usually harmless — shared structs are cheap and contract churn stays in one codebase. No action needed unless the module is a clear candidate for future extraction.
- **Medium (POC/internal/small-audience):** Tolerate it within bounded contexts, but eliminate it at service boundaries with dedicated narrow contracts or field selectors before load grows. Bandwidth costs and cascade redeploys hurt even at modest scale.
- **Big (enterprise/high-throughput):** Stamp coupling at service boundaries is a structural defect. Mandate purpose-built inter-service contracts (ideally via messaging with a lean payload schema), enforce via schema registry, and treat any payload where consumer field-usage is under ~50% of total fields as a smell requiring a dedicated endpoint.

## Agent-build note
An AI agent navigating a large codebase by grep will tend to reuse whatever existing DTO or response type already exists — the path of least resistance is stamp coupling. Counteract this with enforced mechanisms rather than convention: define narrow interface types (e.g., `WishlistProfileView { id, name }`) in a dedicated contracts file and use type-system or schema validation to prevent callers from importing the fat domain object across service boundaries. Add a fitness function (a Bash-runnable lint or import-graph check in CI) that asserts no cross-service import of full domain entities. Document the rationale for each narrow contract inline or in CLAUDE.md so the agent can recover intent across sessions without inferring it from the shape of the code.
