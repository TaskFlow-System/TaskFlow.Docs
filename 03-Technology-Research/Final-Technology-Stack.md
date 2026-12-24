# Final Technology Stack

## 1. Objective

Consolidate the technologies selected for TaskFlow
based on project requirements, compatibility,
security, maintainability and implementation effort.

## 2. Selected Technology Stack

| Category | Technologies |
|---|---|
| Frontend | Next.js 16, React, TypeScript |
| Styling | Tailwind CSS, shadcn/ui |
| Frontend Runtime | Node.js 24 LTS |
| UI/UX | Figma |
| API State Management | TanStack Query |
| Backend | ASP.NET Core 11, C# |
| ORM | Entity Framework Core 11 |
| Database | SQL Server 2025 Express |
| Database Approach | Code First |
| Identity | ASP.NET Core Identity |
| Authorization | RBAC and permission-based policies |
| API Documentation | OpenAPI, Scalar |
| Backend Testing | xUnit, Coverlet, WebApplicationFactory |
| Database Testing | Testcontainers |
| Frontend Testing | Vitest, React Testing Library, Playwright |
| Version Control | Git and GitHub |
| Project Management | GitHub Issues and Projects |
| CI/CD | GitHub Actions |
| Containerization | Docker and Docker Compose |
| Staging | Microsoft Azure |
| Production | Amazon Web Services |
| Security | OWASP guidelines, Trivy, Dependabot |
| Monitoring | ILogger, Health Checks, Audit Logs |

## 3. Architectural Decisions

- Three-tier architecture.
- Layered ASP.NET Core backend.
- Separate documentation, backend and frontend repositories.
- RESTful API communication.
- Multi-tenant architecture.
- Tenant-aware RBAC.
- Directory-based horizontal database sharding.
- Full and differential database backups.
- Feature-based development.
- Continuous testing and deployment.

## 4. Technologies Requiring Validation

| Technology | Purpose |
|---|---|
| OpenIddict | OAuth 2.0 and OIDC token management |
| AutoMapper | DTO mapping |
| FluentValidation | Validation |
| Serilog | Structured logging |
| SignalR | Real-time communication |
| Caddy | HTTPS reverse proxy |
| GitHub Container Registry | Image distribution |

Compatibility, licensing and configuration must
be verified before adoption.

Authentication security requirements remain mandatory
regardless of the selected token management library.

## 5. Optional Technologies

- Valkey.
- HybridCache.
- OpenTelemetry.
- Prometheus.
- Grafana.
- TOTP multi-factor authentication.
- Passkeys.
- Recharts.
- dnd-kit.

Optional technologies must not delay mandatory features.

## 6. Version Management

Stable and supported package versions will be used.

Exact versions will be recorded in project files,
dependency lock files and container configurations.

## 7. Conclusion

The selected stack satisfies the primary architectural,
functional and academic requirements of TaskFlow.

Technology adoption will be validated through testing.

Changes to major architectural decisions must be
documented through Architecture Decision Records.
