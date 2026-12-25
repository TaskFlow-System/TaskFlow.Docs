# TaskFlow — UX Acceptance Criteria

## Navigation

- Navigation must be consistent throughout the application.
- Users must only see permitted navigation items.
- Users must be able to identify their active workspace.

## Responsive Design

- Desktop, tablet and mobile layouts must be supported.
- Forms must remain usable on smaller screens.
- Tables and Kanban boards must support horizontal scrolling.

## Accessibility

- Target WCAG 2.2 Level AA.
- Support keyboard navigation.
- Provide visible keyboard focus indicators.
- Use sufficient color contrast.
- Provide accessible form labels.
- Do not communicate status using color alone.

## Forms

- Required fields must be clearly identified.
- Validation messages must explain the problem.
- User input must be preserved after validation errors.
- Prevent duplicate form submissions.

## Feedback

- Display loading indicators during asynchronous operations.
- Display confirmation after successful operations.
- Display understandable error messages.
- Confirm destructive actions before execution.

## Authorization

- Members must only access personally assigned tasks.
- Project managers must only manage authorized projects.
- Workspace administrators must only manage their own workspace.
- Unauthorized API requests must be rejected by the backend.

## Testing

- Test navigation for every supported role.
- Test successful and failed authentication.
- Test workspace switching and tenant isolation.
- Test all task status transitions.
- Test empty, loading and error states.
- Test mobile, tablet and desktop layouts.
- Compare implemented screens with the approved Figma designs.