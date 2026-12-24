# ADR-001: Application Architecture

## Status

Accepted.

## Context

TaskFlow requires a maintainable and reusable
three-tier web application architecture.

The project has a limited implementation timeframe.

## Alternatives

- Three-tier layered architecture.
- Clean Architecture.
- Microservices architecture.

## Decision

Use a three-tier architecture consisting of:

1. Presentation tier: Next.js.
2. Application tier: ASP.NET Core.
3. Data tier: SQL Server.

The application tier will contain API, BLL and DAL layers.

Business logic and DTOs will reside in the BLL.

## Rationale

- Satisfies the academic requirements.
- Separates responsibilities.
- Supports independent testing.
- Reduces implementation complexity.

## Consequences

Positive:

- Maintainability and reusable components.
- Clear separation of concerns.

Negative:

- Requires disciplined dependency management.
- Additional mapping and abstraction may be needed.
