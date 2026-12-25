# TaskFlow Database Relationships

## 1. Catalog Relationships

| Parent Entity | Child Entity | Cardinality |
|---|---|---|
| AspNetUsers | Tenants | One-to-Many |
| Tenants | TenantSettings | One-to-Zero-or-One |
| Tenants | TenantShardMappings | One-to-Zero-or-One |
| Shards | TenantShardMappings | One-to-Many |
| Tenants | TenantMembers | One-to-Many |
| AspNetUsers | TenantMembers | One-to-Many |
| Tenants | TenantInvitations | One-to-Many |
| TenantMembers | TenantInvitations | One-to-Many |
| TenantRoles | TenantInvitations | One-to-Many |
| Tenants | TenantRoles | One-to-Many |
| TenantRoles | TenantRolePermissions | One-to-Many |
| Permissions | TenantRolePermissions | One-to-Many |
| TenantMembers | TenantMemberRoles | One-to-Many |
| TenantRoles | TenantMemberRoles | One-to-Many |
| AspNetUsers | UserSessions | One-to-Many |
| AspNetUsers | SecurityEvents | Optional One-to-Many |
| Tenants | SecurityEvents | Optional One-to-Many |

An active tenant must have exactly one settings record
and exactly one shard mapping.

These records may temporarily be absent
during tenant provisioning.

## 2. Tenant Shard Relationships

| Parent Entity | Child Entity | Cardinality |
|---|---|---|
| Teams | TeamMembers | One-to-Many |
| Teams | Projects | Optional One-to-Many |
| ProjectStatuses | Projects | One-to-Many |
| Projects | ProjectMembers | One-to-Many |
| Projects | Boards | One-to-Zero-or-One |
| Boards | BoardColumns | One-to-Many |
| BoardColumns | Tasks | One-to-Many |
| TaskPriorities | Tasks | One-to-Many |
| Tasks | TaskAssignments | One-to-Many |
| Tasks | TaskComments | One-to-Many |

A project must have exactly one board after creation.

A board must contain at least one workflow column.

Notifications and ActivityLogs contain logical
references to users and application resources.

## 3. Many-to-Many Relationships

| Entity A | Junction Table | Entity B |
|---|---|---|
| AspNetUsers | TenantMembers | Tenants |
| TenantMembers | TenantMemberRoles | TenantRoles |
| TenantRoles | TenantRolePermissions | Permissions |
| TenantMembers | TeamMembers | Teams |
| TenantMembers | ProjectMembers | Projects |
| TenantMembers | TaskAssignments | Tasks |
| AspNetUsers | AspNetUserRoles | AspNetRoles |

Tenant membership references inside shard
databases are logical cross-database references.

## 4. Cross-Database References

The following identifiers may reference
entities located in the central catalog:

- TenantId.
- TenantMemberId.
- UserId.
- CreatedByMemberId.
- AssignedByMemberId.
- AuthorMemberId.
- RecipientMemberId.
- ActorMemberId.
- ActorUserId.

These references are validated by the application.

They must not be configured as physical
cross-database foreign key constraints.

## 5. Tenant-Aware Relationships

Relationships within tenant databases must
prevent cross-tenant entity associations.

Example:

Parents use an alternate key:

TenantId, ProjectId.

Dependent entities reference the same pair:

TenantId, ProjectId.

The same pattern applies to teams, boards,
board columns, tasks and lookup entities.

## 6. Delete Behavior

Restrictive delete behavior will be preferred
for application-owned relationships.

Historical entities such as tenants, projects,
tasks and memberships will generally be archived
or deactivated instead of permanently deleted.

Framework-managed Identity relationships will
follow the framework's supported configuration.

Audit records must remain available according
to the approved retention policy.

## 7. References

- https://learn.microsoft.com/en-us/ef/core/modeling/relationships/
- https://learn.microsoft.com/en-us/ef/core/modeling/relationships/foreign-and-principal-keys
