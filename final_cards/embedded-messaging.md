# Embedded Messaging

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle
Embed a message broker directly inside a deployment unit (service, container, or VM) rather than routing through a shared external broker. This gives the component its own internal messaging substrate while optionally advertising selected queues/topics to the outside world over TCP.

## When to apply
Reach for embedded messaging when: (a) you need to parallelize work within a single service and a shared broker would become a bottleneck or single point of failure, or (b) you want two services to communicate directly without a central intermediary — the "brokerless topology" use case — while still getting async, decoupled semantics instead of a blocking REST call.

## Example
A wishlist service needs the customer name from a customer service. Instead of a synchronous REST call, the wishlist service connects to the customer service's embedded broker over TCP (e.g., ActiveMQ on TCP port 61888), drops a request message onto that broker's queue, then disconnects. The customer service picks up the request, then connects back over TCP to the wishlist service's exposed broker, posts the response, and disconnects. Each service uses the VM protocol (`vm://broker-name`) only for intra-process communication within its own JVM; cross-service hops always use TCP. At no point is there a standing connection or a shared broker in the path — no single point of failure, no external bottleneck. Standing up the broker is four lines of code: instantiate `BrokerService`, optionally add an external TCP connector, set the broker name, call `broker.start()`.

## Trade-off
You trade operational simplicity for decoupling and resilience. Each embedded broker is an additional runtime component inside the deployment unit — more memory, another moving part to start and monitor. Internal-only brokers have no external failure exposure, but if you expose the broker over TCP you now have a side-channel endpoint to secure and version. Brokerless topologies eliminate the shared-broker SPOF but require each service to know the address of its peer's embedded broker, introducing address coupling that a central broker normally hides. The async request-reply pattern also complicates error handling and tracing compared to a plain REST call.

## Heuristic
- **Small (homelab/local):** Use a plain in-process queue (e.g., a channel or in-memory queue) unless you specifically need the broker protocol; an embedded broker is overhead without payoff at this scale.
- **Medium (POC/internal/small-audience):** Embedded messaging is a good fit when you want async parallelism inside a service or need brokerless service-to-service communication without operating a shared broker cluster. Expose over TCP only if a second service genuinely needs it; otherwise keep it VM-protocol-only.
- **Big (enterprise):** Embedded brokers are best used for intra-service parallelism or tightly-scoped peer topologies. For cross-domain communication, prefer a managed external broker with proper governance. If you do expose embedded brokers externally, treat them as first-class infrastructure: secure the TCP connector, document the queues, and include them in service health checks.

## Agent-build note
An AI coding agent benefits from embedded messaging because the broker is co-located with the code it serves — all the relevant configuration and startup logic lives in one bounded module, reducing how many files the agent must read to understand or change the messaging setup. Name the broker constant (`EMBEDDED_BROKER_NAME`) in a single shared config file so the agent can grep for it reliably rather than chasing magic strings. Encode the broker startup and connection factory as typed, named functions (not inline snippets) so the agent can find, test, and modify them without reasoning about scattered duplicates. Add a fast integration test that starts the embedded broker, sends a message, and asserts receipt — this gives the agent a deterministic feedback loop to confirm wiring changes haven't broken messaging. If the broker is exposed over TCP, add a CI gate (fitness function) that asserts the TCP connector is absent in internal-only modules, preventing the agent from accidentally leaking a broker during a sweeping refactor.
