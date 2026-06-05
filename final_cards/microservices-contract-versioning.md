# Microservices Contract Versioning

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle

Version the contract (the payload schema), not the endpoint, when a change in how data is expressed does not change the underlying service functionality. Use header-level versioning — specifically a vendor MIME type (custom media type) in the HTTP `Accept` header — so the service can dispatch to the correct schema interpretation without polluting the API surface with parallel endpoint paths.

## When to apply

Reach for contract versioning the moment two or more independent consumers of the same service endpoint need to express equivalent data in different formats simultaneously — e.g., one consumer passes a QSIP (securities identifier), another passes a CDAL (Stock Exchange Daily Official List number) for the same instrument. Also apply when a field renaming, type change, or identifier substitution would silently break existing consumers if pushed to a single shared schema.

## Example

A stock-trading service accepts a `POST /trade/buy` with a JSON body containing `account`, `qsip`, and `shares`. A new consumer needs to identify the instrument by CDAL instead of QSIP. Rather than adding a `POST /v2/trade/buy` endpoint, the service reads the `Accept` header: `vnd.service.trade.v2+json` routes to the CDAL code path; `vnd.service.trade.v1+json` routes to the QSIP code path. The service extracts the version number with a single regex (`trade\.v(\d+)`) and branches with a small dispatch block — `if version == 1: use qsip; if version == 2: use cdal`. Both consumers reach the same trade-placement logic; only schema parsing differs.

## Trade-off

Header versioning keeps the API surface clean but moves complexity inside the service: every added version increases the branching logic (cyclomatic complexity), and that logic must be tested for every combination. The harder problem is deprecation — once you have 200 services each on independent version timelines, you have 200 separate deprecation strategies to communicate, coordinate, and enforce. A global deprecation policy is simpler to reason about but forces unrelated consumers to upgrade on the same schedule; per-service deprecation is more flexible but creates operational sprawl. Endpoint versioning (the alternative) makes versions visible in URLs, which aids caching and logging but litters the API with routes whose semantic differences are unclear to new consumers.

## Heuristic

**Small (homelab/local):** Skip formal versioning entirely. With one or two consumers you control, change the schema and update all callers in the same commit.

**Medium (POC/internal/small-audience):** Use header-based contract versioning only when consumers are genuinely independent (different teams, different deploy cadences, or different codebases). One global deprecation policy across all services; retire old versions aggressively.

**Big (enterprise/microservices at scale):** Mandatory header versioning at any service boundary with more than one consumer team. Establish a versioning and deprecation policy at the organization level — per-service policies at 200+ services become unmanageable. Make the version parsing and dispatch logic a shared library, not hand-rolled per service.

## Agent-build note

An AI coding agent adding a new consumer will likely change the shared schema directly, silently breaking other consumers, because it won't recall that other callers exist without reading the full codebase. Guard against this with a schema registry or OpenAPI contract file checked into the repo: add a CI gate (Bash fitness function) that fails if the schema file changes without a version bump in the Accept header constants. Store the active version numbers and their field mappings in a single typed config or constants file so the agent can grep the canonical list of live versions rather than reconstructing it from scattered conditionals. Record the deprecation policy in CLAUDE.md — include which versions are active, which are sunset-scheduled, and the current version number — so the agent recovers that context in a fresh session instead of reintroducing a retired schema. If consumer lists are tracked (e.g., in a registry or CLAUDE.md annotation), the agent can enumerate them before modifying a contract rather than assuming it's the only consumer.
