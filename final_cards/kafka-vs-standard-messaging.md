# Kafka vs. Standard Messaging

**Theme:** Distributed Systems & Messaging
**Tier:** All tiers

## Principle
Kafka and standard message brokers (e.g., ActiveMQ, RabbitMQ) solve fundamentally different problems: Kafka is a high-throughput streaming platform for unbounded, continuous flows of small operational data; standard messaging is a transactional communication layer for bounded, discrete, often large payloads. Choosing the wrong tool forces the codebase to fight the platform — giant JSON payloads crammed into Kafka topics, or point-to-point routing hacked onto a system that only knows pub/sub.

## When to apply
Reach for this card the moment a design places any async communication channel: you are choosing a broker. Concrete triggers: a service needs to emit events, log/metric pipelines are being built, an integration layer moves data between services, or throughput requirements are articulated. If you see words like "stream", "audit log", "metrics pipeline", or "order-created event" in requirements or CLAUDE.md, this decision is live.

## Example
An AI-agent-built e-commerce system has two distinct async needs. The checkout flow publishes an `order.created` event carrying 45 attributes (customer, line items, shipping, payment) to a downstream fulfillment service — this is transactional data with a known consumer. Standard messaging with a point-to-point queue is correct; one-and-only-one consumer receives each message, payloads are large, throughput is low (hundreds/second). Separately, every service emits uptime metrics and audit events — small key-value pairs, unbounded, potentially 100k+/second — to a Kafka topic consumed by a monitoring dashboard and an alerting service. The two use cases coexist with different brokers serving their native use case.

## Trade-off
**Kafka advantages:** 1M msg/s ceiling when fully tuned (100k/s typical in practice), native replay/retention, fan-out to multiple consumer groups with zero coordination.  
**Kafka costs:** only supports publish-subscribe topology; small atomic payloads are idiomatic — large structured objects are awkward; operational complexity (cluster, Zookeeper/KRaft, partition tuning) is high.  
**Standard messaging advantages:** supports point-to-point queues (guaranteed single consumer), pub/sub, and exchange routing (AMQP via RabbitMQ); handles large structured payloads naturally; operationally simpler.  
**Standard messaging costs:** throughput ceiling ~4k msg/s (persisted) to ~11k msg/s (non-persisted) fully tuned — orders of magnitude below Kafka; no built-in log replay.

## Heuristic
**Small (homelab/local):** use a standard broker (RabbitMQ, Redis Streams) or none at all; Kafka cluster overhead is not justified.  
**Medium (POC/internal/small-audience):** default to standard messaging; add Kafka only if you have a measurable high-throughput operational stream (metrics, audit, IoT ingestion) that genuinely needs >10k msg/s or log replay.  
**Big (enterprise):** run both — standard messaging for transactional service-to-service communication, Kafka for operational data pipelines, event streaming, and audit logs; treat them as complementary, not competing.

Cross-tier invariant: if payload size exceeds ~1 KB and the data is transactional (user request, order, trade), default to standard messaging regardless of tier.

## Agent-build note
An agent navigates by grep, not by memory. Name your broker choice explicitly in `CLAUDE.md` (e.g., `BROKER: rabbitmq for transactional events, kafka for metrics pipeline`) so any new session can recover the decision without reading all service code. Enforce the boundary with a fitness function: a Bash gate in CI that scans for Kafka producer calls outside designated streaming services (`grep -r "KafkaProducer" services/ | grep -v metrics/ | grep -v audit/`) and fails the build on violations. Because an agent makes fast sweeping changes, schema-enforce Kafka message payloads with a registry or inline Avro/JSON Schema so accidental large-payload drift is caught at publish time, not at runtime. Point-to-point vs. pub/sub topology should be expressed in infrastructure-as-code (e.g., queue vs. exchange declaration in RabbitMQ Terraform) so the agent can read the topology from the repo rather than inferring it from runtime behavior.
