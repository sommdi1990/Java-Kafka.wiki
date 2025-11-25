---

# عملیات Kafka و سناریوها

راهنمای سریع برای مدیریت موضوعات، کنترل Lag و اجرای Replay در کلاستر داخلی.

## چرخه حیات Topic

```bash
# ایجاد موضوع جدید
curl -X POST http://localhost:8085/api/kafka/topics \
-H "Content-Type: application/json" \
-d '{"topicName":"orders","partitions":6,"replicationFactor":1}'

# حذف موضوع
curl -X DELETE http://localhost:8085/api/kafka/topics/orders

# بررسی از طریق CLI
docker-compose exec kafka \
kafka-topics --bootstrap-server kafka:9092 --describe --topic orders
```

- تعداد پارتیشن ≥ تعداد مصرف‌کننده‌های همزمان باشد.
- مالکیت و توضیحات موضوع را در جدول `kafka_db.kafka_topics` ثبت کنید.

## تولید و مصرف پیام

```bash
curl -X POST http://localhost:8085/api/kafka/messages \
-H "Content-Type: application/json" \
-d '{"topic":"orders","key":"order-1","message":{"id":1,"status":"NEW"}}'
```

- سرویس‌ها با Spring Kafka و گروه‌های مخصوص خود (`workflow-service-group` و …) مصرف می‌کنند.
- Payload ها را JSON+`version` نگه دارید و برای تراکنش‌های حساس تولیدکننده‌های idempotent فعال کنید.

## کنترل Lag و مقیاس

- Lag را در Grafana (متریک `kafka_consumer_records_lag_max`) یا Kafka UI ببینید.
- در صورت رشد Lag:
1. لاگ سرویس را بررسی کنید (`docker-compose logs <service>`).
2. سرویس را افقی مقیاس کنید: `docker-compose up --scale workflow-service=3 -d`.
3. در صورت نیاز به توان بیشتر، تعداد پارتیشن‌ها را افزایش دهید.

## Retry و DLQ

- از Handlerهای خطا در Spring Kafka با backoff نمایی استفاده کنید.
- پیام‌های مشکل‌دار را به موضوع `<topic>.DLQ` بفرستید و در دیتابیس `kafka_db.kafka_consumer_groups` برای تحلیل ذخیره کنید.
- برای حفظ ترتیب، کلید پیام را بر اساس شناسه کسب‌وکاری انتخاب کنید.

## Replay / Backfill

```bash
docker-compose exec kafka kafka-consumer-groups \
--bootstrap-server kafka:9092 \
--group workflow-service-group \
--topic workflow-events \
--reset-offsets --to-earliest --execute
```

- قبل از تغییر Offset مصرف‌کننده را متوقف کنید.
- بازه زمانی Replay و اثر آن را در تیکت یا لاگ عملیات ثبت کنید.

## پایش و متریک‌ها

- Prometheus متریک‌های Kafka را جمع‌آوری می‌کند؛ نمونه‌های مهم:
- `kafka_server_brokertopicmetrics_messagesin_total`: نرخ ورود پیام.
- `kafka_network_requestmetrics_requests_total{request="Produce"}`: فشار تولیدکننده‌ها.
- `kafka_consumer_records_lag_max`: شاخص اصلی SLA.
- برای مانیتورینگ عمیق JVM می‌توانید `KAFKA_JMX_PORT` را نیز فعال کنید.

## بازیابی و پشتیبان‌گیری

- نگهداری (Retention) را متناسب با نیاز هر موضوع تنظیم کنید.
- برای داده‌های حیاتی، Mirror یا Export به آبجکت‌استوریج (Kafka Connect) پیشنهاد می‌شود.
- در مانورهای DR، خروجی را با checksum تأیید و در کلاستر Stage بازگردانی کنید.

## خطاهای متداول

- **Bootstrap اشتباه** → مقدار `SPRING_KAFKA_BOOTSTRAP_SERVERS` باید `kafka:9092` باشد.
- **موضوع وجود ندارد** → قبل از انتشار نسخه جدید موضوع را بسازید و در اسکریپت‌های init ثبت کنید.
- **ناسازگاری Serializer** → نوع Serializer تولیدکننده/مصرف‌کننده را هماهنگ کنید و نسخه‌گذاری را در Header قرار دهید.
- **Rebalance مداوم** → مقدار `max.poll.interval.ms` و زمان پردازش هر پیام را بررسی و عملیات طولانی را از حلقه مصرف جدا کنید.


