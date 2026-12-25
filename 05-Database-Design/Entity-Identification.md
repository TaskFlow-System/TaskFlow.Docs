# Database Entity Identification

## 1. Catalog Application Entities

| Entity | Purpose |
|---|---|
| Tenants | Stores registered organizations |
| TenantSettings | Stores tenant configuration |
| Shards | Stores database shard definitions |
| TenantShardMappings | Maps tenants to active shards |
| TenantMembers | Links users to tenants |
| TenantInvitations | Manages tenant invitations |
| TenantRoles | Stores tenant-specific roles |
| Permissions | Defines application permissions |
| TenantRolePermissions | Assigns permissions to tenant roles |
| TenantMemberRoles | Assigns roles to tenant members |
| UserSessions | Tracks and revokes user sessions |
| SecurityEvents | Records security-related activities |

Total: 12 application entities.

## 2. Tenant Shard Entities

| Entity | Purpose |
|---|---|
| Teams | Stores organization teams |
| TeamMembers | Links tenant members to teams |
| Projects | Stores organization projects |
| ProjectMembers | Links tenant members to projects |
| ProjectStatuses | Defines project statuses |
| Boards | Stores project Kanban boards |
| BoardColumns | Defines Kanban workflow stages |
| Tasks | Stores project tasks |
| TaskAssignments | Links tasks to assigned members |
| TaskPriorities | Defines task priorities |
| TaskComments | Stores task discussions |
| Notifications | Stores user notifications |
| ActivityLogs | Records business activities |

Total: 13 application entities.

## 3. ASP.NET Core Identity Entities

The catalog database will include the standard
ASP.NET Core Identity entities.

| Entity | Purpose |
|---|---|
| AspNetUsers | User accounts |
| AspNetRoles | Global platform roles |
| AspNetUserRoles | User-to-platform-role relationships |
| AspNetUserClaims | User claims |
| AspNetRoleClaims | Platform role claims |
| AspNetUserLogins | External login associations |
| AspNetUserTokens | Identity-managed tokens |

The final framework schema depends on
Identity configuration and schema version.

Platform roles are separate from tenant roles.

## 4. Candidate OpenIddict Entities

If OpenIddict passes technical validation,
its framework-managed entities may include:

- OpenIddictApplications.
- OpenIddictAuthorizations.
- OpenIddictScopes.
- OpenIddictTokens.

Custom refresh token storage must not duplicate
framework-managed token persistence.

## 5. Entity Count

| Category | Logical Tables |
|---|---:|
| Catalog application entities | 12 |
| Tenant shard entities | 13 |
| Standard Identity entities | 7 |
| Baseline logical total | 32 |

OpenIddict may introduce four additional
framework-managed tables.

Migration metadata and replicated shard copies
are excluded from the logical entity count.

## 6. Deferred Entities

The following entities may be introduced later
if additional features are approved:

- Milestones.
- Labels.
- TaskLabels.
- TaskAttachments.
- TaskDependencies.
- TaskChecklists.

These entities are not required for the
initial functional release.

## 7. Initial Design Decisions

- A tenant can contain multiple teams and projects.
- A user may belong to multiple tenants.
- A tenant member may have multiple roles.
- A project may optionally belong to a team.
- Each project has one Kanban board.
- Each board contains multiple columns.
- Each task belongs to a board column.
- A task's project is determined through its board.
- A task may have multiple assigned members.
