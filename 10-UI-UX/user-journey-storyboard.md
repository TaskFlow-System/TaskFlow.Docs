# TaskFlow — User Journey and Storyboard

## 1. Authentication Journey

```mermaid
flowchart TD
    A[Open TaskFlow] --> B{Has an account?}
    B -->|No| C[Register]
    C --> D[Verify email]
    D --> E[Login]
    B -->|Yes| E
    E --> F{Authentication successful?}
    F -->|No| G[Display error message]
    G --> E
    F -->|Yes| H[Resolve workspace membership]
    H --> I[Role-based dashboard]
```

## 2. Workspace Administrator Journey

```mermaid
flowchart TD
    A[Admin dashboard] --> B[Invite members]
    B --> C[Assign roles]
    C --> D[Create teams]
    D --> E[Create project]
    E --> F[Create tasks]
    F --> G[Assign tasks to members]
    G --> H[Monitor project progress]
    H --> I[Review reports and audit logs]
```

## 3. Member Journey

```mermaid
flowchart TD
    A[Login] --> B[Member dashboard]
    B --> C[My tasks]
    C --> D[Open assigned task]
    D --> E[Start working]
    E --> F[Update status to In Progress]
    F --> G[Complete checklist]
    G --> H[Submit task for review]
    H --> I{Manager approves?}
    I -->|Yes| J[Task completed]
    I -->|No| F
```

## 4. Workspace Invitation Journey

```mermaid
flowchart TD
    A[Admin invites member] --> B[Invitation sent]
    B --> C[Member opens invitation]
    C --> D{Has an account?}
    D -->|No| E[Register]
    D -->|Yes| F[Login]
    E --> G[Verify email]
    G --> F
    F --> H{Invitation valid?}
    H -->|Yes| I[Accept invitation]
    H -->|No| J[Display invitation error]
    I --> K[Join workspace]
    K --> L[Role-based dashboard]
```

## 5. Task Lifecycle

```mermaid
stateDiagram-v2
    [*] --> ToDo
    ToDo --> InProgress
    InProgress --> InReview
    InReview --> Done
    InReview --> InProgress: Changes requested
```

Members can submit assigned tasks for review.
Authorized project managers or workspace
administrators can approve them or request changes.

## 6. Expected UX Behavior

- Notify users when tasks are assigned.
- Display clear feedback after each action.
- Preserve user input when validation fails.
- Prevent unauthorized navigation.
- Provide meaningful empty states.
- Request confirmation before destructive actions.
- Allow users to return to previous screens easily.