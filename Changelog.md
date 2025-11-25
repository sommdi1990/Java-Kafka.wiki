---

# Changelog / تغییرات سامانه Java Kafka

این صفحه رویدادها، نسخه‌بندی‌ها و تغییرات مهم سامانه را به شیوه استاندارد Wiki مستند می‌کند.

## 🚀 [آخرین تغییرات]

### 2025-11-25
- گسترش اینتگریشن با سرویس‌های خارجی (REST / SOAP / GraphQL) در `CBI Service` به‌همراه انواع احراز هویت (Basic/API Key/JWT).
- افزودن قابلیت‌های پیشرفته Workflow (قدم‌های `graphql_call`, `delay`, `external_event` و …) و همگام‌سازی با UI `Workflow Designer`.
- ایجاد داشبورد جدید «Kafka & DB Overview» در Grafana برای پایش Lag مصرف‌کننده‌ها و اشباع کانکشن‌پول دیتابیس.
- پیاده‌سازی tracing توزیع‌شده با Micrometer Tracing + OpenTelemetry OTLP و Grafana Tempo برای ردیابی end-to-end.
- اضافه‌شدن endpoint صدور توکن سرویسی (`POST /api/auth/service-token`) برای سناریوهای service-to-service.

### 2025-10-28
- اضافه‌شدن پشتیبانی از GraalVM Native Image برای تمامی سرویس‌ها
- پیاده‌سازی سیستم AOP Logging جامع در کل سرویس‌ها جهت ردگیری، مشاهده لاگ و ارزیابی کارایی
- تهیه مستندات کامل API برای استفاده یکپارچه‌ی سرویس‌ها
- اضافه‌شدن بخش طراحی گردش کار (Workflow Designer) در UI
- استفاده از Spring Batch جهت اجرای پردازش‌های دسته‌ای و زمان‌بندی‌شده

## 📅 تغییرات کلان زیرساخت
- معماری میکروسرویس مبتنی بر Java و Spring Boot
- افزودن سرویس‌های مستقل: Spring Boot Admin، CBI، Gateway، Workflow، Schedule، Kafka Manager، UI React
- راه‌اندازی سیستم پایش مرکزی (Prometheus, Grafana, Spring Boot Admin)
- استقرار دیتابیس جداگانه برای هر سرویس و استفاده از Flyway برای مدیریت migration
- بهینه‌سازی ارتباط سرویس‌ها با Kafka و تقسیم‌بندی موضوعات

## 🔦 Roadmap و برنامه توسعه آتی
- بهبود ذخیره‌سازی و نسخه‌بندی Workflowها و افزودن UI لیست/جست‌وجوی گردش‌کارها
- تکمیل سناریوهای tracing (جست‌وجوی Trace از روی شناسه Workflow/Request در Grafana)
- افزودن تست‌های یکپارچه بیشتر برای CBI و Workflow و پوشش خطاهای مرزی

---

> برای مشاهده کامل مستندات یا پرسش در خصوص هر تغییر به سایر صفحات ویکی یا تیم توسعه مراجعه کنید.
