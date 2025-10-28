---

# Development Workflow

Standard workflow for local development and contribution.

## Prerequisites

- Docker, Docker Compose
- Java 21, Maven 3.8+
- Node.js 18+

## Setup

```bash
git clone <repo>
cd Java-Kafka

# Infra for local dev
docker-compose up -d mysql kafka zookeeper

# Build shared library once
cd shared-lib && mvn clean install && cd -

# Run services in separate terminals
cd spring-boot-admin && mvn spring-boot:run
cd cbi-service && mvn spring-boot:run
cd schedule-service && mvn spring-boot:run
cd workflow-service && mvn spring-boot:run
cd gateway-service && mvn spring-boot:run
cd kafka-manager && mvn spring-boot:run

# Frontend
cd ui-frontend && npm install && npm run dev
```

## Code Style

- Java: Follow Spring conventions, meaningful names, avoid broad catches
- TypeScript: ESLint/Prettier defaults, React best practices
- Commit messages: Conventional Commits

## Testing

- Unit tests per module (`mvn test`)
- Integration tests with Testcontainers (recommended)

## Running with Profiles

```bash
mvn spring-boot:run -Dspring-boot.run.profiles=dev
```

## Environment

- Use `.env` for local overrides; do not commit secrets
- Map env variables in `docker-compose.yml`

## Release

- Bump versions
- Tag release
- Build images: `docker-compose build`
- Push images and update deployment


