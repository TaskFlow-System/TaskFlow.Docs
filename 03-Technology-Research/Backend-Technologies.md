# Backend Technology Research

## 1. Objective

Select backend technologies that support a secure, scalable
and maintainable multi-tenant application.

Research date: December 24, 2026.

## 2. Selected Technologies

| Technology | Purpose | Status |
|---|---|---|
| .NET 11 | Development platform | Selected |
| ASP.NET Core 11 | REST API framework | Mandatory |
| C# | Backend programming language | Selected |
| EF Core 11 | Object-relational mapping | Mandatory |
| ASP.NET Core Identity | User identity management | Selected |
| Dependency Injection | Dependency management | Selected |
| LINQ | Data querying | Selected |
| OpenAPI | API documentation | Selected |
| Scalar | Interactive API exploration | Selected |
| Problem Details | Standard HTTP error responses | Selected |

## 3. Architecture

TaskFlow will follow a three-tier architecture.

The backend application tier will be organized into:

- TaskFlow.API
- TaskFlow.BLL
- TaskFlow.DAL

### API Layer

Responsible for:

- Controllers and HTTP endpoints.
- Authentication and authorization enforcement.
- Middleware.
- HTTP responses.
- Dependency injection configuration.
- OpenAPI documentation.

### Business Logic Layer

Responsible for:

- Business rules.
- Service interfaces and implementations.
- DTOs.
- Business validation.
- Permission checks.
- Object mapping.
- Business operation results.

### Data Access Layer

Responsible for:

- Database entities.
- DbContext classes.
- Repository interfaces and implementations.
- Entity configurations.
- EF Core migrations.
- Database access.
- Tenant-aware database routing.

Business logic must not be implemented inside repositories
or controllers.

## 4. REST API

The backend will expose RESTful endpoints using:

- GET
- POST
- PUT
- PATCH
- DELETE

The API will use appropriate HTTP status codes,
structured responses, pagination and consistent error handling.

API versioning will be evaluated before implementation.

## 5. Authentication and Authorization

ASP.NET Core Identity will provide the foundation
for user account management.

TaskFlow will additionally implement:

- Secure authentication.
- Access and refresh token management.
- Tenant membership verification.
- Role-based access control.
- Permission-based authorization.
- Account protection.
- Security event monitoring.

Detailed authentication decisions will be documented separately.

## 6. Entity Framework Core

EF Core 11 will be used with the Code First approach.

Database entities and configurations will define the schema.

Migration files will be maintained in source control
and applied through controlled deployment processes.

## 7. Object Mapping and Validation

AutoMapper and FluentValidation will be evaluated for
DTO mapping and application validation.

AutoMapper requires a licensing review before adoption.

If its licensing terms are unsuitable, manual mapping
will be used instead.

Client-side validation does not replace backend validation.

## 8. Candidate Technologies

| Technology | Purpose |
|---|---|
| AutoMapper | DTO mapping |
| FluentValidation | Request and business validation |
| Serilog | Structured logging |
| SignalR | Real-time notifications |
| BackgroundService | Background processing |
| Asp.Versioning | API versioning |

Technologies will be selected according to compatibility,
licensing, security and implementation effort.

## 9. Alternatives Considered

Node.js and Spring Boot can support REST APIs.

ASP.NET Core was selected because it satisfies the
project requirements, integrates with EF Core and provides
a strong foundation for layered application development.

A modular layered application was selected instead of
microservices to reduce implementation and deployment complexity.

## 10. Official References

- https://dotnet.microsoft.com/en-us/platform/support/policy
- https://learn.microsoft.com/en-us/aspnet/core/web-api/
- https://learn.microsoft.com/en-us/ef/core/what-is-new/
- https://learn.microsoft.com/en-us/ef/core/managing-schemas/migrations/
- https://scalar.com/docs-for/dotnet
- https://docs.automapper.io/en/latest/License-configuration.html
