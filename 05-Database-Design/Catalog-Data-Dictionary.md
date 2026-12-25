# Catalog Database Data Dictionary

## General Conventions

- GUID identifiers use uniqueidentifier.
- All timestamps are stored in UTC.
- PK means Primary Key.
- FK means Foreign Key.
- UQ means Unique Constraint.
- AK means Alternate Key.
- ? indicates a nullable field.
- Fields are required unless marked nullable.
- Status fields use documented enums.
- Passwords and raw security tokens must not be stored.

## 1. Tenants

| Column | Data Type | Key |
|---|---|---|
| TenantId | uniqueidentifier | PK |
| Name | nvarchar(150) | |
| Slug | nvarchar(100) | UQ |
| Status | tinyint | |
| CreatedByUserId | uniqueidentifier | FK |
| CreatedAtUtc | datetime2(3) | |
| UpdatedAtUtc | datetime2(3)? | |
| RowVersion | rowversion | |

Status values: Provisioning, Active, Suspended, Archived.

CreatedByUserId references AspNetUsers.

## 2. TenantSettings

| Column | Data Type | Key |
|---|---|---|
| TenantId | uniqueidentifier | PK, FK |
| TimeZone | nvarchar(100) | |
| Language | nvarchar(10) | |
| AllowMemberInvitations | bit | |
| CreatedAtUtc | datetime2(3) | |
| UpdatedAtUtc | datetime2(3)? | |

TenantId references Tenants.

## 3. Shards

| Column | Data Type | Key |
|---|---|---|
| ShardId | uniqueidentifier | PK |
| Name | nvarchar(100) | UQ |
| DatabaseName | nvarchar(128) | |
| ConnectionKey | nvarchar(150) | UQ |
| Status | tinyint | |
| CreatedAtUtc | datetime2(3) | |

Status values: Active, Maintenance, Disabled.

ConnectionKey identifies protected server configuration.
Raw connection strings are not stored in this table.

## 4. TenantShardMappings

| Column | Data Type | Key |
|---|---|---|
| TenantId | uniqueidentifier | PK, FK |
| ShardId | uniqueidentifier | FK |
| AssignedAtUtc | datetime2(3) | |

References Tenants and Shards.

One tenant can have only one current shard mapping.

## 5. TenantMembers

| Column | Data Type | Key |
|---|---|---|
| TenantMemberId | uniqueidentifier | PK |
| TenantId | uniqueidentifier | FK |
| UserId | uniqueidentifier | FK |
| Status | tinyint | |
| JoinedAtUtc | datetime2(3) | |
| DeactivatedAtUtc | datetime2(3)? | |

Status values: Active, Deactivated.

References Tenants and AspNetUsers.

Unique constraint: TenantId, UserId.

Alternate key: TenantId, TenantMemberId.

## 6. TenantInvitations

| Column | Data Type | Key |
|---|---|---|
| InvitationId | uniqueidentifier | PK |
| TenantId | uniqueidentifier | FK |
| Email | nvarchar(256) | |
| NormalizedEmail | nvarchar(256) | |
| InvitedByMemberId | uniqueidentifier | FK |
| TenantRoleId | uniqueidentifier | FK |
| TokenHash | binary(32) | UQ |
| Status | tinyint | |
| CreatedAtUtc | datetime2(3) | |
| ExpiresAtUtc | datetime2(3) | |
| AcceptedAtUtc | datetime2(3)? | |
| AcceptedMemberId | uniqueidentifier? | FK |

Status values: Pending, Accepted, Declined,
Expired, Revoked.

Member and role references must belong
to the same tenant.

Only the hash of the invitation token is stored.

## 7. TenantRoles

| Column | Data Type | Key |
|---|---|---|
| TenantRoleId | uniqueidentifier | PK |
| TenantId | uniqueidentifier | FK |
| Name | nvarchar(100) | |
| NormalizedName | nvarchar(100) | |
| Description | nvarchar(500)? | |
| IsSystemRole | bit | |
| CreatedAtUtc | datetime2(3) | |
| UpdatedAtUtc | datetime2(3)? | |

Unique constraint: TenantId, NormalizedName.

Alternate key: TenantId, TenantRoleId.

## 8. Permissions

| Column | Data Type | Key |
|---|---|---|
| PermissionId | uniqueidentifier | PK |
| Name | nvarchar(150) | UQ |
| Module | nvarchar(100) | |
| Description | nvarchar(500)? | |

Example permission names:

- projects.create
- tasks.assign
- members.invite
- roles.manage

The permission catalog is managed by the application.

## 9. TenantRolePermissions

| Column | Data Type | Key |
|---|---|---|
| TenantId | uniqueidentifier | PK, FK |
| TenantRoleId | uniqueidentifier | PK, FK |
| PermissionId | uniqueidentifier | PK, FK |
| AssignedAtUtc | datetime2(3) | |

Composite primary key:

TenantId, TenantRoleId, PermissionId.

Composite foreign key:

TenantId, TenantRoleId references TenantRoles.

PermissionId references Permissions.

## 10. TenantMemberRoles

| Column | Data Type | Key |
|---|---|---|
| TenantId | uniqueidentifier | PK, FK |
| TenantMemberId | uniqueidentifier | PK, FK |
| TenantRoleId | uniqueidentifier | PK, FK |
| AssignedAtUtc | datetime2(3) | |

Composite primary key:

TenantId, TenantMemberId, TenantRoleId.

Composite foreign keys:

- TenantId, TenantMemberId references TenantMembers.
- TenantId, TenantRoleId references TenantRoles.

## 11. UserSessions

| Column | Data Type | Key |
|---|---|---|
| SessionId | uniqueidentifier | PK |
| UserId | uniqueidentifier | FK |
| ProviderSessionReference | nvarchar(200)? | |
| CreatedAtUtc | datetime2(3) | |
| LastActivityAtUtc | datetime2(3) | |
| ExpiresAtUtc | datetime2(3) | |
| RevokedAtUtc | datetime2(3)? | |
| RevocationReason | nvarchar(200)? | |

UserId references AspNetUsers.

Sessions support server-side tracking and revocation.

The final token storage mechanism depends on
authentication library validation.

## 12. SecurityEvents

| Column | Data Type | Key |
|---|---|---|
| SecurityEventId | uniqueidentifier | PK |
| UserId | uniqueidentifier? | FK |
| TenantId | uniqueidentifier? | FK |
| EventType | nvarchar(100) | |
| Outcome | nvarchar(30) | |
| Description | nvarchar(500)? | |
| CorrelationId | nvarchar(100)? | |
| CreatedAtUtc | datetime2(3) | |

UserId may be null when an unidentified
user attempts authentication.

Sensitive credentials must never appear in security events.

## 13. ASP.NET Core Identity

The catalog will use ASP.NET Core Identity
with GUID user and role identifiers.

Standard framework tables:

- AspNetUsers
- AspNetRoles
- AspNetUserRoles
- AspNetUserClaims
- AspNetRoleClaims
- AspNetUserLogins
- AspNetUserTokens

AspNetUsers will additionally support:

- FirstName: nvarchar(100).
- LastName: nvarchar(100).
- IsActive: bit.
- CreatedAtUtc: datetime2(3).

Framework-managed fields and keys will follow
the selected Identity schema version.

OpenIddict tables will be added only if
the library passes technical validation.

## 14. Catalog Business Rules

- Every active tenant requires a shard mapping.
- Every active tenant requires at least one owner.
- A user cannot have duplicate tenant memberships.
- Roles must belong to the member's tenant.
- Invitations must expire and be single-use.
- Invite acceptance requires verified email matching.
- Session revocation must prevent further authorized access.
- Tenant records should be deactivated rather than
  deleted when historical references exist.
