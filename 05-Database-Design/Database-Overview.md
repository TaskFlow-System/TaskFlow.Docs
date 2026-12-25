# TaskFlow Database Overview

## 1. Objective

Design a relational database that supports
project management, multi-tenancy, authorization,
authentication, monitoring and horizontal sharding.

## 2. Database Technology

- SQL Server 2025 Express.
- Entity Framework Core 11.
- Code First development.
- Fluent API entity configurations.

## 3. Database Structure

The initial database infrastructure consists of:

- TaskFlow_Catalog
- TaskFlow_Shard_01
- TaskFlow_Shard_02

## 4. Catalog Database

The catalog database contains centralized data:

- Identity and authentication.
- Tenants.
- Tenant memberships.
- Tenant invitations.
- Tenant roles and permissions.
- Security events.
- Shard definitions and mappings.

## 5. Tenant Shard Databases

Tenant shard databases contain:

- Teams.
- Projects.
- Kanban boards.
- Tasks.
- Task assignments.
- Comments.
- Notifications.
- Activity logs.

Both shards use the same logical schema.

Each tenant is assigned to exactly one active shard.

Multiple tenants may share the same shard.

## 6. Sharding Strategy

```mermaid
flowchart TD
    API[TaskFlow Backend]
    API --> R[Shard Resolver]
    R --> C[(Central Catalog)]
    R --> S1[(Shard 01)]
    R --> S2[(Shard 02)]

    S1 --> A[Tenant A]
    S1 --> B[Tenant B]
    S2 --> D[Tenant C]
    S2 --> E[Tenant D]
```

Directory-based horizontal sharding will use
TenantId as the shard key.

Database connection information will be resolved
using trusted server-side configuration.

## 7. Primary Key Strategy

GUID identifiers will be preferred for
distributed application entities.

Many-to-many junction tables may use
composite primary keys.

Framework-managed entities will follow
the selected authentication model.

## 8. Tenant Isolation

Tenant-owned shard records must include TenantId.

Relationships within shard databases must use
tenant-aware foreign key constraints where applicable.

Global query filters will provide additional
read isolation.

The backend must also validate tenant context
during inserts, updates and deletions.

## 9. Cross-Database References

SQL Server foreign key constraints cannot be
enforced between separate databases.

Shard databases will store logical references
to catalog identifiers where necessary.

These references include TenantId, UserId
and TenantMemberId.

The application must validate referenced
catalog records and membership status.

## 10. Code First Migration Strategy

The backend will use separate DbContext models:

- CatalogDbContext
- TenantDbContext

Catalog migrations will apply to the catalog.

Tenant migrations will apply to every shard.

Both shards must maintain compatible schemas.

## 11. Database Backup Strategy

- Weekly full backups.
- Daily differential backups.
- Protected off-host backup storage.
- Coordinated catalog and shard recovery.
- Restore verification.
- Proposed 30-day retention.

## 12. Design Scope

The initial design contains 25 application-owned
logical tables.

Framework-managed authentication tables will
be included in addition to these entities.

Replicated shard tables must not be counted as
different logical entity types.
