# TaskFlow — Backend Structure

TaskFlow uses three-tier architecture with
Presentation, Business and Data tiers.

The backend separates API, business logic and
data access into separate projects.

## TaskFlow.API

- Controllers
- Middleware
- Filters
- Extensions
- Configuration

Responsibilities:
Handle HTTP requests, authentication middleware,
dependency injection and API responses.

## TaskFlow.BLL

- Authentication
- Authorization
- Interfaces
- Services
- DTOs
- Mapping
- Validators
- ResponseResults
- Exceptions

Responsibilities:
Implement business rules, validation,
authorization policies and application workflows.

## TaskFlow.DAL

- Entities
- Data
- Configurations
- Repositories
- Migrations
- Seeding
- MultiTenancy
- Sharding

Responsibilities:
Handle EF Core, database persistence,
tenant database resolution and data access.

## Testing Projects

- TaskFlow.UnitTests
- TaskFlow.IntegrationTests

## Design Principles

- SOLID principles.
- Dependency injection.
- Separation of concerns.
- Reusable components.
- Asynchronous operations.
- Centralized error handling.
- Feature-based development.