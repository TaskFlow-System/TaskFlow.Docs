# TaskFlow Entity Relationship Diagrams

## 1. Database Distribution

```mermaid
flowchart TD
    C[(TaskFlow_Catalog)]
    C -->|Tenant-to-shard mapping| S1[(TaskFlow_Shard_01)]
    C -->|Tenant-to-shard mapping| S2[(TaskFlow_Shard_02)]
```

The catalog stores centralized identity, membership,
authorization and sharding information.

Both shards share an identical tenant schema.

## 2. Catalog Database ER Diagram

```mermaid
erDiagram
    AspNetUsers {
        uniqueidentifier Id PK
        nvarchar Email
        nvarchar FirstName
        nvarchar LastName
        bit IsActive
    }

    AspNetRoles {
        uniqueidentifier Id PK
        nvarchar Name
    }

    AspNetUserRoles {
        uniqueidentifier UserId PK,FK
        uniqueidentifier RoleId PK,FK
    }

    AspNetUserClaims {
        int Id PK
        uniqueidentifier UserId FK
    }

    AspNetRoleClaims {
        int Id PK
        uniqueidentifier RoleId FK
    }

    AspNetUserLogins {
        nvarchar LoginProvider PK
        nvarchar ProviderKey PK
        uniqueidentifier UserId FK
    }

    AspNetUserTokens {
        uniqueidentifier UserId PK,FK
        nvarchar LoginProvider PK
        nvarchar Name PK
    }

    Tenants {
        uniqueidentifier TenantId PK
        uniqueidentifier CreatedByUserId FK
        nvarchar Name
        nvarchar Slug UK
        tinyint Status
    }

    TenantSettings {
        uniqueidentifier TenantId PK,FK
        nvarchar TimeZone
        nvarchar Language
        bit AllowMemberInvitations
    }

    Shards {
        uniqueidentifier ShardId PK
        nvarchar Name UK
        nvarchar DatabaseName
        nvarchar ConnectionKey UK
        tinyint Status
    }

    TenantShardMappings {
        uniqueidentifier TenantId PK,FK
        uniqueidentifier ShardId FK
        datetime2 AssignedAtUtc
    }

    TenantMembers {
        uniqueidentifier TenantMemberId PK
        uniqueidentifier TenantId FK
        uniqueidentifier UserId FK
        tinyint Status
    }

    TenantInvitations {
        uniqueidentifier InvitationId PK
        uniqueidentifier TenantId FK
        uniqueidentifier InvitedByMemberId FK
        uniqueidentifier AcceptedMemberId FK
        uniqueidentifier TenantRoleId FK
        nvarchar Email
        binary TokenHash UK
        tinyint Status
        datetime2 ExpiresAtUtc
    }

    TenantRoles {
        uniqueidentifier TenantRoleId PK
        uniqueidentifier TenantId FK
        nvarchar Name
        bit IsSystemRole
    }

    Permissions {
        uniqueidentifier PermissionId PK
        nvarchar Name UK
        nvarchar Module
    }

    TenantRolePermissions {
        uniqueidentifier TenantId PK,FK
        uniqueidentifier TenantRoleId PK,FK
        uniqueidentifier PermissionId PK,FK
    }

    TenantMemberRoles {
        uniqueidentifier TenantId PK,FK
        uniqueidentifier TenantMemberId PK,FK
        uniqueidentifier TenantRoleId PK,FK
    }

    UserSessions {
        uniqueidentifier SessionId PK
        uniqueidentifier UserId FK
        datetime2 ExpiresAtUtc
        datetime2 RevokedAtUtc
    }

    SecurityEvents {
        uniqueidentifier SecurityEventId PK
        uniqueidentifier UserId FK
        uniqueidentifier TenantId FK
        nvarchar EventType
        datetime2 CreatedAtUtc
    }

    AspNetUsers ||--o{ AspNetUserRoles : receives
    AspNetRoles ||--o{ AspNetUserRoles : assigned
    AspNetUsers ||--o{ AspNetUserClaims : has
    AspNetRoles ||--o{ AspNetRoleClaims : has
    AspNetUsers ||--o{ AspNetUserLogins : has
    AspNetUsers ||--o{ AspNetUserTokens : has

    AspNetUsers ||--o{ Tenants : creates
    AspNetUsers ||--o{ TenantMembers : joins
    Tenants ||--o{ TenantMembers : contains
    Tenants ||--o| TenantSettings : configures
    Tenants ||--o| TenantShardMappings : maps
    Shards ||--o{ TenantShardMappings : hosts
    Tenants ||--o{ TenantInvitations : issues
    TenantMembers ||--o{ TenantInvitations : sends
    TenantMembers |o--o{ TenantInvitations : accepts
    TenantRoles ||--o{ TenantInvitations : proposes
    Tenants ||--o{ TenantRoles : defines
    TenantMembers ||--o{ TenantMemberRoles : receives
    TenantRoles ||--o{ TenantMemberRoles : assigned
    TenantRoles ||--o{ TenantRolePermissions : contains
    Permissions ||--o{ TenantRolePermissions : grants
    AspNetUsers ||--o{ UserSessions : owns
    AspNetUsers |o--o{ SecurityEvents : generates
    Tenants |o--o{ SecurityEvents : records
```

## 3. Tenant Shard ER Diagram

```mermaid
erDiagram
    Teams {
        uniqueidentifier TeamId PK
        uniqueidentifier TenantId
        nvarchar Name
        datetime2 CreatedAtUtc
    }

    TeamMembers {
        uniqueidentifier TenantId PK,FK
        uniqueidentifier TeamId PK,FK
        uniqueidentifier TenantMemberId PK
        tinyint TeamRole
    }

    ProjectStatuses {
        uniqueidentifier ProjectStatusId PK
        uniqueidentifier TenantId
        nvarchar Name
        bit IsCompleted
    }

    Projects {
        uniqueidentifier ProjectId PK
        uniqueidentifier TenantId
        uniqueidentifier TeamId FK
        uniqueidentifier ProjectStatusId FK
        nvarchar Name
        date StartDate
        date DueDate
    }

    ProjectMembers {
        uniqueidentifier TenantId PK,FK
        uniqueidentifier ProjectId PK,FK
        uniqueidentifier TenantMemberId PK
        tinyint ProjectRole
    }

    Boards {
        uniqueidentifier BoardId PK
        uniqueidentifier TenantId FK
        uniqueidentifier ProjectId FK
        nvarchar Name
    }

    BoardColumns {
        uniqueidentifier BoardColumnId PK
        uniqueidentifier TenantId FK
        uniqueidentifier BoardId FK
        nvarchar Name
        int SortOrder
        bit IsCompleted
    }

    Tasks {
        uniqueidentifier TaskId PK
        uniqueidentifier TenantId
        uniqueidentifier BoardColumnId FK
        uniqueidentifier TaskPriorityId FK
        nvarchar Title
        datetime2 DueAtUtc
        datetime2 CompletedAtUtc
    }

    TaskPriorities {
        uniqueidentifier TaskPriorityId PK
        uniqueidentifier TenantId
        nvarchar Name
        int SortOrder
    }

    TaskAssignments {
        uniqueidentifier TenantId PK,FK
        uniqueidentifier TaskId PK,FK
        uniqueidentifier TenantMemberId PK
        datetime2 AssignedAtUtc
    }

    TaskComments {
        uniqueidentifier TaskCommentId PK
        uniqueidentifier TenantId FK
        uniqueidentifier TaskId FK
        uniqueidentifier AuthorMemberId
        nvarchar Content
    }

    Notifications {
        uniqueidentifier NotificationId PK
        uniqueidentifier TenantId
        uniqueidentifier RecipientMemberId
        nvarchar Title
        datetime2 ReadAtUtc
    }

    ActivityLogs {
        uniqueidentifier ActivityLogId PK
        uniqueidentifier TenantId
        uniqueidentifier ActorUserId
        uniqueidentifier ActorMemberId
        nvarchar Action
        nvarchar EntityName
        datetime2 CreatedAtUtc
    }

    Teams ||--o{ TeamMembers : contains
    Teams |o--o{ Projects : manages
    ProjectStatuses ||--o{ Projects : classifies
    Projects ||--o{ ProjectMembers : contains
    Projects ||--o| Boards : owns
    Boards ||--o{ BoardColumns : contains
    BoardColumns ||--o{ Tasks : contains
    TaskPriorities ||--o{ Tasks : prioritizes
    Tasks ||--o{ TaskAssignments : assigns
    Tasks ||--o{ TaskComments : contains
```

## 4. Cross-Database Logical Relationships

```mermaid
flowchart LR
    subgraph Catalog
        T[Tenants]
        M[TenantMembers]
        U[AspNetUsers]
    end

    subgraph Tenant Shard
        E[Tenant-owned entities]
        TM[TeamMembers]
        PM[ProjectMembers]
        TA[TaskAssignments]
        TC[TaskComments]
        N[Notifications]
        A[ActivityLogs]
    end

    T -. logical reference .-> E
    M -. logical reference .-> TM
    M -. logical reference .-> PM
    M -. logical reference .-> TA
    M -. logical reference .-> TC
    M -. logical reference .-> N
    M -. logical reference .-> A
    U -. logical reference .-> A
```

## 5. Diagram Notes

The diagrams display selected attributes and key columns.

Complete attributes, nullability, composite keys,
constraints and indexes are documented in the
data dictionaries and relationship documents.

Physical relationships exist only within a database.

Cross-database relationships are logical references.

The application guarantees business requirements
such as one board per created project.

The Identity schema may change based on the
selected framework configuration.

OpenIddict tables will be added if the authentication
integration is successfully validated.

## 6. Entity Count

- Catalog application entities: 12.
- Standard Identity entities: 7.
- Tenant shard entities: 13.
- Baseline logical table count: 32.
- Baseline physical table count: 45.

Migration metadata and optional token-server
tables are not included in these counts.
