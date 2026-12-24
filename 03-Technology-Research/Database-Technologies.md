# Database Technology Research

## 1. Objective

Select a relational database solution that supports
data integrity, multi-tenancy, sharding, backup and recovery.

Research date: December 24, 2026.

## 2. Selected Technologies

| Technology | Purpose |
|---|---|
| SQL Server 2025 Express | Relational database management |
| EF Core 11 | Object-relational mapping |
| EF Core Code First | Schema development |
| SQL Server Management Studio | Database administration |
| T-SQL | Database administration and queries |
| Docker | Containerized database environments |

## 3. SQL Server Selection

SQL Server was selected because of:

- Compatibility with EF Core.
- Relational data integrity.
- Transaction management.
- Indexing capabilities.
- Backup and restore functionality.
- Existing development experience.

SQL Server 2025 Express is a free edition suitable
for small production applications.

Its maximum relational database size is 50 GB per database.

CPU and memory restrictions must also be considered.

SQL Server Developer editions are restricted to
non-production environments.

## 4. Code First Approach

The database will be created from C# entities and
EF Core Fluent API configurations.

Development workflow:

1. Identify database entities.
2. Design and approve the ER diagram.
3. Implement C# entity classes.
4. Configure relationships and constraints.
5. Generate EF Core migrations.
6. Review migration changes.
7. Apply migrations to the development databases.
8. Test database behavior.
9. Commit migration files.

The final schema must remain consistent with
the approved database design.

Database First scaffolding will not be used.

## 5. Multi-Tenant Database Strategy

TaskFlow will use a hybrid multi-tenant sharding approach.

The database infrastructure will initially contain:

- TaskFlow_Catalog
- TaskFlow_Shard_01
- TaskFlow_Shard_02

### Central Catalog Database

Responsible for centralized data such as:

- User accounts.
- Tenants and memberships.
- Tenant invitations.
- Shard definitions and tenant-to-shard mappings.
- Central identity and security information.

### Shard Databases

Responsible for tenant-specific application data such as:

- Teams.
- Projects.
- Project members.
- Tasks.
- Kanban boards.
- Comments.
- Notifications.
- Tenant activity logs.

Both shards will use the same logical tenant schema.

The final placement of entities will be confirmed
during database design.

## 6. Sharding Strategy

TaskFlow will use directory-based horizontal sharding.

TenantId will be the shard key.

The backend will:

1. Authenticate the user.
2. Validate tenant membership and permissions.
3. Resolve the tenant's shard from the catalog.
4. Establish the appropriate database context.
5. Execute tenant-scoped database operations.

Multiple tenants may share a shard.

Every tenant-owned query and write must enforce
tenant isolation.

Global query filters are an additional protection,
not a replacement for authorization.

Foreign key constraints cannot span separate databases.
Cross-database references require application-level validation.

## 7. Data Integrity and Performance

The following mechanisms will be used:

- Primary and foreign keys.
- Unique constraints.
- Check constraints.
- Tenant-aware indexes.
- Composite relationships where appropriate.
- Database transactions.
- Optimistic concurrency.
- Pagination.
- Efficient EF Core queries.

Transactions will normally remain within a single database.
Cross-database operations require explicit failure handling.

## 8. Backup and Recovery Strategy

All catalog and shard databases must be backed up.

Proposed backup policy:

| Backup | Frequency |
|---|---|
| Full backup | Weekly |
| Differential backup | Daily |
| Restore verification | Regularly |
| Retention | 30 days |

Proposed recovery targets:

- Recovery Point Objective: 24 hours.
- Recovery Time Objective: 2 hours.

These targets must be validated through recovery testing.

SQL Server Express does not include SQL Server Agent.

Backups will therefore use an external scheduler,
such as Windows Task Scheduler or Linux cron,
depending on the deployment environment.

Backup files must be protected and stored separately
from the primary database storage.

Recovery procedures must coordinate the catalog
and shard databases to maintain consistency.

## 9. Database Security

- Use least-privilege database accounts.
- Protect connection strings.
- Encrypt database connections.
- Restrict direct database network access.
- Audit important application activities.
- Prevent cross-tenant data access.
- Never store plaintext passwords.

## 10. Database Alternatives

PostgreSQL was considered because it is an open-source
relational database with good EF Core provider support.

SQL Server was selected because of existing experience,
Microsoft ecosystem integration and native backup capabilities.

SQLite was not selected as the production database
because TaskFlow requires a server-based multi-tenant solution.

## 11. Deployment Considerations

Azure staging and AWS production must use independently
configured database environments.

SQL Server Express avoids a paid database engine license,
but cloud compute, storage and networking may incur charges.

The exact hosting services will be selected during
cloud infrastructure and cost research.

## 12. Official References

- https://www.microsoft.com/en-us/sql-server/sql-server-downloads
- https://learn.microsoft.com/en-us/sql/sql-server/what-s-new-in-sql-server-2025
- https://learn.microsoft.com/en-us/ef/core/providers/sql-server/
- https://learn.microsoft.com/en-us/ef/core/miscellaneous/multitenancy
- https://learn.microsoft.com/en-us/azure/architecture/patterns/sharding
- https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/backup-overview-sql-server
- https://learn.microsoft.com/en-us/troubleshoot/sql/admin/schedule-automate-backup-database
