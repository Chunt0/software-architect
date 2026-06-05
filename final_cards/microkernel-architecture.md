# Microkernel Architecture

**Theme:** Architecture Styles
**Tier:** All tiers

## Principle
Deploy a lean, stable core system that handles general rules or routing, and isolate all variable or domain-specific behavior into self-contained plugins (also called the plugin architecture style). Change flows outward to plugins; the core rarely moves. This is still a monolith — one deployment unit — but with an intentional extensibility seam built in.

## When to apply
Reach for microkernel when: (1) the majority of expected changes are domain-variant rules or configurations, not core logic — e.g., per-jurisdiction rules, per-device assessment logic, per-cloud adapter; (2) the system needs multiple configurations or must be customizable by third parties or end users; (3) you're building tooling (CI/CD pipelines, IDEs, browsers) where external plugins naturally extend capability. If most changes land in the core, stop — you're paying the monolith tax without the plugin benefit.

## Example
A device-assessment system evaluates trade-in conditions for iPhones, iPads, and Samsung devices. The core holds the assessment workflow and scoring logic. Each device family lives in its own namespace/directory (`plugins/iphone/`, `plugins/ipad/`), compiled as a separate JAR or DLL — or, for simplicity, as isolated packages within a single repo. Adding Galaxy S25 support means dropping a new plugin; the core is untouched and untested. The same pattern fits a polycloud abstraction layer: a stable core calls a `CloudStoragePort`, and plugins for AWS S3, Azure Blob, and GCP Cloud Storage each implement that interface — swap clouds by swapping a plugin.

## Trade-off
You gain: isolated change, independent testability per plugin, strong evolvability, and simplicity relative to distributed styles. You lose: elasticity and scalability (all traffic funnels through the core, creating a throughput ceiling), fault isolation (a plugin crash still kills or degrades the core; a core crash kills everything), and — if plugins are packaged externally as JARs/DLLs — operational complexity of plugin lifecycle management. The Eclipse anti-pattern is the canonical failure: plugins that share state or depend on each other collapse the isolation guarantee and make removals unsafe. Maintainability, testability, and deployability each rate three stars — better than layered or modular monolith — but only when changes truly stay in plugins.

## Heuristic
- **Small (homelab/local):** Default to directory-based plugins in one repo and one namespace; skip OSGi/Jigsaw entirely. Redeploy the whole unit on plugin change — the cost is negligible.
- **Medium (POC/internal):** Use packaged plugins (JAR/gem/wheel) only if hot-reload without restart is a genuine requirement. Otherwise stay with the simpler in-repo approach.
- **Big (enterprise):** Package plugins as versioned artifacts with strict interface contracts. Enforce zero inter-plugin dependencies via a lint or CI gate — shared-plugin coupling is the main way microkernel systems rot. Invest in plugin registry tooling only if end-user or third-party extension is a product requirement.
- **All tiers:** If core-change frequency is high, switch styles. Microkernel's value is entirely predicated on pushing change to the periphery.

## Agent-build note
Microkernel is well-suited for agent maintenance because the plugin boundary is a natural unit of work: an agent can read one plugin directory, make a change, run its tests, and redeploy without needing to reason about the whole system. To keep this true in practice: encode the plugin contract as a typed interface or schema (not a convention in a README), so the agent can't silently violate it. Add a CI gate (runnable via Bash) that checks no plugin imports another plugin's namespace — greppable naming like `plugins/<name>/` makes this a one-liner. Put a `CLAUDE.md` note identifying which directories are plugins and which is core, so the agent doesn't need to infer structure from scratch each session. If plugins are external artifacts, pin versions in a lockfile and add a fitness function that fails on unresolved plugin conflicts before deploy.
