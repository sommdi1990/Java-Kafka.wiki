---

# Debugging, Logs, and Troubleshooting

This guide helps you debug services, view logs, and resolve common issues in Docker and locally.

## Quick Commands

```bash
# List containers
docker-compose ps

# Tail all logs
docker-compose logs -f

# Tail a specific service
docker-compose logs -f gateway-service

# Exec into a container
docker-compose exec gateway-service sh

# Check health endpoints
curl -s http://localhost:8080/actuator/health | jq .
```

## Log Sources

- Docker logs: `docker-compose logs [-f] <service>`
- Spring Boot Admin: centralized logs, health, metrics
- Application files: inside container `/app/logs/`

```bash
docker exec -it <container> tail -n 200 -f /app/logs/application.log
```

## Debugging Locally (IDE)

- Run with profile: `mvn spring-boot:run -Dspring-boot.run.profiles=dev`
- Remote debug JVM (example): `-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005`
- Attach IntelliJ/VSCode to port `5005`

## Common Issues and Fixes

### Ports already in use

```bash
# Windows
netstat -ano | findstr :8080
# macOS/Linux
lsof -i :8080
```
Kill the conflicting process or change service ports in `docker-compose.yml`.

### Database connection failures

Symptoms: `Communications link failure`, `Access denied for user`.

Actions:
- Verify MySQL is up: `docker-compose logs mysql`
- Check credentials/env in service `application.yml`
- Test connectivity from inside container:
```bash
docker-compose exec <service> sh -lc "apk add --no-cache mysql-client || true; mysql -h mysql -u service_user -pservice_password -e 'SHOW DATABASES;'"
```

### Kafka broker not reachable

Symptoms: `TimeoutException: Failed to update metadata`, `Connection to node -1`.

Actions:
- Ensure `zookeeper` and `kafka` are healthy
- Verify `SPRING_KAFKA_BOOTSTRAP_SERVERS=kafka:9092`
- Restart broker: `docker-compose restart kafka`

### Service fails on startup

Check logs: `docker-compose logs <service>`
Typical causes:
- Missing environment variables
- Flyway migration errors
- Port binding conflicts

### Flyway migration errors

Symptoms: `FlywayException`, `SQLSyntaxErrorException`.

Actions:
- Verify schema exists and user has privileges
- Run manually with extra logs:
```bash
mvn -Dflyway.debug=true flyway:validate flyway:migrate
```

### JWT authentication issues

Symptoms: `401 Unauthorized`, `403 Forbidden`.

Actions:
- Check `JWT_SECRET` and token expiration
- Ensure time sync between services (host/container)
- Decode token to verify claims

## Observability

- Spring Boot Admin: health, logs, threads, metrics
- Prometheus: scrape targets status
- Grafana: dashboards for JVM, Kafka, MySQL

## Collecting Diagnostics

```bash
# Docker events
docker events --since 1h --until 10m

# Container stats
docker stats --no-stream

# Export container logs
docker logs <container> > logs/<container>.log
```

## Support Checklist

- What changed recently? (config, version, data)
- Is infra healthy? (MySQL, Kafka, networks)
- Any rate limits or circuit breakers active?
- Reproduce with minimal steps and attach logs/metrics


