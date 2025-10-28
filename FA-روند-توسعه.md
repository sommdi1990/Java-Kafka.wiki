---

# روند توسعه

## پیش‌نیازها

- Docker, Docker Compose
- Java 21, Maven 3.8+
- Node.js 18+

## راه‌اندازی محلی

```bash
docker-compose up -d mysql kafka zookeeper
cd shared-lib && mvn clean install && cd -
cd spring-boot-admin && mvn spring-boot:run
# سایر سرویس‌ها مشابه
cd ui-frontend && npm install && npm run dev
```

## تست و انتشار

- اجرای تست‌ها: `mvn test`
- ساخت ایمیج‌ها: `docker-compose build`


