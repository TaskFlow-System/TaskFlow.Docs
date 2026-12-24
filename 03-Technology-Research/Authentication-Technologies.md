# Authentication and Authorization Technology Research

## 1. Objective

Design a secure, reusable and extensible authentication
and authorization foundation for TaskFlow.

## 2. Authentication Technologies

| Technology | Purpose |
|---|---|
| ASP.NET Core Identity | User and account management |
| OpenIddict | Candidate OAuth 2.0 and OIDC implementation |
| JWT | Access token format |
| Refresh tokens | Session renewal |
| PKCE | Authorization code protection |
| ASP.NET Core Data Protection | Protection of sensitive authentication data |
| HttpOnly cookies | Browser session protection |

OpenIddict adoption requires a successful compatibility
and authentication integration test with .NET 11 and EF Core 11.

## 3. Identity Management

ASP.NET Core Identity will provide the foundation for:

- User registration.
- Password hashing.
- Login and logout.
- Email confirmation.
- Password reset.
- Password change.
- Account lockout.
- Security stamps.
- Profile management.

Custom password hashing algorithms will not be implemented.

## 4. OAuth 2.0 and OpenID Connect

OAuth 2.0 provides an authorization framework.

OpenID Connect adds standardized authentication.

The preferred approach is Authorization Code Flow with PKCE.

OpenIddict will be evaluated as the token server within
the ASP.NET Core application.

The application will not implement its own cryptography
or insecure password grant flows.

## 5. Access and Refresh Tokens

Proposed configuration:

- Access token lifetime: 15 minutes.
- Refresh session maximum lifetime: 7 days.
- Refresh token rotation.
- Refresh token reuse detection.
- Server-side session revocation.
- Session expiration.
- Signing and encryption key management.

Token issuance, validation and revocation must use
established libraries.

A refresh token must not be treated as permanently reusable.

Refresh rotation and reuse detection must be verified
through integration tests.

## 6. Browser Security

The preferred browser architecture is a lightweight
Backend-for-Frontend session approach.

Authentication tokens remain on the server where possible.

The browser receives a protected session cookie.

Cookie configuration:

- HttpOnly.
- Secure.
- Appropriate SameSite policy.
- Restricted scope.
- Controlled expiration.

Anti-CSRF protection must be applied to cookie-authenticated
state-changing requests.

Authentication secrets must never be stored in localStorage
or sessionStorage.

The frontend server must not contain application
business logic or direct database access.

## 7. Role-Based Access Control

TaskFlow will support RBAC with permission-based policies.

### Platform-Level Roles

- Platform Administrator.

### Default Tenant-Level Roles

- Tenant Owner.
- Tenant Administrator.
- Project Manager.
- Team Leader.
- Member.
- Viewer.

Tenants may define custom roles and assign permissions.

A user's role in one tenant must not provide access
to another tenant.

## 8. Permission-Based Authorization

Example permissions:

- tenants.manage
- members.invite
- members.remove
- roles.manage
- teams.create
- projects.create
- projects.update
- projects.delete
- tasks.create
- tasks.assign
- tasks.update
- tasks.delete
- comments.create
- audit.read

Permissions will be evaluated using ASP.NET Core
authorization policies and reusable permission services.

Access must be denied by default.

## 9. Resource-Based Authorization

Role and permission checks alone are insufficient.

The system must verify whether a user is authorized
to access a particular project, team or task.

Authorization must consider:

- Account status.
- Session status.
- Tenant status.
- Tenant membership.
- Assigned permissions.
- Resource ownership or membership.

## 10. Multi-Tenant Security

The backend must validate tenant membership before
accessing a tenant shard.

Tenant IDs provided by the frontend must be treated
as untrusted input.

Tenant permissions must be obtained from trusted
server-side data.

Changes to roles, permissions or membership must take
effect without requiring the user to log in again.

## 11. Advanced Authentication Features

| Feature | Status |
|---|---|
| Email verification | Required |
| Password recovery | Required |
| Account lockout | Required |
| Session revocation | Required |
| Login attempt monitoring | Required |
| Rate limiting | Required |
| Refresh token rotation | Required |
| TOTP multi-factor authentication | Optional |
| Passkeys / WebAuthn | Deferred |
| Social login | Deferred |
| Single Sign-On | Deferred |

## 12. Security Monitoring

The application must record relevant events:

- Successful login.
- Failed login.
- Account lockout.
- Password change.
- Password reset.
- Session revocation.
- Suspicious refresh token reuse.
- Role and permission changes.

Security logs must not include passwords, tokens,
verification codes or sensitive credentials.

## 13. Reusable Architecture

Authentication-related code will be organized by
responsibility, including:

- Authentication services.
- Authorization services.
- Token services.
- Session management.
- Permission handlers.
- Authentication DTOs.
- Configuration and options.
- Security auditing.

The API layer handles HTTP and authentication configuration.

The BLL layer handles application rules and access decisions.

The DAL layer handles identity persistence and database access.

Framework-managed identity and token tables must be
included in the final database design without unnecessary
duplication.

## 14. Testing Requirements

- Valid and invalid login.
- Account lockout.
- Email verification.
- Expired access token.
- Refresh token rotation and reuse.
- Revoked session rejection.
- Unauthorized permission rejection.
- Cross-tenant access rejection.
- Privilege escalation prevention.
- CSRF protection.

## 15. References

- https://learn.microsoft.com/en-us/aspnet/core/security/authentication/identity
- https://learn.microsoft.com/en-us/aspnet/core/security/authentication/configure-jwt-bearer-authentication
- https://documentation.openiddict.com/
- https://documentation.openiddict.com/configuration/token-storage
- https://learn.microsoft.com/en-us/aspnet/core/security/authorization/policies
- https://learn.microsoft.com/en-us/aspnet/core/security/authorization/resource-based
- https://www.rfc-editor.org/rfc/rfc9700
- https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html
- https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
