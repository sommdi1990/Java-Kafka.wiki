---

# Security and Authentication

Comprehensive view of authentication, authorization, and hardening practices across the platform.

## 1. Gateway Service Responsibilities

- Single entry point for end users; exposes `/api/auth/login`, `/api/auth/register`, `/api/auth/logout`, `/api/auth/validate`.
- Issues JWTs signed with `HS512`; embeds roles (`ADMIN`, `USER`, `OPERATOR`, `VIEWER`) plus tenant and locale claims when available.
- Validates tokens for downstream calls and forwards them in the `Authorization` header to backend services.
- Rate limits auth endpoints by IP/user (default 5 req/min) to mitigate brute-force attacks.

## 2. Token Lifecycle

| Step | Description |
|------|-------------|
| 1. Login | User credentials validated against `gateway_db.users` (BCrypt hashes) |
| 2. Token issuance | JWT signed with `JWT_SECRET`, includes `sub`, `roles`, `exp`, `iat`, `jti` |
| 3. Propagation | Gateway injects `Authorization: Bearer <token>` for downstream REST calls |
| 4. Revocation | Logout or admin action writes `jti` into a deny-list cache (configurable) |
| 5. Rotation | Secrets rotated by updating `JWT_SECRET` and forcing token refresh |

### Sample Configuration

```yaml
security:
jwt:
secret: ${JWT_SECRET:change_me}
expiration-ms: ${JWT_EXPIRATION:86400000}
refresh-expiration-ms: 172800000
cors:
allowed-origins: http://localhost:3000
allowed-methods: GET,POST,PUT,DELETE,OPTIONS
```

## 3. Password & Account Policies

- **Storage**: BCrypt with strength ≥ 12.
- **Lockout**: after 5 failed attempts; reset via admin endpoint or elapsed cooldown.
- **MFA (optional)**: plug additional factor by enabling OTP provider in Gateway config.
- **Audit Trail**: login events persisted in `gateway_db.user_audit`.

## 4. Role Matrix

| Capability | ADMIN | OPERATOR | USER | VIEWER |
|------------|-------|----------|------|--------|
| Manage users/roles | ✅ | ❌ | ❌ | ❌ |
| Trigger workflow executions | ✅ | ✅ | ✅ | ❌ |
| View workflow results | ✅ | ✅ | ✅ | ✅ |
| Manage schedules | ✅ | ✅ | ❌ | ❌ |
| Kafka operations | ✅ | ✅ | ❌ | ❌ |
| Read-only monitoring | ✅ | ✅ | ✅ | ✅ |

## 5. Service-to-Service Security

- Services communicate over the internal Docker network; restrict ingress using compose network policies or Kubernetes NetworkPolicies in production.
- For synchronous REST, propagate the end-user token. For backend automation, use **service tokens** issued via a dedicated client credentials flow (`POST /api/auth/service-token`) using `clientId` / `clientSecret`.
- Support for mTLS/offloading via load balancer is available; terminate TLS at Nginx and forward `X-Forwarded-*` headers.

## 6. Secrets Management

- Development: `.env` + Docker Compose environment variables (never commit secrets).
- Production: store secrets in Vault/KMS/Secrets Manager; inject via environment or mounted files.
- Rotate `JWT_SECRET`, DB passwords, and Kafka credentials regularly; keep previous secret available during cut-over to avoid mass logout.

## 7. Logging & Privacy

- Mask sensitive fields (password, card data) using Spring `LoggingFilter`.
- Use the AOP logging module to tag log entries with `userId`, `roles`, and `requestId` but ensure PII is obfuscated.
- Configure retention per compliance policy; default log retention is 30 days.

## 8. Hardening Checklist

- [ ] Enforce HTTPS end-to-end; configure TLS certificates for Nginx.
- [ ] Enable Content Security Policy (CSP) and strict CORS domains.
- [ ] Set `SECURITY_HEADERS_ENABLED=true` to add HSTS, X-Frame-Options, etc.
- [ ] Enable database encryption-at-rest and rotate credentials quarterly.
- [ ] Run dependency scanning (OWASP Dependency Check, npm audit) in CI.

## 9. Incident Response

1. **Detection**: triggered by alert (anomalous login rate, JWT tampering, etc.).
2. **Containment**: rotate `JWT_SECRET` with minimal TTL, revoke suspicious tokens, block offending IPs.
3. **Eradication**: patch vulnerable services, review audit logs, reset affected accounts.
4. **Recovery**: re-enable normal TTL, inform stakeholders, update postmortem in wiki Changelog.

## 10. References

- [Gateway Service codebase](../gateway-service)
- [Security dashboard](./Monitoring.md)
- [Persian summary](./FA-امنیت-و-احراز-هویت.md)


