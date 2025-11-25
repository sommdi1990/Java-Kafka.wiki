---

# Development Workflow

Standard flow for contributing to Java Kafka Microservices, from cloning to releasing.

## 1. Tooling Checklist

- Docker & Docker Compose
- Java 21 + Maven 3.8.x
- Node.js 18+ (PNPM optional)
- Make sure GraalVM is installed if you build native images locally.

## 2. Local Setup

```bash
git clone <repo>
cd Java-Kafka

# Start infra
docker-compose up -d mysql kafka zookeeper kafka-ui

# Build shared library once
cd shared-lib && mvn clean install && cd -

# Run backend services (new terminals/tmux panes)
for service in spring-boot-admin cbi-service schedule-service workflow-service gateway-service kafka-manager; do
(cd $service && mvn spring-boot:run)
done

# Frontend
cd ui-frontend && npm install && npm run dev
```

Tips:
- Use `.env.local` to override compose variables without committing secrets.
- Enable remote debug ports (5000-5005) already mapped in `docker-compose.yml`.

## 3. Branching & Commits

| Step | Description |
|------|-------------|
| `main` | Stable branch, mirrors production |
| `develop` (optional) | Integration branch for upcoming release |
| Feature branch | `feature/<jira-id>-short-desc` |
| Commit style | Conventional Commits (`feat:`, `fix:`, `docs:` …) |

Before pushing:
```bash
mvn -pl shared-lib,spring-boot-admin,... clean verify
npm run lint --prefix ui-frontend
```

## 4. Testing Pyramid

- **Unit tests**: `mvn test` per module (mandatory).
- **Integration tests**: prefer Testcontainers for Kafka/MySQL coverage (`mvn verify -Pintegration`).
- **Frontend**: `npm run test` (Vitest) + `npm run lint`.
- **Contract tests** (optional): add pact tests for Gateway ↔ downstream APIs.

## 5. Profiles & Configuration

```bash
mvn spring-boot:run -Dspring-boot.run.profiles=dev
mvn spring-boot:run -Dspring-boot.run.arguments="--spring.config.additional-location=classpath:/application-local.yml"
```

- Profiles: `dev`, `docker`, `prod`.
- Map environment variables via `docker-compose.yml`; avoid committing `.env`.
- Store secrets in local `.env.local` or OS keychain.

## 6. Code Quality

- Java style: follow Spring conventions, avoid wildcard imports, leverage records where helpful.
- TypeScript: ESLint + Prettier enforced; run `npm run format` prior to commit.
- Use Spotless/Checkstyle (if enabled) and keep Cyclomatic complexity under control.

## 7. Pull Request Checklist

- [ ] Linked issue/ticket.
- [ ] Tests added or updated.
- [ ] Documentation (README/wiki) updated when behavior changes.
- [ ] `docker-compose up --build` succeeds locally.
- [ ] Screenshots or curl samples added for UI/API changes.

## 8. Release & Deployment

1. Bump versions across Maven modules (`mvn versions:set`) and UI package.
2. Update `Changelog.md`.
3. Build containers: `docker-compose build`.
4. Tag release: `git tag vX.Y.Z && git push --tags`.
5. Deploy via `docker-compose --env-file .env.production up -d` or publish Helm charts/K8s manifests.

## 9. Native Image Builds

```bash
cd gateway-service
mvn -Pnative native:compile
# or docker build using provided Dockerfile
```

Ensure GraalVM prerequisites are installed; cross-check output binary under `target`.

## 10. Troubleshooting

- Ports busy → free with `netstat`/`lsof`.
- Maven cache issues → remove `~/.m2/repository/<group>/<artifact>`.
- Node module drift → `rm -rf ui-frontend/node_modules && npm install`.

Refer to [Debugging Guide](./Debugging-Logs-and-Troubleshooting.md) for deeper diagnostics.


