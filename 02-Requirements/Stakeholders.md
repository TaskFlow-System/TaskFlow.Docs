
# Stakeholders and User Roles

## 1. Stakeholders

| ID | Stakeholder | Interest |
|---|---|---|
| ST-001 | Platform Owner | Platform operation and management |
| ST-002 | Organization Owner | Organization management and productivity |
| ST-003 | Project Managers | Project planning and monitoring |
| ST-004 | Team Leaders | Team coordination and workload |
| ST-005 | Team Members | Task execution and collaboration |
| ST-006 | Development Team | System implementation and maintenance |
| ST-007 | System Operators | Deployment, monitoring, and recovery |
| ST-008 | Academic Supervisor | Academic evaluation and requirements |

## 2. User Roles

### ROLE-001: Platform Administrator

Scope: Platform level.

Responsibilities:

- Manage tenant registration and status.
- Monitor platform health.
- Manage shard assignments.
- Monitor platform-level security events.
- Monitor backup and recovery operations.

Platform administrators must not receive unrestricted
access to private tenant content by default.

### ROLE-002: Tenant Administrator

Scope: Organization level.

Responsibilities:

- Manage organization settings.
- Invite organization members.
- Manage tenant roles and permissions.
- Create and manage teams.
- Create and manage projects.
- View organization-level reports.
- Monitor organization activity.

### ROLE-003: Project Manager

Scope: Authorized projects.

Responsibilities:

- Manage assigned projects.
- Define project milestones.
- Manage project members.
- Create and assign tasks.
- Manage project boards.
- Monitor project progress.
- View project reports.

### ROLE-004: Team Leader

Scope: Authorized teams and projects.

Responsibilities:

- Coordinate team activities.
- Monitor team workload.
- Assign tasks where authorized.
- Review task progress.
- Communicate with project managers.

### ROLE-005: Team Member

Scope: Authorized projects and tasks.

Responsibilities:

- View assigned tasks.
- Update permitted task information.
- Participate in task discussions.
- Upload permitted attachments.
- View relevant project information.
- Receive notifications.

## 3. Role-Based Access Control

The system implements Role-Based Access Control (RBAC)
combined with permission-based authorization.

The listed roles represent initial default roles.

Authorization decisions must consider:

- Authenticated user identity.
- Active tenant membership.
- Assigned roles.
- Granted permissions.
- Resource ownership or membership.
- Tenant data isolation.

## 4. Multi-Tenant Membership

A user may belong to multiple organizations.

A user's roles and permissions may differ between
organizations.

For example, a user may be a Tenant Administrator in
Organization A and a Team Member in Organization B.

Tenant-specific permissions must not be transferred
between organizations.

## 5. Role Configuration

The detailed role-permission matrix will be defined
during the authorization design phase.
