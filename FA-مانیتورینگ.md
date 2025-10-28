---

# راهنمای مانیتورینگ (Prometheus، Grafana، Spring Boot Admin)

## اجزا

- Spring Boot Admin: داشبورد سلامت و لاگ
- Prometheus: جمع‌آوری متریک‌ها
- Grafana: داشبوردها و آلارم‌ها

## دسترسی

- SBA: http://localhost:8080
- Kafka UI: http://localhost:8086

## تنظیم Micrometer

در هر سرویس وابستگی Prometheus و اکسپوز کردن `/actuator/prometheus` را فعال کنید.


