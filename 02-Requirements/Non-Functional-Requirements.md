
# Non-Functional Requirements

## 1. Introduction

This document defines the quality attributes, technical
constraints, infrastructure requirements, and engineering
standards of TaskFlow.

Quantitative targets are preliminary acceptance targets
and shall be validated during testing.

## 2. Security

| ID | Requirement |
|---|---|
| NFR-SEC-001 | Passwords shall be stored using secure password hashing. |
| NFR-SEC-002 | Production and staging communication shall use HTTPS. |
| NFR-SEC-003 | Protected endpoints shall require authentication and authorization. |
| NFR-SEC-004 | Access tokens shall have limited lifetimes. |
| NFR-SEC-005 | Refresh tokens shall be securely stored, rotated, and revocable. |
| NFR-SEC-006 | Sensitive credentials shall not be committed to source control. |
| NFR-SEC-007 | Incoming requests shall be validated on the server. |
| NFR-SEC-008 | The system shall protect against SQL injection. |
| NFR-SEC-009 | The system shall protect against cross-site scripting. |
| NFR-SEC-010 | Cookie-authenticated state-changing requests shall have CSRF protection. |
| NFR-SEC-011 | Cross-origin requests shall follow an explicit CORS policy. |
| NFR-SEC-012 | Authentication endpoints shall implement rate limiting. |
| NFR-SEC-013 | The system shall follow the principle of least privilege. |
| NFR-SEC-014 | Sensitive information shall not appear in application logs. |
| NFR-SEC-015 | Dependencies and container images shall be scanned for vulnerabilities. |
| NFR-SEC-016 | The system shall follow applicable OWASP security recommendations. |
| NFR-SEC-017 | Error responses shall not expose internal stack traces in production. |
| NFR-SEC-018 | Authentication and authorization decisions shall be enforced server-side. |

## 3. Tenant Isolation

| ID | Requirement |
|---|---|
| NFR-TEN-001 | Tenant data shall remain isolated from unauthorized tenants. |
| NFR-TEN-002 | Tenant identity shall be validated against authenticated membership. |
| NFR-TEN-003 | Tenant-specific database queries shall enforce tenant scope. |
| NFR-TEN-004 | Tenant-specific cache keys shall include tenant context. |
| NFR-TEN-005 | Background operations shall preserve tenant context. |
| NFR-TEN-006 | Tenant isolation shall be verified through integration tests. |
| NFR-TEN-007 | Tenant-specific permissions shall not be transferred between tenants. |
| NFR-TEN-008 | Attachment storage shall enforce tenant-specific access control. |

## 4. Performance

| ID | Requirement |
|---|---|
| NFR-PERF-001 | Standard API requests should achieve a p95 response time below 500 milliseconds under the defined baseline workload. |
| NFR-PERF-002 | List endpoints shall support pagination where applicable. |
| NFR-PERF-003 | Frequently queried database columns shall be evaluated for indexing. |
| NFR-PERF-004 | Database queries shall avoid unnecessary data retrieval. |
| NFR-PERF-005 | Read-only EF Core queries should use no-tracking behavior where appropriate. |
| NFR-PERF-006 | Frequently accessed data may use distributed caching where beneficial. |
| NFR-PERF-007 | Performance shall be evaluated using reproducible load tests. |
| NFR-PERF-008 | Large or expensive operations shall not unnecessarily block normal requests. |

### Preliminary Performance Test Profile

- 10 registered tenants.
- 100 registered users.
- 10,000 task records.
- 20 concurrent virtual users.
- 5-minute steady-state test duration.
- Less than 1 percent unexpected request failure rate.
- Standard API p95 response time below 500 milliseconds.

Authentication, file uploads, report exports, and
infrastructure operations shall be measured separately.

The test environment, hardware, dataset, and workload
shall be documented with the results.

## 5. Scalability

| ID | Requirement |
|---|---|
| NFR-SCAL-001 | The application shall support multiple tenants. |
| NFR-SCAL-002 | Tenant data shall support horizontal distribution through sharding. |
| NFR-SCAL-003 | At least two database shards shall be demonstrated. |
| NFR-SCAL-004 | Application components shall avoid unnecessary server-local state. |
| NFR-SCAL-005 | The architecture shall support adding application instances. |
| NFR-SCAL-006 | The architecture shall support adding database shards. |
| NFR-SCAL-007 | Shared cache entries shall preserve tenant isolation. |

## 6. Reliability and Data Integrity

| ID | Requirement |
|---|---|
| NFR-REL-001 | Database operations requiring atomicity shall use transactions. |
| NFR-REL-002 | Database relationships shall enforce referential integrity within each database. |
| NFR-REL-003 | Cross-database references shall be validated by application logic. |
| NFR-REL-004 | The system shall handle concurrent updates where applicable. |
| NFR-REL-005 | The system shall provide centralized exception handling. |
| NFR-REL-006 | Failed operations shall return appropriate error responses. |
| NFR-REL-007 | Transient infrastructure failures shall be handled appropriately. |
| NFR-REL-008 | Database migrations shall be version-controlled. |
| NFR-REL-009 | Retry operations shall avoid unintended duplicate writes. |

## 7. Backup and Disaster Recovery

| ID | Requirement |
|---|---|
| NFR-DR-001 | Full database backups shall be scheduled weekly. |
| NFR-DR-002 | Differential database backups shall be scheduled daily between full backups. |
| NFR-DR-003 | Backups shall include the catalog database and all tenant shards. |
| NFR-DR-004 | Backup files shall be stored separately from the primary database storage. |
| NFR-DR-005 | Backup storage shall restrict unauthorized access. |
| NFR-DR-006 | Backup retention shall preserve complete usable recovery chains. |
| NFR-DR-007 | Backup integrity shall be verified. |
| NFR-DR-008 | Actual database restoration shall be tested. |
| NFR-DR-009 | Recovery procedures shall be documented. |
| NFR-DR-010 | Recovery shall account for consistency between catalog data and tenant shards. |

### Preliminary Recovery Objectives

| Metric | Target |
|---|---|
| Recovery Point Objective (RPO) | 24 hours |
| Recovery Time Objective (RTO) | 2 hours |
| Backup retention | 30 days |
| Full backup frequency | Weekly |
| Differential backup frequency | Daily |

These targets assume successful scheduled backups and
shall be validated using the demonstration environment.

Retention policies must preserve any full backup required
by retained differential backups.

Transaction log backups may be introduced to reduce the
Recovery Point Objective where supported.

## 8. Maintainability

| ID | Requirement |
|---|---|
| NFR-MAIN-001 | The system shall follow a three-tier architecture. |
| NFR-MAIN-002 | The backend shall separate API, business logic, and data access responsibilities. |
| NFR-MAIN-003 | The system shall follow applicable SOLID principles. |
| NFR-MAIN-004 | Dependency injection shall manage application dependencies. |
| NFR-MAIN-005 | Reusable functionality shall be centralized where appropriate. |
| NFR-MAIN-006 | DTOs shall be separated from persistence entities. |
| NFR-MAIN-007 | Business logic shall be implemented in the BLL. |
| NFR-MAIN-008 | Data access shall be implemented in the DAL. |
| NFR-MAIN-009 | Frontend components shall be reusable and organized by feature. |
| NFR-MAIN-010 | Each React component shall have its own source file. |
| NFR-MAIN-011 | Naming conventions shall be consistent across repositories. |
| NFR-MAIN-012 | Important architecture decisions shall be documented. |
| NFR-MAIN-013 | Application configuration shall be separated from source code. |

## 9. Usability and Accessibility

| ID | Requirement |
|---|---|
| NFR-UX-001 | The frontend shall follow the approved Figma design. |
| NFR-UX-002 | The interface shall use a consistent design system. |
| NFR-UX-003 | The interface shall support desktop, tablet, and mobile layouts. |
| NFR-UX-004 | Forms shall provide clear validation feedback. |
| NFR-UX-005 | Asynchronous operations shall provide loading feedback. |
| NFR-UX-006 | Empty states shall provide meaningful information. |
| NFR-UX-007 | Error messages shall be understandable to users. |
| NFR-UX-008 | Destructive operations shall require appropriate confirmation. |
| NFR-UX-009 | Core functionality shall support keyboard navigation. |
| NFR-UX-010 | Text and interface elements shall follow applicable WCAG 2.2 AA contrast requirements. |
| NFR-UX-011 | Core screens shall be verified against approved Figma designs. |
| NFR-UX-012 | Drag-and-drop interactions shall provide an accessible alternative. |

## 10. Testing and Quality Assurance

| ID | Requirement |
|---|---|
| NFR-TEST-001 | Backend business logic shall be covered by unit tests. |
| NFR-TEST-002 | Critical API operations shall be covered by integration tests. |
| NFR-TEST-003 | Authentication and authorization shall be tested. |
| NFR-TEST-004 | Cross-tenant access attempts shall be tested. |
| NFR-TEST-005 | Database shard routing shall be tested. |
| NFR-TEST-006 | Frontend components shall be tested where appropriate. |
| NFR-TEST-007 | Critical user workflows shall have end-to-end tests. |
| NFR-TEST-008 | Automated tests shall execute through CI pipelines. |
| NFR-TEST-009 | Required tests shall pass before merging into dev. |
| NFR-TEST-010 | Regression tests shall cover resolved critical defects. |
| NFR-TEST-011 | Code coverage shall be measured and reported. |
| NFR-TEST-012 | Database backup and restoration shall be tested. |
| NFR-TEST-013 | Core frontend screens shall undergo visual verification. |
| NFR-TEST-014 | Security and vulnerability checks shall be performed. |
| NFR-TEST-015 | Performance tests shall be executed against a defined workload. |

### Preliminary Quality Targets

- 100 percent of required automated tests passing.
- At least 80 percent line coverage for core BLL services.
- All critical tenant-isolation tests passing.
- All critical authorization tests passing.
- No unresolved critical security vulnerabilities.
- Successful backup restoration demonstration.

Coverage targets do not replace meaningful test assertions.

## 11. Containerization

| ID | Requirement |
|---|---|
| NFR-DOC-001 | The backend shall be containerized using Docker. |
| NFR-DOC-002 | The frontend shall be containerized using Docker. |
| NFR-DOC-003 | Local infrastructure shall be managed using Docker Compose. |
| NFR-DOC-004 | Docker images shall use multi-stage builds where appropriate. |
| NFR-DOC-005 | Container images shall not contain embedded secrets. |
| NFR-DOC-006 | Database storage shall persist outside container lifecycles. |
| NFR-DOC-007 | Containers shall provide health checks where applicable. |
| NFR-DOC-008 | Container images shall be versioned and scanned. |
| NFR-DOC-009 | Application containers shall run without root privileges where supported. |

## 12. Continuous Integration and Deployment

| ID | Requirement |
|---|---|
| NFR-CI-001 | Documentation, backend, and frontend shall use separate GitHub repositories. |
| NFR-CI-002 | Repositories shall follow main, dev, and feature branch conventions. |
| NFR-CI-003 | Development tasks shall be tracked using GitHub Issues. |
| NFR-CI-004 | Application changes shall undergo automated build validation. |
| NFR-CI-005 | Automated tests shall execute before integration. |
| NFR-CI-006 | GitHub Actions shall automate CI/CD pipelines. |
| NFR-CI-007 | Successful application changes on dev shall trigger staging deployment. |
| NFR-CI-008 | Approved application merges into main shall trigger production deployment. |
| NFR-CI-009 | Deployment credentials shall use secure secret management. |
| NFR-CI-010 | Deployment failures shall be recorded. |
| NFR-CI-011 | Deployment rollback procedures shall be documented. |
| NFR-CI-012 | Deployable container images shall be versioned. |

## 13. Deployment and Infrastructure

| ID | Requirement |
|---|---|
| NFR-DEP-001 | The staging environment shall be deployed on Microsoft Azure. |
| NFR-DEP-002 | The production environment shall be deployed on Amazon Web Services. |
| NFR-DEP-003 | Development, staging, and production configurations shall be separated. |
| NFR-DEP-004 | Staging and production databases shall be independent. |
| NFR-DEP-005 | Production data shall not be copied into development without appropriate protection. |
| NFR-DEP-006 | Infrastructure services shall follow least-privilege access. |
| NFR-DEP-007 | Database services shall not be unnecessarily exposed to the public internet. |
| NFR-DEP-008 | Infrastructure costs shall be evaluated before provisioning. |
| NFR-DEP-009 | Database editions and cloud services shall comply with applicable licensing requirements. |

## 14. Logging and Observability

| ID | Requirement |
|---|---|
| NFR-OBS-001 | The backend shall support structured application logging. |
| NFR-OBS-002 | The system shall provide application health endpoints. |
| NFR-OBS-003 | The system shall record unexpected application errors. |
| NFR-OBS-004 | Logs shall include correlation identifiers where applicable. |
| NFR-OBS-005 | Tenant context shall be included in relevant logs. |
| NFR-OBS-006 | Sensitive information shall be excluded from logs. |
| NFR-OBS-007 | Application metrics shall be collected where practical. |
| NFR-OBS-008 | Backup and deployment failures shall be observable. |
| NFR-OBS-009 | Logging shall follow a defined retention policy. |

## 15. API Standards

| ID | Requirement |
|---|---|
| NFR-API-001 | The backend shall expose RESTful APIs. |
| NFR-API-002 | APIs shall use appropriate HTTP methods. |
| NFR-API-003 | APIs shall return appropriate HTTP status codes. |
| NFR-API-004 | API response and error structures shall be standardized. |
| NFR-API-005 | APIs shall be documented using OpenAPI. |
| NFR-API-006 | Scalar shall provide interactive API documentation. |
| NFR-API-007 | List endpoints shall support consistent pagination conventions. |
| NFR-API-008 | API versioning shall be supported where appropriate. |
| NFR-API-009 | HTTP 204 responses shall not contain a response body. |

## 16. Compatibility and Portability

| ID | Requirement |
|---|---|
| NFR-COMP-001 | The frontend shall support current major versions of Chrome, Edge, and Firefox. |
| NFR-COMP-002 | Application services shall support container-based deployment. |
| NFR-COMP-003 | Environment-specific configuration shall be externally configurable. |
| NFR-COMP-004 | Local development setup shall be reproducible. |
| NFR-COMP-005 | Cloud-specific dependencies shall be isolated where practical. |

## 17. Documentation and Engineering Process

| ID | Requirement |
|---|---|
| NFR-PROC-001 | Planning documentation shall precede application implementation. |
| NFR-PROC-002 | Planning documents shall be maintained in Markdown. |
| NFR-PROC-003 | The database ER diagram shall be reviewed before implementation. |
| NFR-PROC-004 | The database shall be implemented using EF Core Code First. |
| NFR-PROC-005 | UI storyboards and designs shall be created using Figma. |
| NFR-PROC-006 | Backend and frontend development shall be organized by feature. |
| NFR-PROC-007 | Testing shall occur throughout development. |
| NFR-PROC-008 | Architecture and technology decisions shall be documented. |
| NFR-PROC-009 | The final academic report shall include requirements, technologies, architecture, and implementation approaches. |
| NFR-PROC-010 | Free and open-source technologies shall be preferred when suitable. |

## 18. Verification Strategy

Non-functional requirements shall be verified through:

- Unit testing.
- Integration testing.
- End-to-end testing.
- Load testing.
- Security testing.
- Code coverage analysis.
- Static code analysis.
- Dependency vulnerability scanning.
- Container vulnerability scanning.
- Visual design verification.
- Database restoration testing.
- Deployment validation.
- Documentation review.

## 19. Requirement Status

The requirements in this document represent planned
system capabilities and quality targets.

A requirement shall only be marked as satisfied after
implementation and appropriate verification.

Unmet requirements and deferred enhancements shall be
documented in the final report.
