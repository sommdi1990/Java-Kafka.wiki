---

# عملیات Kafka و سناریوها

## ایجاد Topic

```bash
curl -X POST http://localhost:8085/api/kafka/topics \
-H "Content-Type: application/json" \
-d '{"topicName":"orders","partitions":6,"replicationFactor":1}'
```

## ارسال پیام

```bash
curl -X POST http://localhost:8085/api/kafka/messages \
-H "Content-Type: application/json" \
-d '{"topic":"orders","key":"order-1","message":{"id":1,"status":"NEW"}}'
```

## نکات عملیاتی

- پایش consumer lag و مقیاس افقی مصرف‌کننده‌ها
- استفاده از DLQ برای پیام‌های مشکل‌دار
- هماهنگی Serializer/Deserializer بین تولیدکننده و مصرف‌کننده


