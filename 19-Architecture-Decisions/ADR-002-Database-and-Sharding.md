# ADR-002: Database and Sharding Strategy

## Status

Accepted.

## Context

TaskFlow requires relational data integrity,
Code First development, multi-tenancy,
sharding and database backups.

## Alternatives

- SQL Server.
- PostgreSQL.
- A single shared database.
- A separate database for every tenant.

## Decision

Use SQL Server 2025 Express with EF Core Code First.

Implement directory-based horizontal sharding
using TenantId as the shard key.

Maintain a central catalog and at least two
tenant shard databases.

## Rationale

- Integration with EF Core.
- Existing development experience.
- Native backup and recovery functionality.
- Controlled tenant data isolation.
- Supports horizontal partitioning.

## Consequences

Positive:

- Improved tenant data organization.
- Ability to distribute tenants across databases.

Negative:

- More complex routing and migrations.
- Cross-database consistency challenges.
- Coordinated backup and recovery requirements.

Initial shards may share one physical server.
Physical high availability is outside the initial scope.
