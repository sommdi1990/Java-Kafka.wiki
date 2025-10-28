---

# راهنمای نصب و راه‌اندازی

این راهنما گام به گام نصب و اجرای سامانه میکروسرویس Java Kafka را توضیح می‌دهد. پیروی از مراحل نصب استاندارد تضمین‌کننده پایداری و امنیت است. عیب‌یابی و مشاهده وضعیت سرویس‌ها معمولاً از طریق ابزارهایی مانند Spring Boot Admin یا مشاهده لاگ‌ها انجام می‌پذیرد.

## Prerequisites

Before starting the installation, ensure you have the following software installed:

### Required Software
- **Docker** (version 20.10+)
- **Docker Compose** (version 2.0+)
- **Java 21** (for local development)
- **Maven 3.8+** (for local development)
- **Node.js 18+** (for frontend development)
- **Git** (for version control)

### System Requirements
- **RAM**: Minimum 8GB (16GB recommended)
- **CPU**: 4 cores minimum
- **Disk Space**: 10GB free space
- **OS**: Windows 10+, macOS 10.15+, or Linux

## Quick Installation (Docker)

### 1. Clone the Repository
```bash
git clone <repository-url>
cd Java-Kafka
```

### 2. Start All Services
```bash
docker-compose up -d
```

### 3. Verify Installation
Check that all services are running:
```bash
docker-compose ps
```

### 4. Access the Application
- **UI Frontend**: http://localhost:3000
- **Spring Boot Admin**: http://localhost:8080
- **Gateway Service**: http://localhost:8084
- **Kafka UI**: http://localhost:8086

## Detailed Installation

### Step 1: Infrastructure Setup

#### Start Core Services
```bash
# Start database and messaging infrastructure
docker-compose up mysql kafka zookeeper kafka-ui -d

# Wait for services to be ready
docker-compose logs -f mysql
```

#### Verify Infrastructure
```bash
# Check MySQL connection
docker exec -it kafka-mysql mysql -u root -p

# Check Kafka cluster
docker exec -it kafka-broker kafka-topics --bootstrap-server localhost:9092 --list
```

### Step 2: Build and Run Services

#### Option A: Docker (Recommended)
```bash
# Build all services
docker-compose build

# Start all services
docker-compose up -d

# Check logs
docker-compose logs -f
```

#### Option B: Local Development
```bash
# Build shared library
cd shared-lib
mvn clean install

# Run Spring Boot Admin
cd ../spring-boot-admin
mvn spring-boot:run

# Run CBI Service (in new terminal)
cd ../cbi-service
mvn spring-boot:run

# Run Schedule Service (in new terminal)
cd ../schedule-service
mvn spring-boot:run

# Run Workflow Service (in new terminal)
cd ../workflow-service
mvn spring-boot:run

# Run Gateway Service (in new terminal)
cd ../gateway-service
mvn spring-boot:run

# Run Kafka Manager (in new terminal)
cd ../kafka-manager
mvn spring-boot:run
```

### Step 3: Frontend Setup

```bash
# Install dependencies
cd ui-frontend
npm install

# Start development server
npm run dev
```

## Configuration

### Database Configuration

#### Create Databases
The database initialization scripts will create the following databases:
- `admin_db` - Spring Boot Admin
- `cbi_db` - CBI Service
- `schedule_db` - Schedule Service
- `workflow_db` - Workflow Service
- `gateway_db` - Gateway Service
- `kafka_db` - Kafka Manager

#### Database Users
Each service has its own database user:
- `admin_user` / `admin_password`
- `cbi_user` / `cbi_password`
- `schedule_user` / `schedule_password`
- `workflow_user` / `workflow_password`
- `gateway_user` / `gateway_password`
- `kafka_user` / `kafka_password`

### Kafka Configuration

#### Topics
The following topics are automatically created:
- `service-calls` - Service communication
- `schedule-tasks` - Task scheduling
- `data-processing` - Data processing events
- `notifications` - Notification events
- `workflow-events` - Workflow events

#### Consumer Groups
Each service has its own consumer group:
- `admin-service-group`
- `cbi-service-group`
- `schedule-service-group`
- `workflow-service-group`
- `gateway-service-group`
- `kafka-manager-group`

### Service Configuration

#### Port Configuration
- **Spring Boot Admin**: 8080
- **CBI Service**: 8081
- **Schedule Service**: 8082
- **Workflow Service**: 8083
- **Gateway Service**: 8084
- **Kafka Manager**: 8085
- **UI Frontend**: 3000
- **Kafka UI**: 8086

#### Environment Variables
Each service can be configured using environment variables in `docker-compose.yml`:

```yaml
environment:
  SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/service_db
  SPRING_DATASOURCE_USERNAME: service_user
  SPRING_DATASOURCE_PASSWORD: service_password
  SPRING_KAFKA_BOOTSTRAP_SERVERS: kafka:9092
```

## Verification

### 1. Check Service Health
```bash
# Check all services
curl http://localhost:8080/actuator/health
curl http://localhost:8081/actuator/health
curl http://localhost:8082/actuator/health
curl http://localhost:8083/actuator/health
curl http://localhost:8084/actuator/health
curl http://localhost:8085/actuator/health
```

### 2. Test Authentication
```bash
# Login
curl -X POST http://localhost:8084/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin123"}'
```

### 3. Test Kafka
```bash
# Create topic
curl -X POST http://localhost:8085/api/kafka/topics \
  -H "Content-Type: application/json" \
  -d '{"topicName":"test-topic","partitions":3,"replicationFactor":1}'

# Send message
curl -X POST http://localhost:8085/api/kafka/messages \
  -H "Content-Type: application/json" \
  -d '{"topic":"test-topic","key":"test-key","message":"Hello Kafka"}'
```

### 4. Test Workflow
```bash
# Execute workflow
curl -X POST http://localhost:8083/api/workflow/execute/1 \
  -H "Content-Type: application/json" \
  -d '{"param1":"value1","param2":"value2"}'
```

## Troubleshooting

### Common Issues

For a full guide, see [Debugging, Logs, and Troubleshooting](./Debugging-Logs-and-Troubleshooting.md).

#### 1. Port Conflicts
If you get port conflicts, check which ports are in use:
```bash
# Windows
netstat -ano | findstr :8080

# Linux/Mac
lsof -i :8080
```

#### 2. Database Connection Issues
```bash
# Check MySQL logs
docker-compose logs mysql

# Restart MySQL
docker-compose restart mysql
```

#### 3. Kafka Connection Issues
```bash
# Check Kafka logs
docker-compose logs kafka

# Restart Kafka
docker-compose restart kafka
```

#### 4. Service Startup Issues
```bash
# Check service logs
docker-compose logs service-name

# Restart specific service
docker-compose restart service-name
```

### Log Locations

#### Docker Logs
```bash
# View all logs
docker-compose logs

# View specific service logs
docker-compose logs service-name

# Follow logs in real-time
docker-compose logs -f service-name
```

#### Application Logs
Logs are stored in the container's `/app/logs` directory and can be accessed via:
```bash
docker exec -it container-name tail -f /app/logs/application.log
```

## Development Setup

### IDE Configuration

#### IntelliJ IDEA
1. Import the project as Maven project
2. Configure Java 21 SDK
3. Install Lombok plugin
4. Configure code style and formatting

#### Eclipse
1. Import as Maven project
2. Configure Java 21
3. Install Spring Tools Suite
4. Configure Lombok

#### VS Code
1. Install Java Extension Pack
2. Install Spring Boot Extension Pack
3. Install Lombok Extension

### Local Development

#### Database Setup
```bash
# Start only database
docker-compose up mysql -d

# Connect to database
docker exec -it kafka-mysql mysql -u root -p
```

#### Kafka Setup
```bash
# Start Kafka infrastructure
docker-compose up kafka zookeeper -d

# Create topics manually if needed
docker exec -it kafka-broker kafka-topics --bootstrap-server localhost:9092 --create --topic test-topic --partitions 3 --replication-factor 1
```

#### Service Development
```bash
# Run services individually
cd service-name
mvn spring-boot:run

# Run with specific profile
mvn spring-boot:run -Dspring-boot.run.profiles=dev
```

## Production Deployment

### Docker Production Setup

#### 1. Environment Configuration
Create production environment file:
```bash
# .env.production
MYSQL_ROOT_PASSWORD=secure_password
JWT_SECRET=very_secure_secret_key
SPRING_PROFILES_ACTIVE=production
```

#### 2. Production Docker Compose
```yaml
version: '3.8'
services:
  mysql:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
    volumes:
      - mysql_data:/var/lib/mysql
    restart: unless-stopped

  # ... other services with production configurations
```

#### 3. Deploy
```bash
# Deploy with production environment
docker-compose --env-file .env.production up -d
```

### Kubernetes Deployment

#### 1. Create Kubernetes Manifests
```yaml
# k8s/mysql-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mysql
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
      - name: mysql
        image: mysql:8.0
        env:
        - name: MYSQL_ROOT_PASSWORD
          value: "secure_password"
```

#### 2. Deploy to Kubernetes
```bash
# Apply configurations
kubectl apply -f k8s/

# Check deployment status
kubectl get pods
kubectl get services
```

## Maintenance

### Backup Procedures

#### Database Backup
```bash
# Backup all databases
docker exec kafka-mysql mysqldump -u root -p --all-databases > backup.sql

# Restore from backup
docker exec -i kafka-mysql mysql -u root -p < backup.sql
```

#### Configuration Backup
```bash
# Backup configuration files
tar -czf config-backup.tar.gz docker-compose.yml database/init/
```

### Updates

#### Service Updates
```bash
# Pull latest images
docker-compose pull

# Restart services
docker-compose up -d
```

#### Database Migrations
```bash
# Run Flyway migrations
docker-compose exec service-name mvn flyway:migrate
```

See also [DB & Migrations](./DB-Migrations.md) for schemas and Flyway usage.

## Support

For installation issues:
1. Check the troubleshooting section
2. Review service logs
3. Create an issue in the repository
4. Contact the development team

---

## نکات پایش و دیباگ پس از نصب

بعد از راه‌اندازی سرویس‌ها:

- وضعیت سلامت و لاگ سرویس‌ها را در Spring Boot Admin ببینید.
- در صورت خطا از دستور‌های عیب‌یابی در انتهای این صفحه یا مستند [روش اجرا و دیباگ](./Home.md#روش-اجرا-و-دیباگ-سیستم)
  استفاده کنید.
