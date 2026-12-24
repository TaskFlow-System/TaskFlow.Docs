# TaskFlow System Architecture

## 1. Architecture Overview

TaskFlow is a multi-tenant web application designed
using a three-tier logical architecture.

The architecture separates presentation,
application logic and data persistence.

## 2. System Context Diagram

```mermaid
flowchart LR
    PA[Platform Administrator] --> TF[TaskFlow]
    TA[Tenant Administrator] --> TF
    PM[Project Manager] --> TF
    TM[Team Member] --> TF
    TF --> EMAIL[Email Delivery Service]
```

## 3. Three-Tier Architecture Diagram

```mermaid
flowchart TD
    U[Users]

    subgraph Presentation Tier
        FE[Next.js Frontend]
    end

    subgraph Application Tier
        API[TaskFlow.API]
        BLL[TaskFlow.BLL]
        DAL[TaskFlow.DAL]

        API --> BLL
        BLL --> DAL
    end

    subgraph Data Tier
        C[(Catalog Database)]
        S1[(Shard 01)]
        S2[(Shard 02)]
    end

    U --> FE
    FE --> API
    DAL --> C
    DAL --> S1
    DAL --> S2
```

## 4. Presentation Tier

Technology: Next.js, React and TypeScript.

Responsibilities:

- User interfaces.
- Navigation.
- Forms and validation feedback.
- API communication.
- Client-side state management.
- Responsive design.
- Presentation of authorized features.

The frontend must not access databases directly
or contain application business rules.

## 5. Application Tier

Technology: ASP.NET Core 11.

The application tier contains three layers.

### TaskFlow.API

- Controllers.
- HTTP request and response handling.
- Middleware.
- Authentication configuration.
- Authorization enforcement.
- Dependency injection configuration.
- OpenAPI documentation.

### TaskFlow.BLL

- Business rules.
- Service interfaces.
- Service implementations.
- DTOs.
- Mapping.
- Business validation.
- Permission evaluation.
- Application operation results.

### TaskFlow.DAL

- Database entities.
- DbContext classes.
- EF Core configurations.
- Repository interfaces.
- Repository implementations.
- Migrations.
- Tenant-aware database routing.

## 6. Data Tier

Technology: SQL Server 2025 Express.

The data tier consists of:

- Central catalog database.
- Tenant shard 01.
- Tenant shard 02.

The central catalog manages identity, tenants,
memberships and shard mappings.

Tenant shards manage business entities.

## 7. Layer Communication

The main application request path is:

Frontend -> API -> BLL -> DAL -> Database.

Responses travel in the opposite direction.

The API composition root may reference DAL
for dependency injection registration.

Controllers must not directly execute
database business operations.

## 8. Application Modules

- Authentication.
- Authorization and RBAC.
- Tenant management.
- User management.
- Team management.
- Project management.
- Task management.
- Kanban boards.
- Comments.
- Notifications.
- Dashboards.
- Audit logging.
- Platform administration.

## 9. Architectural Constraints

- Business rules belong in the BLL.
- Database access belongs in the DAL.
- Database entities must not be exposed directly
  as public API contracts.
- Tenant isolation must be enforced server-side.
- Components must be reusable and testable.
- Modules must be developed feature by feature.

## 10. References

- https://c4model.com/
- https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/n-tier
```
