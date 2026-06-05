# Managing Code Reuse in Microservices

**Theme:** Coupling & Modularity
**Tier:** All tiers

## Principle
Code reuse is unavoidable in practice — even in a "share nothing" microservices architecture, shared annotations, utilities, and domain logic surface immediately. The question is never *whether* to reuse but *which mechanism* to use: code replication, shared library, or shared service — each carrying a different coupling cost and failure mode.

## When to apply
Reach for this decision when extracting or building microservices and you encounter code that is needed by more than one service: marker annotations, utility classes, authorization logic, auditing, calculators, or any cross-cutting concern. Also apply when a shared library's dependency graph is becoming unmanageable, or when a shared service is causing cascading availability failures.

## Example
A team migrating to microservices discovers that every service needs a `@ServiceEntryPoint` annotation and a shared `DateUtils` class. If they replicate the annotation (copy it into each service repo), version drift creeps in silently — a bug fix in one repo never propagates. If they put both into an `annotations.jar`, they gain versioning but now have a dependency graph of hundreds of services pointing at dozens of jars — a tangled web that becomes impossible to reason about. If instead they extract high-volatility shared logic (e.g., authorization) into a dedicated shared service, they eliminate the polyglot (multi-language) dependency problem but introduce runtime coupling: when that service goes down, every consumer goes down with it.

## Trade-off
| Technique | Best for | Key risk |
|---|---|---|
| Code replication | Static, near-zero-change code (marker annotations, constants) | Bug fixes never propagate consistently across all services |
| Shared library (JAR/DLL/gem) | Low-volatility utilities in a homogeneous language ecosystem | Dependency management explodes at scale; breaks in heterogeneous environments |
| Shared service | High-volatility logic; polyglot environments | Runtime coupling — availability, latency, and version risk; one deployment can break everything |

Shared service sounds most flexible but carries the highest blast radius: a bad deploy affects all consumers simultaneously and cannot be versioned at runtime without coordination.

## Heuristic
**Small (homelab/local):** Replicate static code (annotations, tiny constants) freely; use one shared library for utilities; avoid shared services unless the functionality is genuinely external (e.g., auth provider).

**Medium (POC/internal/small-audience):** Use shared libraries for low-volatility cross-cutting code; introduce a shared service only for truly high-churn or polyglot logic; keep the library dependency graph shallow enough to draw on a whiteboard.

**Big (enterprise):** Treat the shared-library dependency graph as a first-class architecture artifact — track it, gate changes with CI; use shared services for authorization, auditing, and other high-volatility / polyglot concerns but invest in redundancy and versioned contracts to contain availability and deployment risk.

## Agent-build note
An agent navigates by grep and file reads, so invisible coupling (an undeclared shared-library version bump that silently breaks three services) is especially dangerous — the agent has no oral tradition to catch it. Encode shared-library version constraints in lockfiles or a central `dependencies.toml` that the agent can grep, and add a CI fitness function (e.g., a Bash script run via a Claude Code hook) that fails the build when a service references a library version outside the approved range. For shared services, put availability and latency SLO checks in the test suite so the agent gets a fast deterministic signal when its changes break a consumer.

The subtler risk is that an agent generating a new service will silently replicate shared code (copy-paste a utility class) without recognizing it as an architectural decision — producing de-facto replication with no record of intent. Prevent this by adding a section to CLAUDE.md that maps each shared-code category to its mandated mechanism: for example, "marker annotations → replicate; date/string utilities → `common-utils` library v2.x; authorization → `auth-service` endpoint." With that lookup in place, the agent can match the code it is about to duplicate against the table and apply the correct technique instead of defaulting to copy-paste. Prefer code replication only for truly static artifacts (annotations, marker interfaces) because it keeps each service repo self-contained and greppable without cross-repo jumps.
