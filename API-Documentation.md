---

# راهنمای مستندسازی و مصرف API

این بخش شامل مستندات کامل API برای سرویس‌های سامانه Java Kafka است. پیش از مصرف هرکدام، توکن معتبر دریافت کرده و سپس درخواست ارسال نمایید. مثال تست ساده هر API با curl در انتهای هر بخش ارائه شده است.

---

# API Documentation

## Overview

This document provides comprehensive API documentation for all microservices in the Java Kafka Microservices
architecture.

## Authentication

All API endpoints (except public ones) require authentication via JWT token.

### Login (User)

**Endpoint:** `POST /api/auth/login`

**Request:**

```json
{
  "username": "admin",
  "password": "admin123"
}
```

**Response:**

```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user": {
      "id": 1,
      "username": "admin",
      "email": "admin@example.com",
      "roles": ["ADMIN"]
    },
    "expiresAt": "2024-01-01T12:00:00"
  },
  "timestamp": "2024-01-01T10:00:00"
}
```

### Register

**Endpoint:** `POST /api/auth/register`

**Request:**

```json
{
  "username": "newuser",
  "email": "user@example.com",
  "password": "password123",
  "firstName": "John",
  "lastName": "Doe"
}
```

**Response:**

```json
{
  "success": true,
  "message": "Registration successful",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user": {
      "id": 2,
      "username": "newuser",
      "email": "user@example.com",
      "roles": ["USER"]
    },
    "expiresAt": "2024-01-01T12:00:00"
  },
  "timestamp": "2024-01-01T10:00:00"
}
```

### Logout

**Endpoint:** `POST /api/auth/logout`

**Headers:**

```
Authorization: Bearer <token>
```

**Response:**

```json
{
  "success": true,
  "message": "Logout successful",
  "data": "Token invalidated",
  "timestamp": "2024-01-01T10:00:00"
}
```

### Validate Token

**Endpoint:** `GET /api/auth/validate`

**Headers:**

```
Authorization: Bearer <token>
```

**Response:**

```json
{
  "success": true,
  "message": "Token validation successful",
  "data": {
    "valid": true,
    "username": "admin",
    "message": "Token is valid"
  },
  "timestamp": "2024-01-01T10:00:00"
}
```

### Service Token (Client Credentials)

For backend integrations and service-to-service calls, use a dedicated service token instead of user credentials.

**Endpoint:** `POST /api/auth/service-token`

**Request:**

```json
{
  "clientId": "service-client",
  "clientSecret": "service-secret"
}
```

**Response:**

```json
{
  "success": true,
  "message": "Service token issued",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "clientId": "service-client",
    "roles": ["ADMIN"],
    "expiresAt": "2024-01-01T12:00:00"
  },
  "timestamp": "2024-01-01T10:00:00"
}
```

## CBI Service API

### REST API Call

**Endpoint:** `POST /api/cbi/rest/{serviceId}`

**Headers:**

```
Authorization: Bearer <token>
Content-Type: application/json
```

**Request:**

```json
{
  "param1": "value1",
  "param2": "value2"
}
```

**Response:**

```json
{
  "success": true,
  "message": "REST API call completed",
  "data": "Response from external service",
  "timestamp": "2024-01-01T10:00:00"
}
```

### SOAP Service Call

**Endpoint:** `POST /api/cbi/soap/{serviceId}`

**Headers:**

```
Authorization: Bearer <token>
Content-Type: text/xml
SOAPAction: <SOAP_ACTION>
```

**Request body (raw XML):**

```xml
<?xml version="1.0"?>
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/">
  <soapenv:Header/>
  <soapenv:Body>
    <!-- SOAP payload here -->
  </soapenv:Body>
</soapenv:Envelope>
```

**Response:**

```json
{
  "success": true,
  "message": "SOAP service call completed",
  "data": "<SOAP raw response as String>",
  "timestamp": "2024-01-01T10:00:00"
}
```

### GraphQL API Call

**Endpoint:** `POST /api/cbi/graphql/{serviceId}`

**Headers:**

```
Authorization: Bearer <token>
Content-Type: application/json
```

**Request:**

```json
{
  "query": "query { user(id: 1) { name email } }",
  "variables": {
    "id": 1
  }
}
```

**Response:**

```json
{
  "success": true,
  "message": "GraphQL API call completed",
  "data": "GraphQL response",
  "timestamp": "2024-01-01T10:00:00"
}
```

### WSDL Service Call

**Endpoint:** `POST /api/cbi/wsdl/{serviceId}`

**Headers:**

```
Authorization: Bearer <token>
Content-Type: application/json
```

**Request:**

```json
{
  "operationName": "Add",
  "parameters": {
    "intA": 5,
    "intB": 3
  }
}
```

**Response:**

```json
{
  "success": true,
  "message": "WSDL service call completed",
  "data": "WSDL response",
  "timestamp": "2024-01-01T10:00:00"
}
```

## Schedule Service API

### Get Scheduled Tasks

**Endpoint:** `GET /api/schedule/tasks`

**Headers:**

```
Authorization: Bearer <token>
```

**Response:**

```json
{
  "success": true,
  "message": "Scheduled tasks retrieved successfully",
  "data": [
    {
      "id": 1,
      "taskName": "Daily Data Processing",
      "description": "Process daily data batch",
      "cronExpression": "0 0 2 * * ?",
      "taskType": "DATA_PROCESSING",
      "isActive": true,
      "lastExecution": "2024-01-01T02:00:00",
      "nextExecution": "2024-01-02T02:00:00",
      "executionCount": 30,
      "successCount": 28,
      "failureCount": 2,
      "averageExecutionTimeMs": 1500
    }
  ],
  "timestamp": "2024-01-01T10:00:00"
}
```

### Create Scheduled Task

**Endpoint:** `POST /api/schedule/tasks`

**Headers:**

```
Authorization: Bearer <token>
Content-Type: application/json
```

**Request:**

```json
{
  "taskName": "New Task",
  "description": "Task description",
  "cronExpression": "0 0 12 * * ?",
  "taskType": "DATA_PROCESSING",
  "isActive": true
}
```

**Response:**

```json
{
  "success": true,
  "message": "Scheduled task created successfully",
  "data": {
    "id": 2,
    "taskName": "New Task",
    "description": "Task description",
    "cronExpression": "0 0 12 * * ?",
    "taskType": "DATA_PROCESSING",
    "isActive": true,
    "executionCount": 0,
    "successCount": 0,
    "failureCount": 0
  },
  "timestamp": "2024-01-01T10:00:00"
}
```

### Update Scheduled Task

**Endpoint:** `PUT /api/schedule/tasks/{id}`

**Headers:**

```
Authorization: Bearer <token>
Content-Type: application/json
```

**Request:**

```json
{
  "taskName": "Updated Task",
  "description": "Updated description",
  "cronExpression": "0 0 18 * * ?",
  "isActive": false
}
```

**Response:**

```json
{
  "success": true,
  "message": "Scheduled task updated successfully",
  "data": {
    "id": 2,
    "taskName": "Updated Task",
    "description": "Updated description",
    "cronExpression": "0 0 18 * * ?",
    "isActive": false
  },
  "timestamp": "2024-01-01T10:00:00"
}
```

### Delete Scheduled Task

**Endpoint:** `DELETE /api/schedule/tasks/{id}`

**Headers:**

```
Authorization: Bearer <token>
```

**Response:**

```json
{
  "success": true,
  "message": "Scheduled task deleted successfully",
  "data": "Task deleted",
  "timestamp": "2024-01-01T10:00:00"
}
```

## Workflow Service API

### Get Workflow Definitions

**Endpoint:** `GET /api/workflow/definitions`

**Headers:**

```
Authorization: Bearer <token>
```

**Response:**

```json
{
  "success": true,
  "message": "Workflow definitions retrieved successfully",
  "data": [
    {
      "id": 1,
      "name": "Sample Workflow",
      "description": "A sample workflow for demonstration",
      "version": "1.0",
      "status": "ACTIVE",
      "createdBy": "system",
      "createdAt": "2024-01-01T10:00:00",
      "updatedAt": "2024-01-01T10:00:00"
    }
  ],
  "timestamp": "2024-01-01T10:00:00"
}
```

### Execute Workflow by ID

**Endpoint:** `POST /api/workflow/execute/{definitionId}`

**Headers:**

```
Authorization: Bearer <token>
Content-Type: application/json
```

**Request:**

```json
{
  "param1": "value1",
  "param2": "value2",
  "context": {
    "userId": 1,
    "sessionId": "session123"
  }
}
```

**Response:**

```json
{
  "success": true,
  "message": "Workflow executed successfully",
  "data": {
    "id": 1,
    "workflowDefinitionId": 1,
    "instanceName": "Sample Workflow_1704110400000",
    "status": "COMPLETED",
    "currentStep": "step3",
    "startedBy": "system",
    "startedAt": "2024-01-01T10:00:00",
    "completedAt": "2024-01-01T10:00:05",
    "executionTimeMs": 5000
  },
  "timestamp": "2024-01-01T10:00:00"
}
```

### Execute Workflow by Name

**Endpoint:** `POST /api/workflow/execute-by-name/{workflowName}`

**Headers:**

```
Authorization: Bearer <token>
Content-Type: application/json
```

**Request:**

```json
{
  "param1": "value1",
  "param2": "value2"
}
```

**Response:**

```json
{
  "success": true,
  "message": "Workflow executed successfully",
  "data": {
    "id": 2,
    "workflowDefinitionId": 1,
    "instanceName": "Sample Workflow_1704110400000",
    "status": "COMPLETED",
    "startedBy": "system",
    "startedAt": "2024-01-01T10:00:00",
    "completedAt": "2024-01-01T10:00:05",
    "executionTimeMs": 5000
  },
  "timestamp": "2024-01-01T10:00:00"
}
```

### Advanced Workflow Definition (JSON)

Workflows consist of ordered `steps` that the `WorkflowEngine` executes. Each step has a `type` and type-specific
fields.
Supported `type` values include:

- `service_call` – asynchronous REST/SOAP/CBI call (emits to Kafka topic `service-calls`)
- `graphql_call` – GraphQL integration (emits to Kafka topic `graphql-calls`)
- `schedule_task` – schedule/batch-related actions (topic `schedule-tasks`)
- `data_processing` – batch/data pipeline work (topic `data-processing`)
- `notification` – email/SMS/other notifications (topic `notifications`)
- `condition` – simple branching based on context
- `delay` – pause workflow for a number of milliseconds
- `external_event` – publish a domain event and continue (topic `workflow-external-events`)

Example workflow JSON (stored inside `WorkflowDefinition.definitionJson`):

```json
{
  "name": "Sample Advanced Workflow",
  "version": "1.1",
  "steps": [
    {
      "name": "step1-rest",
      "type": "service_call",
      "service": "cbi-service",
      "endpoint": "/api/cbi/rest/1"
    },
    {
      "name": "step2-graphql",
      "type": "graphql_call",
      "service": "cbi-service",
      "query": "query { countries { code name } }"
    },
    {
      "name": "step3-condition",
      "type": "condition",
      "condition": "context.amount > 1000",
      "trueStep": "step4-high-amount",
      "falseStep": "step5-normal-amount"
    },
    {
      "name": "step4-delay",
      "type": "delay",
      "delayMs": 5000
    },
    {
      "name": "step6-event",
      "type": "external_event",
      "eventType": "WORKFLOW_COMPLETED"
    }
  ]
}
```

### Workflow GraphQL API

Workflow Service همچنین یک endpoint گراف گرافQL در مسیر `/graphql` دارد که برای جست‌وجوهای پیشرفته استفاده می‌شود.

**Schema (خلاصه):**

```graphql
type Query {
  workflowDefinitions(status: String, nameContains: String): [WorkflowDefinition!]!
  workflowInstances(status: String, definitionId: ID, from: String, to: String): [WorkflowInstance!]!
}
```

**نمونه کوئری‌ها:**

- لیست ورک‌فلوهای فعال که نامشان شامل کلمه‌ای خاص است:

```graphql
query {
  workflowDefinitions(status: "ACTIVE", nameContains: "Sample") {
    id
    name
    status
    createdAt
  }
}
```

- لیست اجرای‌هایی که FAILED شده‌اند در بازه زمانی مشخص:

```graphql
query {
  workflowInstances(
    status: "FAILED"
    definitionId: 1
    from: "2025-01-01T00:00:00"
    to: "2025-01-02T00:00:00"
  ) {
    id
    instanceName
    status
    errorMessage
    startedAt
    completedAt
  }
}
```

> برای جزئیات بیشتر به فایل `Workflow-Designer-and-Engine.md` مراجعه کنید.

## Kafka Manager API

### Get Cluster Info

**Endpoint:** `GET /api/kafka/cluster`

**Headers:**

```
Authorization: Bearer <token>
```

**Response:**

```json
{
  "success": true,
  "message": "Cluster info retrieved successfully",
  "data": {
    "clusterId": "kafka-cluster-123",
    "brokers": 1,
    "topics": 5,
    "consumerGroups": 6
  },
  "timestamp": "2024-01-01T10:00:00"
}
```

### Get Topic Info

**Endpoint:** `GET /api/kafka/topics/{topicName}`

**Headers:**

```
Authorization: Bearer <token>
```

**Response:**

```json
{
  "success": true,
  "message": "Topic info retrieved successfully",
  "data": {
    "name": "service-calls",
    "partitions": 3,
    "isInternal": false
  },
  "timestamp": "2024-01-01T10:00:00"
}
```

### Get Topic Metrics

**Endpoint:** `GET /api/kafka/topics/{topicName}/metrics`

**Headers:**

```
Authorization: Bearer <token>
```

**Response:**

```json
{
  "success": true,
  "message": "Topic metrics retrieved successfully",
  "data": {
    "topic": "service-calls",
    "totalMessages": 1000,
    "beginningOffset": 0,
    "endOffset": 1000
  },
  "timestamp": "2024-01-01T10:00:00"
}
```

### Create Topic

**Endpoint:** `POST /api/kafka/topics`

**Headers:**

```
Authorization: Bearer <token>
Content-Type: application/json
```

**Request:**

```json
{
  "topicName": "new-topic",
  "partitions": 3,
  "replicationFactor": 1
}
```

**Response:**

```json
{
  "success": true,
  "message": "Topic created successfully",
  "data": "new-topic",
  "timestamp": "2024-01-01T10:00:00"
}
```

### Delete Topic

**Endpoint:** `DELETE /api/kafka/topics/{topicName}`

**Headers:**

```
Authorization: Bearer <token>
```

**Response:**

```json
{
  "success": true,
  "message": "Topic deleted successfully",
  "data": "new-topic",
  "timestamp": "2024-01-01T10:00:00"
}
```

### Send Message

**Endpoint:** `POST /api/kafka/messages`

**Headers:**

```
Authorization: Bearer <token>
Content-Type: application/json
```

**Request:**

```json
{
  "topic": "service-calls",
  "key": "message-key",
  "message": {
    "type": "service_call",
    "data": "Hello Kafka"
  }
}
```

**Response:**

```json
{
  "success": true,
  "message": "Message sent successfully",
  "data": "Message sent to topic: service-calls",
  "timestamp": "2024-01-01T10:00:00"
}
```

### Get Consumer Group Info

**Endpoint:** `GET /api/kafka/consumer-groups/{groupId}`

**Headers:**

```
Authorization: Bearer <token>
```

**Response:**

```json
{
  "success": true,
  "message": "Consumer group info retrieved successfully",
  "data": {
    "groupId": "cbi-service-group",
    "state": "Stable",
    "members": 1
  },
  "timestamp": "2024-01-01T10:00:00"
}
```

## Spring Boot Admin API

### Get Logs

**Endpoint:** `GET /api/logs`

**Headers:**

```
Authorization: Bearer <token>
```

**Query Parameters:**

- `page` (optional): Page number (default: 0)
- `size` (optional): Page size (default: 20)
- `serviceName` (optional): Filter by service name
- `logLevel` (optional): Filter by log level
- `startDate` (optional): Start date filter (ISO format)
- `endDate` (optional): End date filter (ISO format)

**Response:**

```json
{
  "success": true,
  "message": "Logs retrieved successfully",
  "data": {
    "content": [
      {
        "id": 1,
        "serviceName": "cbi-service",
        "methodName": "callRestApi",
        "className": "CbiController",
        "logLevel": "INFO",
        "message": "REST API call completed",
        "executionTimeMs": 150,
        "userId": "admin",
        "sessionId": "session123",
        "requestId": "req123",
        "ipAddress": "127.0.0.1",
        "userAgent": "Mozilla/5.0...",
        "createdAt": "2024-01-01T10:00:00"
      }
    ],
    "totalElements": 100,
    "totalPages": 5,
    "size": 20,
    "number": 0
  },
  "timestamp": "2024-01-01T10:00:00"
}
```

### Get Slow Executions

**Endpoint:** `GET /api/logs/slow-executions`

**Headers:**

```
Authorization: Bearer <token>
```

**Query Parameters:**

- `threshold` (optional): Execution time threshold in ms (default: 1000)
- `startDate` (required): Start date filter (ISO format)
- `endDate` (required): End date filter (ISO format)

**Response:**

```json
{
  "success": true,
  "message": "Slow executions retrieved successfully",
  "data": [
    {
      "id": 1,
      "serviceName": "schedule-service",
      "methodName": "processDataBatch",
      "className": "BatchProcessingService",
      "logLevel": "INFO",
      "message": "Method executed successfully",
      "executionTimeMs": 2500,
      "createdAt": "2024-01-01T10:00:00"
    }
  ],
  "timestamp": "2024-01-01T10:00:00"
}
```

### Get Statistics

**Endpoint:** `GET /api/logs/statistics`

**Headers:**

```
Authorization: Bearer <token>
```

**Query Parameters:**

- `serviceName` (optional): Filter by service name
- `startDate` (required): Start date filter (ISO format)
- `endDate` (required): End date filter (ISO format)

**Response:**

```json
{
  "success": true,
  "message": "Statistics retrieved successfully",
  "data": {
    "totalLogs": 1000,
    "serviceName": "cbi-service",
    "startDate": "2024-01-01T00:00:00",
    "endDate": "2024-01-01T23:59:59"
  },
  "timestamp": "2024-01-01T10:00:00"
}
```

## Error Responses

### Authentication Error

**Status Code:** 401 Unauthorized

**Response:**

```json
{
  "success": false,
  "message": "Invalid credentials",
  "timestamp": "2024-01-01T10:00:00"
}
```

### Authorization Error

**Status Code:** 403 Forbidden

**Response:**

```json
{
  "success": false,
  "message": "Access denied",
  "timestamp": "2024-01-01T10:00:00"
}
```

### Validation Error

**Status Code:** 400 Bad Request

**Response:**

```json
{
  "success": false,
  "message": "Validation failed",
  "data": {
    "field": "username",
    "error": "Username is required"
  },
  "timestamp": "2024-01-01T10:00:00"
}
```

### Server Error

**Status Code:** 500 Internal Server Error

**Response:**

```json
{
  "success": false,
  "message": "Internal server error",
  "timestamp": "2024-01-01T10:00:00"
}
```

## Rate Limiting

API endpoints are rate-limited to prevent abuse:

- **Authentication endpoints**: 5 requests per minute per IP
- **General API endpoints**: 100 requests per minute per user
- **Admin endpoints**: 200 requests per minute per admin user

Rate limit headers are included in responses:

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1704110400
```

## WebSocket Endpoints

### Real-time Logs

**Endpoint:** `WS /ws/logs`

**Connection:**

```javascript
const ws = new WebSocket('ws://localhost:8080/ws/logs');
ws.onmessage = (event) => {
  const log = JSON.parse(event.data);
  console.log(log);
};
```

### Real-time Metrics

**Endpoint:** `WS /ws/metrics`

**Connection:**

```javascript
const ws = new WebSocket('ws://localhost:8080/ws/metrics');
ws.onmessage = (event) => {
  const metrics = JSON.parse(event.data);
  console.log(metrics);
};
```

## SDK Examples

### JavaScript/TypeScript

```typescript
import axios from 'axios';

const api = axios.create({
  baseURL: 'http://localhost:8084/api',
  headers: {
    'Content-Type': 'application/json'
  }
});

// Add token to requests
api.interceptors.request.use((config) => {
  const token = localStorage.getItem('token');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Login
const login = async (username: string, password: string) => {
  const response = await api.post('/auth/login', { username, password });
  return response.data;
};

// Execute workflow
const executeWorkflow = async (workflowId: number, context: any) => {
  const response = await api.post(`/workflow/execute/${workflowId}`, context);
  return response.data;
};
```

### Java

```java
@Service
public class ApiClient {
    
    private final RestTemplate restTemplate;
    private final String baseUrl = "http://localhost:8084/api";
    
    public ApiResponse<WorkflowInstance> executeWorkflow(Long workflowId, Map<String, Object> context) {
        HttpHeaders headers = new HttpHeaders();
        headers.setContentType(MediaType.APPLICATION_JSON);
        headers.setBearerAuth(getToken());
        
        HttpEntity<Map<String, Object>> request = new HttpEntity<>(context, headers);
        
        ResponseEntity<ApiResponse> response = restTemplate.postForEntity(
            baseUrl + "/workflow/execute/" + workflowId,
            request,
            ApiResponse.class
        );
        
        return response.getBody();
    }
}
```

### Python

```python
import requests
import json

class ApiClient:
    def __init__(self, base_url="http://localhost:8084/api"):
        self.base_url = base_url
        self.session = requests.Session()
        self.token = None
    
    def login(self, username, password):
        response = self.session.post(
            f"{self.base_url}/auth/login",
            json={"username": username, "password": password}
        )
        data = response.json()
        if data["success"]:
            self.token = data["data"]["token"]
            self.session.headers.update({
                "Authorization": f"Bearer {self.token}"
            })
        return data
    
    def execute_workflow(self, workflow_id, context):
        response = self.session.post(
            f"{self.base_url}/workflow/execute/{workflow_id}",
            json=context
        )
        return response.json()
```

---

## سوالات متداول استفاده از API

- چگونه توکن بگیرم؟ توسط login در Gateway Service
- تست سریع ارتباط؟ با curl و دریافت http status و مشاهده خروجی صحیح
- خطاهای رایج؟ عمدتاً مربوط به توکن نامعتبر یا پیکربندی اشتباه است

> For API issues check authentication, endpoint paths, and see error messages for debugging tips.
