---

# مفاهیم و تعاریف نظری

در این سامانه:
- **میکروسرویس‌ها (Microservices)**: اجزای مستقل با قابلیت استقرار جداگانه و تعامل مبتنی بر پیام.
- **Kafka**: ابزار پیام‌رسان توزیع‌شده و مقیاس‌پذیر برای مدیریت صف‌ها و ارتباط سرویس‌ها.
- **دلایل انتخاب معماری میکروسرویس**: مقیاس‌پذیری، پایداری، امکان توسعه و مانیتور آسان‌تر.

> **Microservices**: Independent deployable services that collaborate by real-time/asynchronous messaging.
> **Kafka**: Distributed, fault-tolerant message broker powering async communications.
> **Why Microservices?** for scale, reliability, independent deployment, and easier monitoring/tracing.

---

# Java Kafka Microservices Architecture

## Overview

This project implements a comprehensive microservices architecture using Java, Spring Boot, Kafka, and GraalVM Native
Image. The system consists of multiple interconnected services that work together to provide a complete business
solution.

## Architecture Components

### 1. Spring Boot Admin (Port: 8080)

- **Purpose**: Centralized monitoring and log management
- **Features**:
    - Real-time monitoring of all microservices
    - Log aggregation and analysis
    - Performance metrics dashboard
    - Health check monitoring
    - Alert management

### 2. CBI Service (Port: 8081)

- **Purpose**: Central Business Integration service
- **Features**:
    - WSDL integration and SOAP web services
    - REST API integration
    - GraphQL support
    - External service management
    - API gateway functionality

### 3. Schedule Service (Port: 8082)

- **Purpose**: Scheduled data processing and batch operations
- **Features**:
    - Spring Batch integration
    - Quartz scheduler
    - Virtual thread support
    - Thread pool management
    - Cron-based task scheduling

### 4. Workflow Service (Port: 8083)

- **Purpose**: Workflow management and orchestration
- **Features**:
    - Workflow definition and execution
    - Step-by-step process management
    - Conditional logic support
    - Workflow monitoring
    - Integration with other services

### 5. Gateway Service (Port: 8084)

- **Purpose**: API Gateway with authentication
- **Features**:
    - Spring Security integration
    - JWT token authentication
    - OAuth2 support
    - Request routing
    - Rate limiting

### 6. Kafka Manager (Port: 8085)

- **Purpose**: Kafka cluster management and monitoring
- **Features**:
    - Topic management
    - Consumer group monitoring
    - Message publishing
    - Cluster health monitoring
    - Real-time metrics

### 7. UI Frontend (Port: 3000)

- **Purpose**: User interface and workflow designer
- **Features**:
    - React with TypeScript
    - Drag-and-drop workflow designer
    - Real-time monitoring dashboard
    - User authentication
    - Responsive design

## Technology Stack

### Backend

- **Java 21** with GraalVM Native Image
- **Spring Boot 3.2.0**
- **Spring Security** for authentication
- **Spring Kafka** for messaging
- **Spring Batch** for data processing
- **Spring Web Services** for SOAP integration
- **MySQL 8.0** for data persistence
- **Flyway** for database migrations

### Frontend

- **React 18** with TypeScript
- **Vite** for build tooling
- **Ant Design** for UI components
- **React Flow** for workflow designer
- **Zustand** for state management
- **Axios** for API communication

### Infrastructure

- **Docker** for containerization
- **Docker Compose** for orchestration
- **Apache Kafka** for messaging
- **MySQL** for database
- **Nginx** for reverse proxy

## Key Features

### 1. GraalVM Native Image Support

All Java services are compiled to native images for:

- Faster startup times
- Lower memory consumption
- Better performance
- Smaller container images

### 2. AOP Logging

Comprehensive logging across all services:

- Method execution tracking
- Performance monitoring
- Error tracking
- User activity logging
- Database persistence

### 3. Microservices Communication

- **Kafka** for asynchronous messaging
- **REST APIs** for synchronous communication
- **Service discovery** through configuration
- **Circuit breaker** patterns

### 4. Database Architecture

- **Multi-database** setup (one per service)
- **Flyway migrations** for schema management
- **Connection pooling** for performance
- **Transaction management**

### 5. Security

- **JWT tokens** for authentication
- **Role-based access control**
- **API rate limiting**
- **CORS configuration**
- **Secure communication**

## Getting Started

### Prerequisites

- Docker and Docker Compose
- Java 21 (for local development)
- Node.js 18+ (for frontend development)
- Maven 3.8+

### Quick Start

1. Clone the repository
2. Run `docker-compose up -d`
3. Access the services:
    - UI Frontend: http://localhost:3000
    - Spring Boot Admin: http://localhost:8080
    - Gateway Service: http://localhost:8084
    - Kafka UI: http://localhost:8086

### Development Setup

1. Start infrastructure services:
   ```bash
   docker-compose up mysql kafka zookeeper -d
   ```

2. Run services locally:
   ```bash
   # Build shared library
   cd shared-lib && mvn clean install
   
   # Run individual services
   cd spring-boot-admin && mvn spring-boot:run
   cd cbi-service && mvn spring-boot:run
   # ... and so on
   ```

3. Run frontend:
   ```bash
   cd ui-frontend
   npm install
   npm run dev
   ```

## API Documentation

### Authentication

All API endpoints (except public ones) require authentication via JWT token.

**Login Endpoint:**

```
POST /api/auth/login
Content-Type: application/json

{
  "username": "admin",
  "password": "admin123"
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user": {
      "id": 1,
      "username": "admin",
      "email": "admin@example.com",
      "roles": ["ADMIN"]
    },
    "expiresAt": "2024-01-01T12:00:00"
  }
}
```

### Service Endpoints

#### CBI Service

- `POST /api/cbi/rest/{serviceId}` - Call REST API
- `POST /api/cbi/soap/{serviceId}` - Call SOAP service
- `POST /api/cbi/graphql/{serviceId}` - Call GraphQL API
- `POST /api/cbi/wsdl/{serviceId}` - Call WSDL service

#### Schedule Service

- `GET /api/schedule/tasks` - Get scheduled tasks
- `POST /api/schedule/tasks` - Create scheduled task
- `PUT /api/schedule/tasks/{id}` - Update scheduled task
- `DELETE /api/schedule/tasks/{id}` - Delete scheduled task

#### Workflow Service

- `GET /api/workflow/definitions` - Get workflow definitions
- `POST /api/workflow/execute/{definitionId}` - Execute workflow
- `POST /api/workflow/execute-by-name/{workflowName}` - Execute workflow by name

#### Gateway Service

- `POST /api/auth/login` - User login
- `POST /api/auth/register` - User registration
- `POST /api/auth/logout` - User logout
- `GET /api/auth/validate` - Validate token

#### Kafka Manager

- `GET /api/kafka/cluster` - Get cluster info
- `GET /api/kafka/topics/{topicName}` - Get topic info
- `POST /api/kafka/topics` - Create topic
- `DELETE /api/kafka/topics/{topicName}` - Delete topic
- `POST /api/kafka/messages` - Send message

## Configuration

### Environment Variables

Each service can be configured using environment variables:

```yaml
# Database
SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/service_db
SPRING_DATASOURCE_USERNAME: service_user
SPRING_DATASOURCE_PASSWORD: service_password

# Kafka
SPRING_KAFKA_BOOTSTRAP_SERVERS: kafka:9092

# Security
JWT_SECRET: your-secret-key
JWT_EXPIRATION: 86400000
```

### Application Properties

Each service has its own `application.yml` file with service-specific configuration.

## Monitoring and Logging

### Spring Boot Admin

- Centralized monitoring dashboard
- Real-time health checks
- Performance metrics
- Log aggregation

### AOP Logging

All service methods are automatically logged with:

- Execution time
- Parameters and return values
- Error information
- User context

### Kafka Monitoring

- Topic metrics
- Consumer group status
- Message throughput
- Cluster health

For dashboards and Prometheus setup see [Monitoring Guide](./Monitoring.md).

## Deployment

### Docker Deployment

```bash
# Build all services
docker-compose build

# Start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

### Production Considerations

- Use external database
- Configure proper security
- Set up monitoring and alerting
- Implement backup strategies
- Use load balancers
- Configure SSL/TLS

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Support

For support and questions, please create an issue in the repository.

---

## جمع‌بندی و مسیر بعدی

برای مشاهده جزییات نصب و راه‎اندازی به [صفحه نصب](./Installation.md) و برای ابزارهای پایش و مانیتورینگ
به [روش اجرا و مانیتورینگ](./Home.md#روش-اجرا-و-دیباگ-سیستم) مراجعه کنید.

> For setup see the [Installation Guide](./Installation.md) and for monitoring/debugging
> see [System Usage & Monitoring](./Home.md#روش-اجرا-و-دیباگ-سیستم).
