
# Development Workflow

## 1. Development Methodology

TaskFlow follows an Agile, feature-based development methodology
supported by GitHub Projects, GitHub Issues, feature branches,
automated testing, and continuous integration.

## 2. Repository Strategy

The project is divided into three repositories:

- TaskFlow.Docs
- TaskFlow.Backend
- TaskFlow.Frontend

Each repository has an independent development workflow.

## 3. Branching Strategy

| Branch | Purpose |
|---|---|
| main | Stable and approved releases |
| dev | Integration and staging |
| feature/* | New features |
| fix/* | Bug fixes |
| hotfix/* | Urgent production fixes |

Feature branches must be created from dev.

Direct changes to main and dev should be prevented through
branch protection where supported by the GitHub plan.

### Branch Naming Convention

feature/{issue-number}-{feature-name}

Examples:

- feature/1-documentation-setup
- feature/2-requirements-analysis
- feature/10-authentication
- fix/15-tenant-validation

## 4. Commit Convention

The project follows Conventional Commits.

| Prefix | Purpose |
|---|---|
| feat | New feature |
| fix | Bug fix |
| docs | Documentation changes |
| test | Test changes |
| refactor | Code restructuring |
| chore | Maintenance |
| ci | CI/CD changes |
| build | Build configuration |
| perf | Performance improvement |
| style | Formatting changes |

Examples:

- docs: define project requirements
- feat(auth): implement user login
- test(auth): add authentication tests
- fix(tenant): prevent cross-tenant access
- ci: configure backend build pipeline

Commits should reference the corresponding GitHub Issue.

## 5. GitHub Issue Management

Every feature or development task must have a GitHub Issue.

Each issue should contain:

- Title
- Objective
- Description
- Tasks
- Acceptance criteria
- Priority
- Assignee
- Project status

## 6. Project Board

The GitHub Project board contains the following statuses:

1. Backlog
2. Todo
3. In Progress
4. In Review
5. Done

## 7. Feature Development Lifecycle

1. Create a GitHub Issue.
2. Define acceptance criteria.
3. Document the feature requirements.
4. Create a feature branch from dev.
5. Implement the feature.
6. Write automated tests during implementation.
7. Run local builds and tests.
8. Commit and push changes.
9. Create a pull request targeting dev.
10. Run automated CI checks.
11. Review the implementation.
12. Merge after all required checks pass.
13. Validate the feature in staging where applicable.
14. Close the issue.
15. Update the project board.

## 8. Pull Request Requirements

Every pull request must include:

- Summary of changes.
- Related GitHub Issue.
- Testing information.
- Acceptance criteria verification.
- Relevant documentation updates.
- Screenshots for frontend changes when applicable.

## 9. Quality Gates

Before merging application changes into dev:

- The application must build successfully.
- Required automated tests must pass.
- Code quality checks must pass.
- Security checks must pass where configured.
- Acceptance criteria must be satisfied.
- Documentation must be updated.

Frontend changes must also be compared with the approved
Figma designs.

Documentation-only changes require documentation validation
and review rather than application tests.

## 10. Deployment Strategy

### Staging

- Source branch: dev
- Environment: Microsoft Azure
- Trigger: Successful integration pipeline

### Production

- Source branch: main
- Environment: Amazon Web Services
- Trigger: Approved merge from dev to main

Production deployment must occur only after the required
validation and deployment checks pass.

Documentation repositories do not trigger application
deployments.

## 11. Definition of Done

A feature is considered complete when:

- Acceptance criteria are satisfied.
- Implementation is completed.
- Automated tests pass.
- Security requirements are satisfied.
- Documentation is updated.
- UI matches Figma where applicable.
- Pull request is reviewed and merged.
- Staging validation is completed where applicable.
- GitHub Issue and project board are updated.

## 12. Security Rules

- Never commit passwords or secrets.
- Never expose database connection credentials.
- Use environment variables and secret management.
- Enforce tenant isolation.
- Apply least-privilege authorization.
- Validate all incoming requests.
- Review dependency vulnerabilities.

## 13. Documentation Rules

All important technical and architectural decisions must be
documented in TaskFlow.Docs.

Architecture Decision Records must explain:

- Context
- Decision
- Alternatives
- Consequences
- Decision status
