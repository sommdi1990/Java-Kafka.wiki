---

# Kafka Operations and Scenarios

Operational guide for managing Kafka topics, consumers, and common scenarios.

## Topics

```bash
# Create topic via REST (kafka-manager)
curl -X POST http://localhost:8085/api/kafka/topics \
-H "Content-Type: application/json" \
-d '{"topicName":"orders","partitions":6,"replicationFactor":1}'
```

## Send and Consume Messages

```bash
# Send message
curl -X POST http://localhost:8085/api/kafka/messages \
-H "Content-Type: application/json" \
-d '{"topic":"orders","key":"order-1","message":{"id":1,"status":"NEW"}}'
```

Consumers are implemented in services using Spring Kafka with appropriate consumer groups.

## Consumer Lag

- Monitor with Grafana/Prometheus or Kafka UI
- Scale consumers horizontally by increasing instances

## Idempotency and Retries

- Use message keys and deduplication where necessary
- Configure retry backoff and DLQ (dead-letter topics) for poison messages

## Schema Evolution

- Prefer JSON with versioning or Avro/Schema Registry (optional)

## Common Issues

- Misconfigured bootstrap servers → verify `kafka:9092`
- Topic missing → create before producing/consuming
- Serialization errors → align producer/consumer serializers


