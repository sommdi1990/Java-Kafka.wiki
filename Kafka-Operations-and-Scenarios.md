---

# Kafka Operations and Scenarios

Operational runbook for creating topics, moving traffic, replaying events, and keeping consumer lag in check.

## 1. Topic Lifecycle

```bash
# Create topic via REST (kafka-manager service)
curl -X POST http://localhost:8085/api/kafka/topics \
-H "Content-Type: application/json" \
-d '{"topicName":"orders","partitions":6,"replicationFactor":1}'

# Delete topic
curl -X DELETE http://localhost:8085/api/kafka/topics/orders

# CLI fallback (inside kafka container)
docker-compose exec kafka \
kafka-topics --bootstrap-server kafka:9092 --describe --topic orders
```

Guidelines:
- Keep partitions per topic ≥ number of active consumers to avoid starvation.
- Track topics in `kafka_db.kafka_topics` for auditing and ownership metadata.

## 2. Producing & Consuming

```bash
# Send message (REST helper)
curl -X POST http://localhost:8085/api/kafka/messages \
-H "Content-Type: application/json" \
-d '{"topic":"orders","key":"order-1","message":{"id":1,"status":"NEW"}}'
```

- Services rely on Spring Kafka with dedicated consumer groups (`schedule-service-group`, etc.).
- Prefer JSON payloads with a `version` field to ease schema evolution.
- Enable idempotence on producers that perform financial/critical side effects.

## 3. Consumer Lag & Scaling

- Observe lag via Grafana panels (`kafka_consumer_records_lag_max`) or Kafka UI.
- Troubleshooting steps:
1. `docker-compose logs <service>` for deserialization or timeout errors.
2. Scale horizontally: `docker-compose up --scale workflow-service=3 -d`.
3. Add partitions only if throughput needs exceed current capacity.
- SLA hint: keep lag under 500 messages for critical flows; alert if exceeded for 2 consecutive minutes.

## 4. Retry, DLQ, and Ordering

- Configure Spring Kafka error handlers with exponential backoff (`RetryTemplate`) and dead-letter topics (`<topic>.DLQ`).
- Use message keys tied to business identifiers to guarantee per-entity ordering.
- Persist DLQ payloads to `kafka_db.kafka_consumer_groups` for forensic analysis.

## 5. Replay & Backfill

Scenarios: re-running failed batches, loading historical data.

```bash
# Reset offsets to earliest for a consumer group
docker-compose exec kafka kafka-consumer-groups \
--bootstrap-server kafka:9092 \
--group workflow-service-group \
--topic workflow-events \
--reset-offsets --to-earliest --execute
```

Checklist:
- Stop the consumer before offset manipulation to avoid racing commits.
- Document the replay window (timestamps, affected workflows) and link it in the incident ticket.

## 6. Observability Hooks

- Prometheus scrapes Kafka metrics; ensure `KAFKA_JMX_PORT` is exposed if deeper JVM metrics are needed.
- Important metrics & what they mean:
- `kafka_server_brokertopicmetrics_messagesin_total`: message throughput.
- `kafka_network_requestmetrics_requests_total{request="Produce"}`: producer load.
- `kafka_controller_kafkacontroller_activecontrollercount`: should be `1`.
- Combine metrics with SBA logs for end-to-end tracing of a message ID.

## 7. Disaster Recovery & Backups

- Retention defaults rely on Kafka broker settings (`log.retention.hours`). Override per topic when the workflow requires longer history.
- For critical topics, enable mirroring or export events to object storage (e.g., via Kafka Connect).
- Document DR drills: export, verify checksum, and restore into a staging cluster.

## 8. Common Issues & Fixes

- **Bootstrap mismatch** → Confirm `SPRING_KAFKA_BOOTSTRAP_SERVERS=kafka:9092`.
- **Topic missing** → Create before deploying new consumers; add to `database/init` if needed.
- **Serialization mismatch** → Align `value-deserializer` with producer codec; add schema version headers.
- **Rebalance storms** → Check max.poll.interval.ms and processing time; offload long synchronous operations.


