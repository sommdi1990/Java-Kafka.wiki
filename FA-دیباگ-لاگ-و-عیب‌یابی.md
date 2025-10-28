---

# دیباگ، لاگ‌ها و عیب‌یابی

این راهنما روش‌های مشاهده لاگ‌ها، دیباگ سرویس‌ها و رفع خطاهای متداول را بیان می‌کند.

## دستورات سریع

```bash
docker-compose ps
docker-compose logs -f
docker-compose logs -f gateway-service
docker-compose exec gateway-service sh
```

## منابع لاگ

- لاگ داکر: `docker-compose logs [-f] <service>`
- Spring Boot Admin: لاگ متمرکز، سلامت و متریک‌ها
- فایل‌های برنامه: مسیر `/app/logs/` داخل کانتینر

## خطاهای متداول

- اشغال بودن پورت → بررسی با `netstat` یا `lsof`، تغییر پورت‌ها
- خطای اتصال دیتابیس → بررسی اعتبارنامه و دسترسی شبکه
- عدم دسترسی به Kafka → صحت `kafka:9092` و وضعیت سرویس‌ها
- خطای Flyway → اعتبار اسکیما و دسترسی، اجرای دستی `flyway:migrate`


