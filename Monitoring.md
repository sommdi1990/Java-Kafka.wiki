---

# Monitoring Guide (Prometheus, Grafana, Spring Boot Admin)

End-to-end visibility relies on three pillars: Spring Boot Admin for service health/logs, Prometheus for metrics storage, and Grafana for dashboards & alerting. This page explains how they work together and how to operate them.

## Components & Access Points

| Component | URL (default) | Credentials / Notes |
|-----------|---------------|---------------------|
| Spring Boot Admin | http://localhost:8080 | `admin / admin123` (change in production) |
| Prometheus | http://localhost:9090 | Anonymous, readonly |
| Grafana | http://localhost:9091 | `admin / admin123` provisioned via env vars |
| Kafka UI | http://localhost:8086 | No auth by default |
| Load Balancer (Nginx) | http://localhost | Routes requests to UI/Gateway/Admin |

> Access the monitoring stack either directly (ports above) or via the load balancer (`http://localhost`) for consolidated ingress.

## Prometheus Configuration

- Scrape configuration lives in `monitoring/prometheus/prometheus.yml`. Targets cover every service actuator on `/actuator/prometheus`, plus Kafka, MySQL exporters (when enabled), and the load balancer health endpoint.
- Update `scrape_interval` (default `15s`) to balance freshness vs. resource usage.
- To add a new service, append an entry under `static_configs` with `targets: ["service-name:PORT"]`.
- Persisted data volume: `prometheus_data`. Keep at least 5 GB free disk to avoid retention pressure.

### Verifying Prometheus

```bash
# Check active targets
curl http://localhost:9090/api/v1/targets | jq '.data.activeTargets[] | {job: .labels.job, health: .health}'

# Sample query: HTTP error rate across all services
curl "http://localhost:9090/api/v1/query?query=sum(rate(http_server_requests_seconds_count{status=~\"5..\"}[5m]))"
```

## Grafana Dashboards & Provisioning

- Datasource provisioning is under `monitoring/grafana/datasources/`. Default datasource is `Prometheus` pointing to `http://prometheus:9090`.
- Dashboards auto-imported from `monitoring/grafana/dashboards/`, notably:
- `microservices-overview.json`: JVM, HTTP latency, datasource pools, Kafka lag.
- `kafka-and-db-overview.json`: Kafka consumer lag, message throughput, DB connection pool saturation.
- `dashboard.yml`: ensures the dashboard folder “Java Kafka” stays synced.
- To add custom dashboards, drop a JSON file into the folder and reference it in `dashboard.yml`.
- Configure alert channels (email/webhook) through Grafana UI → Alerting → Contact points.

### Suggested Dashboards

- **Core JVM**: `jvm_memory_used_bytes`, `jvm_gc_pause_seconds_sum`.
- **API Latency**: `http_server_requests_seconds_bucket` with `le` histogram, filter per service.
- **Kafka**: `kafka_consumer_records_lag_max`, `kafka_server_brokertopicmetrics_messagesin_total`.
- **MySQL**: integrate `mysqld_exporter` for `mysql_global_status_threads_connected`.

### Quick Grafana Tasks

```bash
# Export dashboard JSON for version control
curl -H "Authorization: Bearer <grafana-api-key>" \
http://localhost:9091/api/dashboards/uid/<uid> \
> monitoring/grafana/dashboards/<name>.json
```

## Spring Boot Admin (SBA) Playbook

- Registers each service via `spring.boot.admin.client.url=http://spring-boot-admin:8080`.
- Provides health, JVM metrics, log streaming, environment inspection, and thread dumps.
- Use SBA’s “Notifications” to send email/webhook when a service enters `DOWN/UNKNOWN`.
- For ad-hoc debugging, open a service → `Loggers` tab to adjust log levels without redeploy.

## Alerting Strategy

Define Prometheus alert rules (e.g., `monitoring/prometheus/prometheus.yml` → `rule_files`) and forward to Grafana Alerting or Alertmanager.

Recommended alerts:

- **ServiceDown**: `up{job="gateway-service"} == 0` for 1m.
- **HighErrorRate**: `sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m])) / sum(rate(http_server_requests_seconds_count[5m])) > 0.05`.
- **KafkaConsumerLag**: `max(kafka_consumer_records_lag_max{group=~".+"}) > 500`.
- **DBConnectionSaturation**: `hikaricp_connections_active / hikaricp_connections_max > 0.9`.

## Instrumentation Checklist

1. Add Micrometer Prometheus registry (`micrometer-registry-prometheus`) to each service.
2. Expose actuator endpoints:

```yaml
management:
endpoints:
web:
exposure:
include: health,info,metrics,prometheus
metrics:
tags:
application: ${spring.application.name}
```

3. For Kafka metrics, enable `management.metrics.enable.kafka=true`.
4. Log structured data (JSON) so that SBA and Grafana Loki/Tempo integrations can ingest later.

## Troubleshooting the Monitoring Stack

- **Prometheus target down**: check container networking (`docker-compose logs prometheus`), ensure service exposes `/actuator/prometheus`.
- **Grafana empty panels**: verify datasource name matches queries; re-provision via restarting Grafana if dashboards not loaded.
- **High cardinality**: limit label combinations (e.g., avoid user IDs in metric tags), or use `histogram_quantile` on buckets.
- **Authentication**: rotate Grafana admin password via `GF_SECURITY_ADMIN_PASSWORD` and restart container.

## Distributed Tracing with Tempo & OpenTelemetry

- A Grafana Tempo instance is provisioned via `docker-compose.yml` and reachable on the internal URL `http://tempo:3200`.
- Backend services (Gateway, CBI, Workflow, Schedule, Kafka Manager, Spring Boot Admin) are instrumented with Micrometer Tracing + OpenTelemetry OTLP exporter.
- Traces are exported over OTLP HTTP to `http://tempo:4318/v1/traces` (configured via `MANAGEMENT_OTLP_TRACING_ENDPOINT` environment variable in `docker-compose.yml`).
- Spring Web, WebFlux, and Spring Kafka auto-propagate `traceparent` headers across HTTP and Kafka boundaries, enabling end-to-end trace visualization in Grafana (Tempo datasource).

## Daily Operations Checklist

- Confirm SBA shows all services `UP`.
- Review Grafana dashboard “Microservices Overview” for CPU/memory/success rate anomalies.
- Inspect Prometheus `Alerts` page to ensure none are `firing`.
- Verify Kafka lag is below agreed SLA; scale services or adjust consumer configs otherwise.


