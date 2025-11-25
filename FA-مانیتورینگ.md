---

# راهنمای مانیتورینگ (Prometheus، Grafana، Spring Boot Admin)

این صفحه نسخه خلاصه فارسی از راهنمای مانیتورینگ است و مسیرها و دستورهای عملیاتی را مشخص می‌کند.

## اجزای اصلی و آدرس‌ها

| مؤلفه | آدرس پیش‌فرض | توضیحات |
|-------|--------------|---------|
| Spring Boot Admin | http://localhost:8080 | مشاهده سلامت، لاگ و متریک‌ها |
| Prometheus | http://localhost:9090 | ذخیره‌سازی متریک‌ها، بدون احراز هویت |
| Grafana | http://localhost:9091 | کاربر `admin / admin123` (حتماً تغییر دهید) |
| Kafka UI | http://localhost:8086 | مانیتور موضوعات و کانسومرها |
| Load Balancer (Nginx) | http://localhost | دسترسی تجمیعی به UI و سرویس‌ها |

## تنظیم Prometheus

- فایل اصلی: `monitoring/prometheus/prometheus.yml`
- هر سرویس باید متریک‌ها را در مسیر `/actuator/prometheus` اکسپوز کند.
- برای افزودن سرویس جدید، هدف (`target`) را به `static_configs` اضافه کنید.
- تست سریع:

```bash
curl http://localhost:9090/api/v1/targets | jq '.data.activeTargets[].health'
```

## داشبوردهای Grafana

- فایل‌های آماده در `monitoring/grafana/dashboards/`
- Datasource پیش‌فرض از مسیر `monitoring/grafana/datasources/` بارگذاری می‌شود.
- داشبورد «Microservices Overview» وضعیت JVM، خطاهای HTTP، Lag کافکا و اتصال دیتابیس را نمایش می‌دهد.
- داشبورد «Kafka & DB Overview» روی Lag مصرف‌کننده، نرخ پیام‌های Kafka و اشباع کانکشن‌پول دیتابیس تمرکز دارد.
- برای خروجی گرفتن از یک داشبورد:

```bash
curl -H "Authorization: Bearer <API_KEY>" \
http://localhost:9091/api/dashboards/uid/<uid> > monitoring/grafana/dashboards/<name>.json
```

## Spring Boot Admin

- هر سرویس با تنظیم `spring.boot.admin.client.url` ثبت می‌شود.
- از تب `Loggers` می‌توانید سطح لاگ را بدون ری‌استارت تغییر دهید.
- نوتیفیکیشن سرویس‌های DOWN را در همان پنل پیکربندی کنید.

## آلارم‌های پیشنهادی

- **سرویس از دسترس خارج**: `up{job="gateway-service"} == 0` به مدت ۱ دقیقه
- **خطای HTTP زیاد**: نسبت درخواست‌های 5xx بالاتر از ۵٪ طی ۵ دقیقه
- **Lag کافکا**: `kafka_consumer_records_lag_max > 500`
- **اشباع کانکشن دیتابیس**: نسبت `hikaricp_connections_active` به کل بالاتر از ۹۰٪

## چک‌لیست فعال‌سازی Micrometer و Tracing

```xml
<dependency>
<groupId>io.micrometer</groupId>
<artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

```yaml
management:
endpoints:
web:
exposure:
include: health,info,metrics,prometheus
metrics:
tags:
application: ${spring.application.name}
```

- برای فعال‌سازی tracing توزیع‌شده، در سرویس‌های جاوا از Micrometer Tracing + OpenTelemetry OTLP استفاده شده و متغیر زیر در `docker-compose.yml` تنظیم شده است:

```yaml
MANAGEMENT_OTLP_TRACING_ENDPOINT: http://tempo:4318/v1/traces
MANAGEMENT_TRACING_SAMPLING_PROBABILITY: 1.0
```

## عیب‌یابی سریع

- **پنل خالی در Grafana**: datasource را بررسی کرده و در صورت نیاز کانتینر grafana را ری‌استارت کنید.
- **هدف Prometheus آفلاین**: وضعیت سرویس و شبکه داخلی را با `docker-compose logs` بررسی کنید.
- **کاربر پیش‌فرض Grafana**: حتماً رمز را با متغیر `GF_SECURITY_ADMIN_PASSWORD` تغییر دهید.

## روتین روزانه

1. وضعیت همه سرویس‌ها در SBA باید `UP` باشد.
2. داشبورد «Microservices Overview» را برای CPU/Memory و خطاها مرور کنید.
3. صفحه Alerts در Prometheus/Grafana باید بدون وضعیت `firing` باشد.
4. میزان Lag مصرف‌کنندگان Kafka کمتر از حد SLA باشد.


