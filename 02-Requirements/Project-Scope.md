
# Project Scope

## 1. Project Identification

| Property | Description |
|---|---|
| Project Name | TaskFlow |
| Project Type | Multi-Tenant SaaS Platform |
| Domain | Project and Team Management |
| Architecture | Three-Tier Architecture |
| Development Methodology | Agile |
| Development Duration | Approximately Two Weeks |
| Database Target | Approximately 30 Meaningful Tables |

## 2. Scope Statement

TaskFlow is a web-based project and team management
platform that allows multiple independent organizations
to manage teams, projects, tasks, workflows, collaboration,
notifications, and reporting.

The project also demonstrates advanced software engineering
practices, secure multi-tenancy, database sharding,
containerization, automated testing, continuous deployment,
and database disaster recovery.

## 3. Mandatory Academic Scope

The following requirements must be addressed:

| ID | Requirement |
|---|---|
| AS-001 | Three-tier architecture |
| AS-002 | Next.js frontend |
| AS-003 | ASP.NET Core backend |
| AS-004 | Requirements and technology report |
| AS-005 | Problem statement and proposed solution |
| AS-006 | User requirements documentation |
| AS-007 | Figma storyboard and UI design |
| AS-008 | Entity Framework Core Code First |
| AS-009 | Reviewed database ER diagram |
| AS-010 | Feature-based backend and frontend development |
| AS-011 | Markdown planning documentation |
| AS-012 | Separate documentation, backend, and frontend repositories |
| AS-013 | Main, dev, and feature branch workflow |
| AS-014 | GitHub Issues and structured commits |
| AS-015 | Software engineering development phases |
| AS-016 | Automated testing throughout development |
| AS-017 | Testing before integration into dev |
| AS-018 | Reusable application foundations |
| AS-019 | Authentication and authorization |
| AS-020 | Advanced authentication research |
| AS-021 | Multi-tenancy |
| AS-022 | Role-Based Access Control |
| AS-023 | Continuous integration and deployment |
| AS-024 | Azure staging environment |
| AS-025 | AWS production environment |
| AS-026 | Production deployment following approved merges into main |
| AS-027 | Docker containerization |
| AS-028 | Database sharding |
| AS-029 | Full and differential database backups |
| AS-030 | Evaluation of additional suitable free technologies |

Database restoration testing is included to demonstrate
that the backup strategy is operational.

## 4. Minimum Viable Product

The Minimum Viable Product includes the following modules.

### 4.1 Authentication

- User registration.
- Secure login and logout.
- Access and refresh tokens.
- Refresh token rotation and revocation.
- Email verification.
- Password recovery.
- Password changes.
- Account lockout.
- Profile management.

### 4.2 Authorization

- Default platform and tenant roles.
- Role management.
- Permission management.
- Role assignments.
- API authorization policies.
- Resource-level authorization.
- Prevention of privilege escalation.

### 4.3 Multi-Tenancy

- Organization creation.
- Organization settings.
- Tenant invitations.
- Tenant memberships.
- Organization switching.
- Membership management.
- Tenant suspension and reactivation.
- Tenant data isolation.

### 4.4 Team Management

- Team creation and modification.
- Team archiving.
- Team membership management.
- Team leader assignment.
- Authorized team views.

### 4.5 Project Management

- Project creation and modification.
- Project archiving.
- Project manager assignment.
- Project membership management.
- Project statuses.
- Project deadlines.
- Project search and filtering.
- Project progress monitoring.

### 4.6 Task Management

- Task creation and modification.
- Task archiving.
- Task assignments.
- Task priorities.
- Task deadlines.
- Task status management.
- Task search and filtering.
- Overdue task identification.

### 4.7 Kanban Boards

- Project boards.
- Configurable board columns.
- Task movement between columns.
- Task status synchronization.

### 4.8 Collaboration

- Task comments.
- Comment editing.
- Authorized comment deletion.

### 4.9 Notifications

- Task assignment notifications.
- Relevant task update notifications.
- Notification listing.
- Read and unread notification states.

### 4.10 Dashboard

- Role-appropriate dashboards.
- Project statistics.
- Task statistics.
- Overdue task summaries.
- Project completion percentages.

### 4.11 Audit Logging

- Significant user activity records.
- Authentication and security events.
- Tenant-aware audit records.
- Authorized activity log views.

### 4.12 Platform Administration

- Tenant listing.
- Tenant membership counts.
- Tenant status management.
- Shard assignment monitoring.
- Application health monitoring.
- Platform-level security event monitoring.

## 5. Mandatory Technical Scope

### 5.1 Application Architecture

- Next.js presentation tier.
- ASP.NET Core application tier.
- SQL Server data tier.
- API, BLL, and DAL separation.
- Dependency injection.
- Repository pattern where appropriate.
- Reusable services and components.
- DTOs and request validation.
- Centralized exception handling.
- Standardized API responses.

### 5.2 Database Architecture

- Entity Framework Core Code First.
- Version-controlled database migrations.
- Central catalog database.
- Minimum of two tenant database shards.
- Tenant-to-shard mapping.
- Tenant-aware database routing.
- Referential integrity.
- Database indexing.
- Transaction management.
- Concurrency handling where required.

### 5.3 Security

- Secure password hashing.
- Authentication and authorization.
- Role and permission enforcement.
- Tenant isolation.
- Request validation.
- Rate limiting.
- Secure credential management.
- HTTPS for deployed environments.
- Security event logging.
- Dependency and container vulnerability scanning.

### 5.4 Testing

- Backend unit tests.
- API integration tests.
- Database integration tests.
- Authentication and authorization tests.
- Tenant isolation tests.
- Shard routing tests.
- Frontend component tests where applicable.
- End-to-end tests.
- Visual verification against Figma.
- Baseline performance testing.
- Backup and restoration testing.
- Code coverage reporting.

### 5.5 Containerization

- Backend Dockerfile.
- Frontend Dockerfile.
- Docker Compose configuration.
- Persistent database storage.
- Container health checks.
- Secure container configuration.

### 5.6 CI/CD

- GitHub Actions workflows.
- Automated build validation.
- Automated test execution.
- Required integration checks.
- Versioned Docker images.
- Azure staging deployment from dev.
- AWS production deployment from main.
- Deployment validation.
- Documented rollback procedures.

### 5.7 Backup and Recovery

- Weekly full backups.
- Daily differential backups.
- Central catalog backup.
- Backup of all tenant shards.
- Backup execution logging.
- Backup retention policy.
- Backup integrity verification.
- Actual database restoration testing.
- Documented recovery procedures.

### 5.8 Monitoring

- Structured application logging.
- Centralized exception logging.
- Application health endpoints.
- Correlation identifiers.
- Backup and deployment failure visibility.

## 6. Should-Have Enhancements

These features are important but may be deferred
if mandatory functionality is at risk.

| ID | Enhancement |
|---|---|
| ENH-001 | Multi-factor authentication |
| ENH-002 | Active session management |
| ENH-003 | Project milestones |
| ENH-004 | Task labels |
| ENH-005 | Task dependencies |
| ENH-006 | Task attachments |
| ENH-007 | Kanban drag-and-drop and reordering |
| ENH-008 | Real-time notifications |
| ENH-009 | Team workload reports |
| ENH-010 | Date-based report filtering |
| ENH-011 | Activity log filtering |
| ENH-012 | Distributed caching |
| ENH-013 | Backup monitoring interface |
| ENH-014 | Additional shard registration |
| ENH-015 | Advanced observability dashboards |

## 7. Could-Have Enhancements

These features may be implemented after mandatory and
higher-priority functionality has been completed.

- Subtasks.
- Task deadline reminders.
- CSV or PDF report exports.
- Transaction log backups.
- Advanced performance dashboards.
- Additional security automation.
- Additional accessibility improvements beyond the baseline.

## 8. Out of Scope

The following features are excluded from the initial release:

- Native Android and iOS applications.
- Subscription billing and online payments.
- Artificial intelligence assistants.
- Video conferencing.
- Real-time private messaging.
- Payroll management.
- Employee attendance management.
- External project management integrations.
- Public marketplace functionality.
- Automatic tenant migration between shards.
- Automatic shard rebalancing.
- Multi-region database replication.
- Kubernetes orchestration.
- Microservices architecture.
- Enterprise single sign-on integrations.
- Complex workflow automation engines.

These exclusions prevent unnecessary expansion of the
project beyond the available development period.

## 9. Technology Evaluation Scope

The following additional technologies shall be evaluated
for compatibility, licensing, cost, and implementation effort.

| Technology | Purpose |
|---|---|
| AutoMapper | DTO mapping |
| FluentValidation | Request validation |
| Serilog | Structured logging |
| Redis-compatible cache | Distributed caching |
| SignalR | Real-time communication |
| Scalar | Interactive API documentation |
| Testcontainers | Infrastructure integration testing |
| xUnit | Backend testing |
| Moq | Dependency mocking |
| Coverlet | Code coverage |
| ReportGenerator | Coverage reports |
| Vitest | Frontend testing |
| React Testing Library | Component testing |
| Playwright | End-to-end and visual testing |
| axe-core | Accessibility testing |
| k6 | Performance testing |
| Trivy | Vulnerability scanning |
| Gitleaks | Secret detection |
| Dependabot | Dependency monitoring |
| OWASP ZAP | Security testing |
| OpenTelemetry | Application observability |
| Prometheus | Metrics collection |
| Grafana | Monitoring dashboards |
| SonarQube Community Build | Static analysis |
| Nginx | Reverse proxy |
| Markdownlint | Documentation validation |
| Mermaid | Technical diagrams |
| GitHub Container Registry | Container image storage |

Technology selection shall be justified by project needs.

A technology shall not be described as implemented unless
it has been configured, used, and appropriately verified.

## 10. Project Constraints

### 10.1 Time

The project has approximately two weeks available.

Mandatory academic requirements and core business
functionality receive the highest implementation priority.

### 10.2 Budget

Free and open-source technologies are preferred.

Cloud hosting, storage, networking, email delivery, and
database licensing may introduce costs.

Costs must be evaluated before infrastructure provisioning.

### 10.3 Database Size

The target is approximately 30 meaningful logical tables.

The final number shall be determined by the reviewed ER
diagram and actual application requirements.

Tables shall not be added solely to increase the table count.

Replicated table structures across database shards shall not
be counted as additional logical entities.

### 10.4 Architecture

The project must remain within a three-tier architecture.

Internal application layers shall support separation
of concerns without unnecessary distributed complexity.

### 10.5 UI and UX

The frontend must follow approved Figma designs.

Design changes must be documented and reflected in the
approved design references.

### 10.6 Infrastructure

Cloud resources must comply with applicable licensing,
security, and budget requirements.

Production infrastructure must use an appropriately
licensed database edition.

## 11. Project Assumptions

- Users have access to a supported web browser.
- Users have valid email addresses.
- Organizations are represented as independent tenants.
- A user may belong to multiple tenants.
- Tenant permissions are resolved independently.
- Tenant data can be distributed across multiple shards.
- The project initially supports a limited demonstration workload.
- Required development tools are available.
- Cloud resources can be provisioned within the approved budget.
- The proposed academic scope is subject to supervisor feedback.

## 12. Project Deliverables

| ID | Deliverable |
|---|---|
| DEL-001 | Documentation repository |
| DEL-002 | Requirements documentation |
| DEL-003 | Technology research |
| DEL-004 | Architecture documentation |
| DEL-005 | Database ER diagram |
| DEL-006 | Figma storyboard |
| DEL-007 | Figma design system and screens |
| DEL-008 | Backend repository |
| DEL-009 | Frontend repository |
| DEL-010 | EF Core models and migrations |
| DEL-011 | Automated test suites |
| DEL-012 | Docker configurations |
| DEL-013 | CI/CD workflows |
| DEL-014 | Azure staging deployment |
| DEL-015 | AWS production deployment |
| DEL-016 | Database sharding implementation |
| DEL-017 | Backup and restoration procedures |
| DEL-018 | Test and coverage reports |
| DEL-019 | Security and performance test results |
| DEL-020 | Final academic report |
| DEL-021 | Project presentation and demonstration |

## 13. Project Risks

| ID | Risk | Impact | Mitigation |
|---|---|---|---|
| RISK-001 | Limited development time | High | Prioritize mandatory scope |
| RISK-002 | Cloud hosting costs | High | Research pricing and set budget alerts |
| RISK-003 | Sharding complexity | High | Use a simple tenant-based routing strategy |
| RISK-004 | Cross-tenant data exposure | Critical | Enforce isolation and integration tests |
| RISK-005 | Authentication vulnerabilities | Critical | Use established security frameworks |
| RISK-006 | Failed deployments | High | Automate validation and document rollback |
| RISK-007 | Database migration failures | High | Validate migrations across all databases |
| RISK-008 | Unusable database backups | High | Perform actual restoration tests |
| RISK-009 | Figma implementation differences | Medium | Use reusable design tokens and visual testing |
| RISK-010 | Excessive technology adoption | High | Evaluate benefits before implementation |
| RISK-011 | Dependency incompatibility | Medium | Validate package versions during research |
| RISK-012 | Insufficient automated testing | High | Develop tests alongside features |
| RISK-013 | Database licensing limitations | High | Select an appropriate database edition |
| RISK-014 | GitHub plan limitations | Medium | Verify available repository protections |
| RISK-015 | Email delivery limitations | Medium | Evaluate suitable email providers |
| RISK-016 | Catalog and shard inconsistency | High | Define coordinated provisioning and recovery |

## 14. Project Acceptance Criteria

The initial release is accepted when:

- Mandatory academic requirements are demonstrated.
- Core user stories satisfy their acceptance criteria.
- Authentication and authorization operate securely.
- Multiple organizations can use independent workspaces.
- Cross-tenant access attempts are rejected.
- At least two database shards are demonstrated.
- Core project and task management features operate correctly.
- Required automated tests pass.
- Docker-based application execution is demonstrated.
- Azure staging deployment is operational.
- AWS production deployment is operational.
- Full and differential backups are demonstrated.
- Database restoration is successfully tested.
- Frontend screens match approved Figma designs.
- Required documentation is complete.

Unmet requirements must be explicitly documented.

## 15. Scope Change Management

Any proposed scope change must include:

- Description of the requested change.
- Reason for the change.
- Related requirements.
- Expected benefits.
- Estimated implementation effort.
- Architecture and security impact.
- Testing impact.
- Priority.
- Approval status.

Approved changes shall be reflected in the relevant
documentation and GitHub Issues.

## 16. Scope Approval

Status: Proposed Baseline

The scope becomes the implementation baseline after review.

Optional enhancements shall not delay mandatory academic
requirements or critical security and testing activities.
