# Microservices Architecture

**Theme:** Architecture Styles
**Tier:** All tiers

## Principle

Microservices decompose a system into single-purpose, separately deployed units of software where each service exclusively owns its data — forming a bounded context (share-nothing architecture) that allows any service to change its internal data structures without impacting other services. The "micro" in microservices refers to the narrowness of purpose, not physical size.

## When to apply

Reach for microservices when you need extreme agility (fast independent deployability of individual capabilities), high elasticity/scalability at the service level, strong fault isolation (one service failing must not cascade), and fast mean-time-to-recovery. It is the natural fit for cloud-native deployments where on-demand provisioning of compute, storage, and networking is available. Do NOT apply when: data is monolithic relational data that cannot be broken apart into bounded contexts; time/budget constraints are tight at project start; teams are organized by technical layer (UI/backend/DB) rather than by domain; or business functionality is so semantically coupled that almost every request requires calling many services, producing a "big ball of distributed mud."

## Example

An e-commerce platform separates Order, Inventory, Payment, and Notification into four services each owning their own tables (even if physically in the same database, no other service queries those tables directly). When Payment needs to change its schema to support multi-currency, it does so without coordination with Order or Inventory. When Inventory is overwhelmed during a flash sale, it scales horizontally in milliseconds without touching other services. If Notification crashes, orders still complete — other services remain available because fault is contained within the Notification bounded context.

## Trade-off

What you give up: performance and responsiveness. Every inter-service call introduces three compounding latency sources — network latency (hop over the wire), security latency (authentication/authorization per request), and data latency (multiple database round-trips across services versus a single joined query in a monolith). Tightly coupled business functions that require many services to collaborate produce heavy inter-service chatter, amplifying all three latencies. Microservices also carry a high upfront operational cost: initial setup is more expensive and complex than monolithic alternatives, making it a poor fit for an early-stage system with uncertain requirements.

## Heuristic

- **Small (homelab/local):** Almost never — operational overhead and distributed complexity exceed the value; use a modular monolith instead.
- **Medium (POC/internal/small-audience):** Only if you have a genuine, proven need for independent deployability or fault isolation at service granularity. If you are unsure, do not start here; migrate from service-based architecture or modular monolith once pain points justify the jump.
- **Big (enterprise):** Yes, when domain partitioning is real, teams map to domains, and cloud infrastructure is available. Enforce bounded context ownership strictly — any shared table access is an architecture violation, not a convention.

## Agent-build note

Microservices multiplies the number of independently deployable units, each with its own schema, contracts, and deployment pipeline — this amplifies the agent's core weaknesses. Favor service-based architecture (a hybrid) unless scale or fault-isolation requirements are proven.

If microservices is justified: encode bounded context ownership as an enforced rule, not a convention — use schema-level permissions or database users per service so the agent cannot accidentally write cross-service queries. Add a fitness function (Bash CI gate) that scans for cross-service direct DB references and fails the build. Store inter-service contracts as versioned schema files (e.g., OpenAPI or Protobuf) that the agent can grep to understand dependencies without reading all service code. Use a CLAUDE.md entry mapping each service name to its owned tables/topics — this gives the agent locality without broad codebase traversal. When a change touches a service contract, a pre-commit hook should trigger contract compatibility checks automatically so the agent cannot silently break consumers.
