---

# امنیت و احراز هویت

## Gateway Service

- نقطه ورود و صدور/اعتبارسنجی JWT
- مسیرها: `/api/auth/login`, `/api/auth/register`, `/api/auth/logout`, `/api/auth/validate`

## پیکربندی

```yaml
JWT_SECRET: مقدار_ایمن
JWT_EXPIRATION: 86400000
```

## توصیه‌ها

- چرخش امن کلیدها، استفاده از HTTPS، محدودسازی دسترسی‌های شبکه داخلی


