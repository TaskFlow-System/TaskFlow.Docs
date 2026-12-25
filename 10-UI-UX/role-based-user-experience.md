# Role-Based User Experience

## Objective

TaskFlow provides different user experiences based
on the authenticated user's workspace permissions.

## Platform Admin

- Manage registered organizations.
- Monitor platform health.
- Manage database shard allocation.
- Monitor platform-level activity.

## Workspace Admin

- View workspace statistics.
- Manage teams and members.
- Manage roles and permissions.
- Create and manage projects.
- Assign and monitor tasks.
- View workspace audit logs.

## Project Manager

- View assigned projects.
- Manage project tasks.
- Assign tasks to authorized project members.
- Monitor deadlines and project progress.

## Member

- View personally assigned tasks.
- Update permitted task statuses.
- Complete checklist items.
- Comment on assigned tasks.
- Receive notifications.
- Manage personal profile.

## Workspace Selection

- Users with one workspace enter it directly.
- Users with multiple workspaces select one.
- Users can only access workspaces they belong to.
- Roles and permissions are evaluated per workspace.

## Security

- Backend authorization is mandatory.
- Tenant isolation must be enforced.
- Members cannot access other members' tasks.
- Frontend visibility is not a security boundary.

## UX Requirements

- Responsive layouts.
- Consistent reusable components.
- Accessible typography and colors.
- Loading, empty, success and error states.
- Clear validation messages.
- Confirmation for destructive actions.
- Role-based navigation.