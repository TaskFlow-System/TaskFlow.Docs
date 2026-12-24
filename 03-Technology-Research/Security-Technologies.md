# Security Technology Research

## 1. Objective

Protect TaskFlow against unauthorized access, data
leakage, malicious requests and security vulnerabilities.

Security must be integrated throughout development.

## 2. Security Standards and Technologies

| Technology | Purpose |
|---|---|
| OWASP Top 10 | Application security guidance |
| HTTPS and TLS | Encrypted communication |
| ASP.NET Core Security Middleware | Request protection |
| Rate Limiting | Abuse prevention |
| CORS | Cross-origin request control |
| CSRF Protection | Cookie-based request protection |
| Dependabot | Dependency vulnerability alerts |
| Trivy | Container and dependency security scanning |
| OWASP ZAP | Candidate web security testing tool |

## 3. Authentication Security

- Secure password hashing through ASP.NET Core Identity.
- Email verification.
- Account lockout.
- Secure session management.
- Token expiration and revocation.
- Refresh token rotation.
- Protection against brute-force attacks.

## 4. Authorization Security

- Deny access by default.
- Role-based access control.
- Permission-based policies.
- Resource-based authorization.
- Least-privilege access.
- Tenant membership verification.
- Privilege escalation prevention.

Frontend restrictions are not a replacement
for backend authorization.

## 5. Multi-Tenant Security

Every protected tenant operation must verify:

- User identity.
- Account and session status.
- Tenant membership.
- Tenant permissions.
- Resource ownership or access.
- Correct shard routing.

Tenant identifiers received from clients
must never be trusted without validation.

## 6. Input Validation

The backend must validate all incoming data.

Protection must include:

- SQL injection prevention.
- Cross-site scripting prevention.
- Request size restrictions.
- Safe file handling if attachments are introduced.
- Rejection of invalid or malicious input.

EF Core parameterized queries will be preferred.

## 7. Network Security

- HTTPS for public communication.
- Restricted CORS policies where required.
- Private database connectivity.
- Firewall rules.
- Restricted administrative endpoints.
- Secure proxy configuration.

SQL Server must not be publicly accessible.

CORS must not be treated as an authorization mechanism.

## 8. Secrets Management

Secrets must not be stored in source control.

Examples:

- Database credentials.
- Signing and encryption keys.
- Email credentials.
- Cloud deployment credentials.

Separate secrets must be used for development,
staging and production.

## 9. Dependency and Container Security

Dependabot will monitor dependency vulnerabilities.

Trivy will scan container images and relevant
application dependencies.

Unresolved critical vulnerabilities must block
production deployment unless a documented and
approved exception exists.

## 10. Security Testing

Security tests will verify:

- Unauthorized endpoint rejection.
- Cross-tenant data access prevention.
- Privilege escalation prevention.
- Expired and revoked session rejection.
- Input validation.
- Request rate limiting.
- CSRF protection.
- Sensitive data exposure prevention.

## 11. References

- https://owasp.org/Top10/
- https://cheatsheetseries.owasp.org/
- https://learn.microsoft.com/en-us/aspnet/core/security/
- https://learn.microsoft.com/en-us/aspnet/core/performance/rate-limit
- https://docs.github.com/en/code-security/concepts/supply-chain-security/dependabot-alerts
- https://trivy.dev/
