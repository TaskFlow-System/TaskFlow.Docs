# Database Constraints and Indexes

## 1. Objective

Maintain data integrity, prevent invalid relationships
and improve database query performance.

## 2. Primary Key Constraints

- GUID primary keys for application entities.
- Composite primary keys for junction entities.
- Framework-managed keys for Identity entities.

## 3. Unique Constraints

| Entity | Unique Columns |
|---|---|
| Tenants | Slug |
| Shards | Name |
| Shards | ConnectionKey |
| TenantMembers | TenantId, UserId |
| TenantRoles | TenantId, NormalizedName |
| Permissions | Name |
| TenantInvitations | TokenHash |
| Boards | TenantId, ProjectId |
| ProjectStatuses | TenantId, Code |
| TaskPriorities | TenantId, Code |

TenantShardMappings uses TenantId as its
primary key to prevent multiple current mappings.

A filtered unique index should prevent duplicate
pending invitations for the same tenant and email.

Expired invitations must be resolved before
creating a replacement invitation.

## 4. Alternate Keys

Tenant-aware alternate keys will be configured for:

- TenantMembers: TenantId, TenantMemberId.
- TenantRoles: TenantId, TenantRoleId.
- Teams: TenantId, TeamId.
- Projects: TenantId, ProjectId.
- ProjectStatuses: TenantId, ProjectStatusId.
- Boards: TenantId, BoardId.
- BoardColumns: TenantId, BoardColumnId.
- Tasks: TenantId, TaskId.
- TaskPriorities: TenantId, TaskPriorityId.

These keys support composite foreign keys.

## 5. Foreign Key Constraints

Foreign keys will enforce relationships
within each individual database.

Tenant-specific foreign keys must include TenantId
where applicable.

Cross-database identifiers are not physical
foreign keys and require application validation.

## 6. Check Constraints

Proposed database checks:

- Status and enum values must be valid.
- SortOrder must not be negative.
- Task Position must not be negative.
- Project due date must not precede its start date.
- Task due date must not precede its start date.
- Invitation expiration must follow creation.
- Session expiration must follow creation.

## 7. Catalog Indexes

| Entity | Indexed Columns |
|---|---|
| TenantMembers | UserId, Status, TenantId |
| TenantShardMappings | ShardId |
| TenantInvitations | TenantId, Status, ExpiresAtUtc |
| UserSessions | UserId, RevokedAtUtc, ExpiresAtUtc |
| SecurityEvents | UserId, CreatedAtUtc |
| SecurityEvents | TenantId, CreatedAtUtc |

## 8. Tenant Shard Indexes

| Entity | Indexed Columns |
|---|---|
| TeamMembers | TenantId, TenantMemberId |
| ProjectMembers | TenantId, TenantMemberId |
| Projects | TenantId, ProjectStatusId |
| BoardColumns | TenantId, BoardId, SortOrder |
| Tasks | TenantId, BoardColumnId, ArchivedAtUtc, Position |
| Tasks | TenantId, DueAtUtc |
| TaskAssignments | TenantId, TenantMemberId |
| TaskComments | TenantId, TaskId, CreatedAtUtc |
| Notifications | TenantId, RecipientMemberId, ReadAtUtc, CreatedAtUtc |
| ActivityLogs | TenantId, CreatedAtUtc |

Indexes will be reviewed against actual queries
and performance test results.

Indexes already provided by primary keys,
alternate keys or EF Core conventions must
not be unnecessarily duplicated.

## 9. Optimistic Concurrency

RowVersion will be used for concurrently
editable entities:

- Tenants.
- Teams.
- Projects.
- Tasks.

Conflicting changes must produce an appropriate
application response, such as HTTP 409 Conflict.

## 10. Application-Level Business Rules

The BLL will enforce rules involving
multiple entities or databases:

- Prevent removal of the last tenant owner.
- Prevent invalid tenant membership assignments.
- Prevent unauthorized project access.
- Prevent cross-project task movements.
- Prevent assignment to unauthorized members.
- Ensure completed tasks have completion timestamps.
- Ensure active tenants have valid shard mappings.
- Ensure invitations are accepted only once.
- Prevent unauthorized audit record modification.

## 11. Transactions

Related changes within a database should be
committed through a single transaction.

Examples:

- Creating a project and its default board.
- Assigning a task and recording its activity log.
- Accepting an invitation and granting membership.

Cross-database workflows require explicit
failure handling and recovery.

Tenant provisioning must remain incomplete
until the required catalog and shard data exist.

## 12. References

- https://learn.microsoft.com/en-us/ef/core/modeling/indexes
- https://learn.microsoft.com/en-us/ef/core/modeling/relationships/
- https://learn.microsoft.com/en-us/ef/core/saving/concurrency
- https://learn.microsoft.com/en-us/ef/core/saving/transactions
