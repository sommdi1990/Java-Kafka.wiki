---

# Database Architecture and Flyway Migrations

This document describes the database structure for each service and how to manage schema changes using Flyway.

## Overview

- One database per service: `admin_db`, `cbi_db`, `schedule_db`, `workflow_db`, `gateway_db`, `kafka_db`.
- Each service has its own DB user with scoped privileges.
- Schema is managed through SQL migrations executed during bootstrap or via Maven.

## Databases and Users

Created during bootstrap (see `database/init/01-create-databases.sql`).

- Databases: `admin_db`, `cbi_db`, `schedule_db`, `workflow_db`, `gateway_db`, `kafka_db`
- Users: `admin_user`, `cbi_user`, `schedule_user`, `workflow_user`, `gateway_user`, `kafka_user`

Grant: each user has privileges on its own database only.

## Schemas by Service

### admin_db

- `system_logs`: stores AOP and application logs with indexes on `service_name`, `created_at`, `log_level`.

### cbi_db

- `external_services`: registry of external systems (REST/SOAP/GraphQL/FTP/EMAIL), auth, headers, status, timeouts.

### schedule_db

- `scheduled_tasks`: cron-based tasks, status/statistics, execution metrics with indexes on `task_type`, `is_active`, `next_execution`.

### workflow_db

- `workflow_definitions`: versioned workflow definitions and metadata.
- `workflow_instances`: workflow runs with status, timing, and error details; FK to `workflow_definitions`.

### gateway_db

- `users`: local user store, status flags, audit timestamps.
- `user_roles`: many-to-many (user-to-role) with cascade on delete.

### kafka_db

- `kafka_topics`: tracked topics, partitioning, replication.
- `kafka_consumer_groups`: consumer groups, state, member count.

## Flyway Conventions

- Migrations are SQL-based and idempotent where possible.
- Naming: `V<version>__<description>.sql`, e.g., `V1_0_0__init_admin_db.sql`.
- Place service-specific migrations under that service module or a central migrations folder executed by the service.

Example Maven config (service `pom.xml`):

```xml
<plugin>
<groupId>org.flywaydb</groupId>
<artifactId>flyway-maven-plugin</artifactId>
<version>10.0.0</version>
<configuration>
<url>${env.DB_URL}</url>
<user>${env.DB_USER}</user>
<password>${env.DB_PASSWORD}</password>
<locations>
<location>filesystem:src/main/resources/db/migration</location>
</locations>
<baselineOnMigrate>true</baselineOnMigrate>
</configuration>
</plugin>
```

## Running Migrations

### Dockerized

- Migrations run automatically when services start if Flyway is enabled.
- To re-run (per service):

```bash
docker-compose exec <service-container> mvn -q -DskipTests flyway:migrate
```

### Local Development

```bash
# Start only MySQL
docker-compose up -d mysql

# Run Flyway from a service directory
cd cbi-service
mvn -q -DskipTests flyway:migrate \
-Dflyway.url=jdbc:mysql://localhost:3306/cbi_db \
-Dflyway.user=cbi_user \
-Dflyway.password=cbi_password
```

## Creating a New Migration

1. Create a new SQL file under `src/main/resources/db/migration` of the service.
2. Follow naming: `V<next>__<short_description>.sql`.
3. Keep changes minimal and reversible; use explicit column types and indexes.
4. Test locally against a fresh DB and an existing DB.

Example:

```sql
-- V1_1_0__add_timeout_index.sql
CREATE INDEX idx_timeout_ms ON external_services (timeout_ms);
```

## Rollbacks

Flyway does not auto-rollback. Provide a companion undo script when needed (manual):

```sql
-- UNDO V1_1_0 (manual)
DROP INDEX IF EXISTS idx_timeout_ms ON external_services;
```

## Seed Data

Sample seeds exist in the init scripts for quick start. For production, prefer explicit seed migrations per environment or application-level seeders guarded by profiles.

## Tips

- Use `baselineOnMigrate=true` when introducing Flyway to existing databases.
- Always add indexes for frequent filters (`created_at`, `status`, foreign keys).
- Avoid `SELECT *` in migrations; keep scripts idempotent where safe.
- Validate migrations in CI before deployment.


