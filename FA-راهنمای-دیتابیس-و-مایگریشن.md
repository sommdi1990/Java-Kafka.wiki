---

# راهنمای دیتابیس و مایگریشن (Flyway)

این صفحه ساختار دیتابیس هر سرویس و روال اعمال تغییرات اسکیمای دیتابیس با Flyway را توضیح می‌دهد.

## نمای کلی

- برای هر سرویس یک دیتابیس مجزا: `admin_db`, `cbi_db`, `schedule_db`, `workflow_db`, `gateway_db`, `kafka_db`
- هر سرویس کاربر اختصاصی خود را دارد و فقط به دیتابیس خودش دسترسی دارد
- تغییرات ساختاری از طریق اسکریپت‌های SQL نسخه‌دار (Flyway) اعمال می‌شود

## جداول مهم

- `admin_db.system_logs`: ثبت لاگ‌ها و شاخص‌ها
- `cbi_db.external_services`: سرویس‌های خارجی و تنظیمات اتصال
- `schedule_db.scheduled_tasks`: وظایف زمان‌بندی‌شده و آمار اجرا
- `workflow_db.workflow_definitions` و `workflow_db.workflow_instances`: تعریف و اجرای گردش‌کار
- `gateway_db.users` و `gateway_db.user_roles`: کاربران و نقش‌ها
- `kafka_db.kafka_topics` و `kafka_db.kafka_consumer_groups`: موضوعات و گروه‌های مصرف‌کننده

## اجرای مایگریشن

### داخل Docker

```bash
docker-compose exec <service> mvn -q -DskipTests flyway:migrate
```

### توسعه محلی

```bash
cd cbi-service
mvn -q -DskipTests flyway:migrate \
-Dflyway.url=jdbc:mysql://localhost:3306/cbi_db \
-Dflyway.user=cbi_user \
-Dflyway.password=cbi_password
```

## ایجاد مایگریشن جدید

1. فایل SQL جدید در مسیر `src/main/resources/db/migration`
2. نام‌گذاری: `V<next>__<description>.sql`
3. ایندکس‌های لازم و قیود را اضافه کنید
4. ابتدا روی دیتابیس تمیز و سپس روی دیتابیس واقعی تست کنید


