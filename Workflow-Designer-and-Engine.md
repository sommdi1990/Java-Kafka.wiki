## Workflow Designer UI & Engine

این سند توضیح می‌دهد که UI طراحی گردش‌کار (Workflow Designer) چگونه با سرویس `workflow-service`، Kafka، و سایر
سرویس‌ها (مثل `cbi-service` و `schedule-service`) کار می‌کند.

### مدل داده WorkflowDefinition

ورک‌فلوها در جدول `workflow_definitions` ذخیره می‌شوند (کلاس `WorkflowDefinition` در ماژول `shared-lib`):

- **فیلدهای اصلی:**
    - `id` (Long) – شناسه یکتا
    - `name` (String) – نام ورک‌فلو (باید در UI یکتا باشد)
    - `description` (String, اختیاری)
    - `version` (String) – نسخه منطقی
    - `definitionJson` (TEXT) – تعریف JSON گردش‌کار
    - `status` (enum: `DRAFT`, `ACTIVE`, `INACTIVE`, `ARCHIVED`)
    - `createdBy`, `createdAt`, `updatedAt`

### ساختار JSON داخل definitionJson

Workflow Designer از روی گراف React Flow یک JSON مطابق نمونه زیر تولید می‌کند:

```json
{
  "name": "Sample Advanced Workflow",
  "version": "1.0",
  "steps": [
    {
      "name": "service_call-1704110400000",
      "type": "service_call",
      "service": "cbi-service",
      "endpoint": "/api/cbi/rest/1"
    },
    {
      "name": "schedule_task-1704110400001",
      "type": "schedule_task",
      "task": "data-processing",
      "cron": "0 0 12 * * ?"
    },
    {
      "name": "condition-1704110400002",
      "type": "condition",
      "condition": "context.amount > 1000",
      "trueStep": "step-high",
      "falseStep": "step-low"
    },
    {
      "name": "delay-1704110400003",
      "type": "delay",
      "delayMs": 5000
    },
    {
      "name": "external_event-1704110400004",
      "type": "external_event",
      "eventType": "WORKFLOW_COMPLETED"
    }
  ]
}
```

نوع‌های پشتیبانی‌شده (`type`) مطابق مستند `API-Documentation.md` هستند:

- `service_call` – فراخوانی REST/SOAP/CBI (پیام روی Kafka: `service-calls`)
- `graphql_call` – فراخوانی GraphQL (پیام روی Kafka: `graphql-calls`)
- `schedule_task` – زمان‌بندی/Batch (پیام روی Kafka: `schedule-tasks`)
- `data_processing` – پردازش دسته‌ای داده (پیام روی Kafka: `data-processing`)
- `notification` – ارسال نوتیفیکیشن (پیام روی Kafka: `notifications`)
- `condition` – شرط ساده و انشعاب
- `delay` – توقف موقت اجرای ورک‌فلو
- `external_event` – انتشار رویداد دامنه (Kafka: `workflow-external-events`)

### APIهای Workflow Service

کنترلر `WorkflowController` در `workflow-service` APIهای زیر را ارائه می‌دهد:

- **دریافت لیست ورک‌فلوها**
    - `GET /api/workflow/definitions`
    - خروجی: آرایه‌ای از `WorkflowDefinition` (بدون `definitionJson` یا همراه آن)

- **ایجاد ورک‌فلو جدید**
    - `POST /api/workflow/definitions`
    - بدنه:

      ```json
      {
        "name": "My Workflow",
        "description": "Created from UI",
        "version": "1.0",
        "definitionJson": "{ ... }",
        "status": "ACTIVE"
      }
      ```

    - خروجی: `WorkflowDefinition` ایجادشده

- **به‌روزرسانی ورک‌فلو**
    - `PUT /api/workflow/definitions/{id}`

- **تغییر وضعیت (فعال/غیرفعال/آرشیو)**
    - `PATCH /api/workflow/definitions/{id}/status?status=ACTIVE|INACTIVE|ARCHIVED`

- **اجرای ورک‌فلو بر اساس ID**
    - `POST /api/workflow/execute/{definitionId}`
    - بدنه: `Map<String, Object>` شامل پارامترها و context

- **اجرای ورک‌فلو بر اساس نام**
    - `POST /api/workflow/execute-by-name/{workflowName}`
    - در UI Designer از این متد برای اجرا استفاده می‌شود.

### لاگ اجرای ورک‌فلو در دیتابیس

هر بار اجرای ورک‌فلو در جدول `workflow_instances` ذخیره می‌شود (`WorkflowInstance` در `workflow-service`):

- `workflowDefinitionId`, `instanceName`, `status`, `currentStep`
- `contextData` (JSON متناظر با ورودی اجرا)
- `startedBy`, `startedAt`, `completedAt`, `executionTimeMs`
- `errorMessage` (در صورت شکست)

این جدول برای مانیتورینگ، ترِیس و گزارش‌گیری استفاده می‌شود.

### ارتباط با Kafka و سرویس‌ها

- `WorkflowEngine` مطابق `definitionJson` مرحله‌ها را اجرا می‌کند و برای برخی نوع‌ها پیام Kafka ارسال می‌کند:
    - `service_call` → موضوع `service-calls` (مصرف در `cbi-service`)
    - `graphql_call` → موضوع `graphql-calls` (مصرف در `cbi-service`)
    - `schedule_task` → موضوع `schedule-tasks` (مصرف در `schedule-service`)
    - `data_processing` → موضوع `data-processing`
    - `notification` → موضوع `notifications`
    - `external_event` → موضوع `workflow-external-events`

- در `schedule-service` کلاس `ScheduleKafkaListener` پیام‌های `schedule-tasks` را دریافت کرده و متد `processDataBatch`
  را روی `BatchProcessingService` فراخوانی می‌کند.

- در `cbi-service` کلاس `CbiKafkaListener` پیام‌های `service-calls` و `graphql-calls` را دریافت کرده و فعلاً آن‌ها را
  لاگ می‌کند؛ این کلاس قابل گسترش است تا مستقیماً با `ExternalApiService` و `WsdlService` کار کند.

### Workflow Designer UI (React)

فایل `WorkflowDesigner.tsx` در `ui-frontend` یک UI درگ‌-درُپ بر پایه `reactflow` فراهم می‌کند:

- **پالت نودها (Node Types Panel):**
    - دکمه‌هایی برای افزودن نود از نوع‌های:
        - Service Call, Schedule Task, Data Processing, Notification,
          Condition, GraphQL Call, Delay, External Event

- **بوم طراحی (Canvas):**
    - با درگ‌-درُپ نودها و اتصال آن‌ها گراف رسم می‌شود.
    - هر نود دارای `data.stepType` و سایر فیلدهای خاص خودش است.

- **پنل ویژگی‌ها (Node Properties Panel):**
    - در سمت راست، با کلیک روی هر نود فرم ویرایش آن ظاهر می‌شود.
    - فیلدهای فرم بر اساس `stepType` تغییر می‌کنند (مثلاً برای `service_call` سرویس و endpoint، برای `schedule_task` نام
      تسک و کران و ...).
    - تغییرات فرم به‌صورت زنده روی `node.data` اعمال می‌شود.

- **ذخیره‌سازی و اجرا:**
    - نام ورک‌فلو در بالای صفحه قابل ویرایش است.
    - دکمه **Save Workflow**:
        - از روی نودها، `definitionJson` را می‌سازد (مطابق ساختار بالا).
        - متد `saveWorkflow` در `workflowStore` را صدا می‌زند که روی API `POST /api/workflow/definitions` قرار دارد.
    - دکمه **Execute Workflow**:
        - متد `executeWorkflowByName` در استور را صدا می‌زند.
        - این متد در بک‌اند `POST /api/workflow/execute-by-name/{workflowName}` را فراخوانی می‌کند و اجرای کامل ورک‌فلو
          را از طریق `WorkflowEngine` و Kafka شروع می‌کند.

### Workflow Store (Zustand)

فایل `workflowStore.ts` یک استور ساده برای مدیریت وضعیت ورک‌فلوها در UI است:

- **متغیرها:**
    - `workflows`: لیست `WorkflowDefinition` ها
    - `currentWorkflow`: ورک‌فلو انتخاب‌شده
    - `isLoading`: وضعیت بارگذاری

- **متدهای اصلی:**
    - `loadWorkflows()` – فراخوانی `GET /api/workflow/definitions`
    - `saveWorkflow({ name, version, definitionJson, description })` – فراخوانی `POST /api/workflow/definitions` و
      اضافه‌کردن نتیجه به استور
    - `executeWorkflowByName(workflowName, context)` – اجرای ورک‌فلو با `execute-by-name`
    - `updateWorkflowStatus(id, status)` – فعال/غیرفعال‌کردن یا آرشیو ورک‌فلو با API `PATCH`

این ترکیب باعث می‌شود تمام عملیات ساخت، ذخیره، اجرا، لاگ‌گیری و ارتباط بین سرویس‌ها از طریق Kafka و پایگاه‌داده به‌صورت
end-to-end از داخل UI قابل انجام باشد.

### GraphQL برای کوئری‌های پیشرفته Workflow

برای سناریوهایی که نیاز به فیلترهای پیچیده‌تر روی ورک‌فلوها و اجرای آن‌ها دارید (مثلاً «همه ورک‌فلوهای ACTIVE که نامشان
شامل payment است» یا «همه اجرای‌های FAILED در ۲۴ ساعت گذشته!»)، روی `workflow-service` یک لایه GraphQL اضافه شده است.

- **وابستگی:**
    - ماژول `workflow-service` از `spring-boot-starter-graphql` استفاده می‌کند.

- **اسکیما:** در فایل `workflow-service/src/main/resources/graphql/schema.graphqls`
    - تایپ‌ها:
        - `WorkflowDefinition` (مشابه موجودیت JPA با فیلدهای اصلی)
        - `WorkflowInstance` (برای لاگ اجرای ورک‌فلو)
    - روت Query:

      ```graphql
      type Query {
        workflowDefinitions(
          status: String
          nameContains: String
        ): [WorkflowDefinition!]!
  
        workflowInstances(
          status: String
          definitionId: ID
          from: String
          to: String
        ): [WorkflowInstance!]!
      }
      ```

- **کنترلر GraphQL:**
    - کلاس `WorkflowGraphQLController` در `workflow-service`:
        - متد `workflowDefinitions(status, nameContains)`:
            - از روی `WorkflowDefinitionRepository` همه رکوردها را می‌خواند و با `status` (مثلاً `ACTIVE`) و
              `nameContains` فیلتر می‌کند.
        - متد `workflowInstances(status, definitionId, from, to)`:
            - از روی `WorkflowInstanceRepository` لاگ‌ها را می‌خواند و با:
                - `status` (مثلاً `FAILED`)
                - `definitionId` (شناسه ورک‌فلو)
                - بازه زمانی `from` و `to` (رشته ISO-8601 مثل `2025-01-01T00:00:00`)
            - فیلتر می‌کند.

- **نمونه کوئری‌ها:**

    - پیدا کردن همه ورک‌فلوهای فعال که نام‌شان شامل "Sample" است:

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

    - پیدا کردن تمام اجرای‌های FAILED برای یک ورک‌فلو در بازه‌ی زمانی مشخص:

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

این GraphQL API می‌تواند توسط UI فعلی، ابزارهای گزارش‌گیری (مثلاً Grafana با data source GraphQL) یا هر کلاینت دیگری
برای ساخت کوئری‌های داینامیک استفاده شود، بدون این‌که برای هر نیاز، یک REST endpoint جدید تعریف شود.


