# ADR-0008: Start with a Kafka Source and the Open-Source Agent

- **Status:** Proposed
- **Date:** 2026-12-09
- **Decision Makers:** Cuadrar Maintainers
- **Amends:** ADR-0001 (MVP Implications), ADR-0002 (MVP Implications), ADR-0004 (MVP scope, Kubernetes Deployment)

## Summary

The first event source is Kafka, not Kubernetes. The first deliverable is the open-source agent running on its own. The Kubernetes collector and the Cloud components remain in the architecture but are not part of the initial MVP. The unified event model and the collector/output abstractions do not change.

## Context

ADR-0001, ADR-0002 and ADR-0004 name Kubernetes events as the first integration and include Cuadrar Cloud in the MVP. The initial implementation is starting with Kafka, and with the agent only. The architecture itself was written to be source-agnostic, so only the MVP scope needs amending.

## Decision

1. **Kafka is the first source integration.** The Kafka collector observes topics passively: it is read-only, uses its own consumer group, never commits offsets for other groups and never affects the observed applications.
2. **The Kubernetes collector is deferred**, not removed. It is a later collector behind the same collector interface (ADR-0004).
3. **The agent is the first deliverable and works alone.** Its outputs for the initial MVP are `stdout` and any output needed to observe results locally. The `cuadrar` output, Cloud ingestion (ADR-0005) and multi-tenancy (ADR-0007) are deferred.
4. **Deployment** is a single binary or container. A Kubernetes Deployment is one supported way to run it, not the only one (amends ADR-0004, section "Kubernetes Deployment").
5. **Event model is unchanged.** Kafka events use `source.type = messaging` (ADR-0006). Kafka-specific fields (topic, partition, offset, key) are carried as extensible attributes (ADR-0001), not as new core fields.
6. **Extensibility is preserved.** Further sources (Kubernetes, NATS, databases, HTTP receivers) and outputs are added later without changing the core pipeline.

## Consequences

- Kubernetes-specific examples in ADR-0003, ADR-0004 and ADR-0006 stay valid as examples of the model, not as MVP scope.
- Delivery to a remote service (ADR-0003) is not exercised in the initial MVP; the semantics remain the target for the `cuadrar` output.
- Reading from Kafka brings its own failure modes that must be specified before implementation: rebalances, duplicates, out-of-order across partitions, consumer lag, broker unavailable.

## Observation, privacy and correlation

7. **Observation mode:** the initial collector reads messages from selected topics. Consumer-group lag is a possible later addition and is not part of the initial MVP.
8. **Privacy:** by default the collector reads headers, key and metadata (topic, partition, offset, timestamp). Payload fields are read only when named in the configuration as a correlation key or a condition. Other payload content is not kept and not sent anywhere.
9. **Correlation key:** taken from a header, the message key, or a JSON payload path, as configured. Other encodings are out of scope for the initial MVP. The rule format that uses the key is a public contract and requires its own ADR (assertion DSL).

## Open questions

- Behavior on rebalance and on offsets reset by an operator.
- Handling of messages that cannot be parsed (count and skip, or surface as an observation).
