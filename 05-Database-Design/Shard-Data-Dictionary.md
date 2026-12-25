# Tenant Shard Database Data Dictionary

## General Conventions

Every application entity in a tenant shard
must contain TenantId.

TenantId references the catalog logically.
It is not a physical cross-database foreign key.

TenantMemberId and related membership reference fields
also reference the catalog logically.

All entity references within the shard must
include TenantId where applicable.

Fields marked ? are nullable.

## 1. Teams

| Column | Data Type | Key |
|---|---|---|
| TeamId | uniqueidentifier | PK |
| TenantId | uniqueidentifier | |
| Name | nvarchar(150) | |
| Description | nvarchar(1000)? | |
| CreatedByMemberId | uniqueidentifier | |
| CreatedAtUtc | datetime2(3) | |
| ArchivedAtUtc | datetime2(3)? | |
| RowVersion | rowversion | |

Alternate key: TenantId, TeamId.

## 2. TeamMembers

| Column | Data Type | Key |
|---|---|---|
| TenantId | uniqueidentifier | PK, FK |
| TeamId | uniqueidentifier | PK, FK |
| TenantMemberId | uniqueidentifier | PK |
| TeamRole | tinyint | |
| JoinedAtUtc | datetime2(3) | |
| RemovedAtUtc | datetime2(3)? | |

TeamRole values: Leader, Member.

Composite FK: TenantId, TeamId references Teams.

## 3. ProjectStatuses

| Column | Data Type | Key |
|---|---|---|
| ProjectStatusId | uniqueidentifier | PK |
| TenantId | uniqueidentifier | |
| Code | nvarchar(50) | |
| Name | nvarchar(100) | |
| Color | nvarchar(20) | |
| SortOrder | int | |
| IsCompleted | bit | |

Default statuses:

- Planned
- In Progress
- On Hold
- Completed
- Cancelled

Alternate key: TenantId, ProjectStatusId.

Unique constraint: TenantId, Code.

## 4. Projects

| Column | Data Type | Key |
|---|---|---|
| ProjectId | uniqueidentifier | PK |
| TenantId | uniqueidentifier | |
| TeamId | uniqueidentifier? | FK |
| ProjectStatusId | uniqueidentifier | FK |
| Name | nvarchar(150) | |
| Description | nvarchar(max)? | |
| StartDate | date? | |
| DueDate | date? | |
| CreatedByMemberId | uniqueidentifier | |
| CreatedAtUtc | datetime2(3) | |
| UpdatedAtUtc | datetime2(3)? | |
| ArchivedAtUtc | datetime2(3)? | |
| RowVersion | rowversion | |

Alternate key: TenantId, ProjectId.

TeamId and ProjectStatusId use tenant-aware
foreign keys.

Project progress is calculated from task completion.

## 5. ProjectMembers

| Column | Data Type | Key |
|---|---|---|
| TenantId | uniqueidentifier | PK, FK |
| ProjectId | uniqueidentifier | PK, FK |
| TenantMemberId | uniqueidentifier | PK |
| ProjectRole | tinyint | |
| JoinedAtUtc | datetime2(3) | |
| RemovedAtUtc | datetime2(3)? | |

ProjectRole values: Manager, Member.

Composite FK: TenantId, ProjectId references Projects.

## 6. Boards

| Column | Data Type | Key |
|---|---|---|
| BoardId | uniqueidentifier | PK |
| TenantId | uniqueidentifier | FK |
| ProjectId | uniqueidentifier | FK |
| Name | nvarchar(100) | |
| CreatedAtUtc | datetime2(3) | |

Alternate key: TenantId, BoardId.

Unique constraint: TenantId, ProjectId.

Each project has one board.

## 7. BoardColumns

| Column | Data Type | Key |
|---|---|---|
| BoardColumnId | uniqueidentifier | PK |
| TenantId | uniqueidentifier | FK |
| BoardId | uniqueidentifier | FK |
| Name | nvarchar(100) | |
| SortOrder | int | |
| Color | nvarchar(20)? | |
| IsCompleted | bit | |

Alternate key: TenantId, BoardColumnId.

Default columns:

- To Do
- In Progress
- In Review
- Done

## 8. TaskPriorities

| Column | Data Type | Key |
|---|---|---|
| TaskPriorityId | uniqueidentifier | PK |
| TenantId | uniqueidentifier | |
| Code | nvarchar(50) | |
| Name | nvarchar(100) | |
| Color | nvarchar(20) | |
| SortOrder | int | |

Default priorities:

- Low
- Medium
- High
- Urgent

Alternate key: TenantId, TaskPriorityId.

Unique constraint: TenantId, Code.

## 9. Tasks

| Column | Data Type | Key |
|---|---|---|
| TaskId | uniqueidentifier | PK |
| TenantId | uniqueidentifier | |
| BoardColumnId | uniqueidentifier | FK |
| TaskPriorityId | uniqueidentifier | FK |
| Title | nvarchar(200) | |
| Description | nvarchar(max)? | |
| CreatedByMemberId | uniqueidentifier | |
| StartAtUtc | datetime2(3)? | |
| DueAtUtc | datetime2(3)? | |
| CompletedAtUtc | datetime2(3)? | |
| Position | int | |
| CreatedAtUtc | datetime2(3) | |
| UpdatedAtUtc | datetime2(3)? | |
| ArchivedAtUtc | datetime2(3)? | |
| RowVersion | rowversion | |

Alternate key: TenantId, TaskId.

BoardColumnId and TaskPriorityId use
tenant-aware foreign keys.

The project is determined through
the task's board column and board.

## 10. TaskAssignments

| Column | Data Type | Key |
|---|---|---|
| TenantId | uniqueidentifier | PK, FK |
| TaskId | uniqueidentifier | PK, FK |
| TenantMemberId | uniqueidentifier | PK |
| AssignedByMemberId | uniqueidentifier | |
| AssignedAtUtc | datetime2(3) | |
| UnassignedAtUtc | datetime2(3)? | |

Composite FK: TenantId, TaskId references Tasks.

Only authorized project members may be assigned.

## 11. TaskComments

| Column | Data Type | Key |
|---|---|---|
| TaskCommentId | uniqueidentifier | PK |
| TenantId | uniqueidentifier | FK |
| TaskId | uniqueidentifier | FK |
| AuthorMemberId | uniqueidentifier | |
| Content | nvarchar(4000) | |
| CreatedAtUtc | datetime2(3) | |
| UpdatedAtUtc | datetime2(3)? | |
| DeletedAtUtc | datetime2(3)? | |

Composite FK: TenantId, TaskId references Tasks.

## 12. Notifications

| Column | Data Type | Key |
|---|---|---|
| NotificationId | uniqueidentifier | PK |
| TenantId | uniqueidentifier | |
| RecipientMemberId | uniqueidentifier | |
| Type | nvarchar(100) | |
| Title | nvarchar(200) | |
| Message | nvarchar(1000) | |
| RelatedEntityType | nvarchar(100)? | |
| RelatedEntityId | uniqueidentifier? | |
| CreatedAtUtc | datetime2(3) | |
| ReadAtUtc | datetime2(3)? | |

A null ReadAtUtc indicates an unread notification.

Related entity references must be authorized
before displaying protected resource details.

## 13. ActivityLogs

| Column | Data Type | Key |
|---|---|---|
| ActivityLogId | uniqueidentifier | PK |
| TenantId | uniqueidentifier | |
| ActorUserId | uniqueidentifier? | |
| ActorMemberId | uniqueidentifier? | |
| Action | nvarchar(100) | |
| EntityName | nvarchar(100) | |
| EntityId | uniqueidentifier? | |
| Description | nvarchar(1000)? | |
| OldValuesJson | nvarchar(max)? | |
| NewValuesJson | nvarchar(max)? | |
| CorrelationId | nvarchar(100)? | |
| CreatedAtUtc | datetime2(3) | |

Activity records must be append-only through
normal application operations.

Sensitive values must be excluded from audit records.

## 14. Tenant Shard Business Rules

- Every record must belong to a valid tenant.
- Related entities must belong to the same tenant.
- Every project must have one Kanban board.
- Every board must have workflow columns.
- Every task must belong to a valid board column.
- Task movements must remain within the same project.
- CompletedAtUtc must reflect the column completion state.
- Task assignees must be valid active project members.
- Notifications must only be accessible to authorized recipients.
- Important mutations must generate audit records.
- Archived records must be excluded from normal active views.
