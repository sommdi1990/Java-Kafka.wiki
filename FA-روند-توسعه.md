---

# روند توسعه

## ابزارهای لازم

- Docker و Docker Compose
- Java 21 + Maven 3.8
- Node.js 18 (و ابزارهای فرانت‌اند)
- در صورت ساخت Native Image، نصب GraalVM الزامی است.

## راه‌اندازی محلی

```bash
git clone <repo>
cd Java-Kafka
docker-compose up -d mysql kafka zookeeper kafka-ui
cd shared-lib && mvn clean install && cd -

# اجرای سرویس‌ها در ترمینال‌های جدا
for service in spring-boot-admin cbi-service schedule-service workflow-service gateway-service kafka-manager; do
(cd $service && mvn spring-boot:run)
done

cd ui-frontend && npm install && npm run dev
```

- از `.env.local` برای override مقادیر بدون commit استفاده کنید.
- پورت‌های دیباگ 5000-5005 از قبل در Compose تنظیم شده‌اند.

## استراتژی شاخه و کامیت

| شاخه | توضیح |
|------|-------|
| `main` | نسخه پایدار |
| `feature/<id>-desc` | توسعه قابلیت جدید |

- الگوی کامیت: Conventional Commits (`feat:`, `fix:`, `docs:` و …)
- قبل از push، دستورات زیر را اجرا کنید:

```bash
mvn -pl shared-lib,spring-boot-admin,... clean verify
npm run lint --prefix ui-frontend
```

## پوشش تست

- `mvn test` برای سرویس‌ها (اجباری)
- `mvn verify -Pintegration` به‌همراه Testcontainers
- `npm run test` و `npm run lint` برای فرانت‌اند

## پروفایل‌ها و تنظیمات

```bash
mvn spring-boot:run -Dspring-boot.run.profiles=dev
```

- پروفایل‌های رایج: `dev`, `docker`, `prod`
- متغیرها از طریق `docker-compose.yml` نگاشت می‌شوند؛ اسرار را در `.env` منتشر نکنید.

## چک‌لیست Pull Request

- [ ] لینک به Issue/تیکت
- [ ] تست‌ها اضافه/به‌روزرسانی
- [ ] مستندات README/Wiki به‌روزرسانی
- [ ] خروجی `docker-compose up --build` موفق
- [ ] اسکرین‌شات یا نمونه curl برای تغییرات UI/API

## فرایند انتشار

1. افزایش نسخه Maven/Frontend
2. بروزرسانی `Changelog.md`
3. `docker-compose build`
4. `git tag vX.Y.Z && git push --tags`
5. استقرار با `docker-compose --env-file .env.production up -d` یا مانیفست K8s

## ساخت Native Image

```bash
cd gateway-service
mvn -Pnative native:compile
```

## نکات عیب‌یابی

- پورت اشغال شده → `netstat -ano | findstr :8080`
- مشکلات Maven → حذف پوشه وابستگی در `~/.m2`
- ناسازگاری Node → حذف `node_modules` و نصب مجدد

برای جزییات بیشتر به [صفحه دیباگ](./FA-دیباگ-لاگ-و-عیب‌یابی.md) مراجعه کنید.


