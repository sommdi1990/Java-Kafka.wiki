---

# Monitoring Guide (Prometheus, Grafana, Spring Boot Admin)

This page describes how to monitor the system using the provided stack.

## Components

- Spring Boot Admin (SBA): service health, logs, threads, environment
- Prometheus: metrics scraping
- Grafana: dashboards and alerts

## Access

- SBA: http://localhost:8080
- Grafana: http://localhost:3000 (if mapped) or as configured
- Kafka UI: http://localhost:8086

## Prometheus Configuration

See `monitoring/prometheus/prometheus.yml` for scrape jobs.

Key points:
- Target Spring Boot actuators `/actuator/prometheus`
- Adjust `scrape_interval` based on needs

## Grafana Dashboards

- Import dashboards from `monitoring/grafana/dashboards/`
- Suggested dashboards:
- JVM (memory, GC, threads)
- Spring Boot (HTTP, datasource, executor)
- Kafka (consumer lag, throughput)
- MySQL (connections, slow queries)

## Alerts

- Define Prometheus alert rules for:
- High error rate (HTTP 5xx)
- Service down (health != UP)
- High GC time / memory pressure
- Kafka consumer lag threshold

## Enabling Micrometer

Ensure each service includes Micrometer and Prometheus registry:

```xml
<dependency>
<groupId>io.micrometer</groupId>
<artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

Expose the endpoint in `application.yml`:

```yaml
management:
endpoints:
web:
exposure:
include: "health,info,metrics,prometheus"
metrics:
tags:
application: ${spring.application.name}
```

## Tracing (optional)

Add OpenTelemetry for distributed tracing if needed; integrate with Grafana Tempo/Jaeger.


