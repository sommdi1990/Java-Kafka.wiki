---

# Security and Authentication

Overview of authentication and authorization flows across services.

## Gateway Service

- Entry point for clients; issues and validates JWTs
- Endpoints: `/api/auth/login`, `/api/auth/register`, `/api/auth/logout`, `/api/auth/validate`
- JWT contains roles: `ADMIN`, `USER`, `OPERATOR`, `VIEWER`

## Configuration

```yaml
JWT_SECRET: change_me
JWT_EXPIRATION: 86400000
SPRING_SECURITY_ALLOWED_ORIGINS: http://localhost:3000
```

## Passwords

- Stored as BCrypt hashes
- Lockout via `failed_login_attempts` and `is_locked`

## Service-to-Service Calls

- Prefer mTLS or internal network allow-lists
- For synchronous REST, forward `Authorization: Bearer <token>`

## Best Practices

- Rotate `JWT_SECRET` safely, use KMS/Secrets Manager in production
- Use HTTPS and secure cookies when applicable
- Validate input, sanitize logs, avoid sensitive data in logs


