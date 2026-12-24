# Testing and Quality Assurance Research

## 1. Objective

Ensure TaskFlow is reliable, secure and maintainable
through continuous testing during development.

Testing is part of every feature implementation.

## 2. Selected Testing Technologies

| Technology | Purpose |
|---|---|
| xUnit | Backend unit testing |
| Coverlet | Backend code coverage |
| WebApplicationFactory | API integration testing |
| Testcontainers | Database integration testing |
| Vitest | Frontend unit testing |
| React Testing Library | Component testing |
| Playwright | End-to-end testing |
| Scalar | Manual API exploration |

Compatible stable package versions will be selected
during project initialization.

## 3. Unit Testing

Unit tests verify individual components independently.

Backend unit tests will focus on:

- Business rules.
- Service methods.
- Input validation.
- Permission evaluation.
- Task assignment rules.
- Tenant membership restrictions.
- Error handling.

Repository interfaces can be replaced with test doubles
to isolate business logic.

## 4. Integration Testing

Integration tests verify communication between components.

They will cover:

- API endpoints.
- Authentication and authorization.
- EF Core repositories.
- SQL Server constraints.
- Database transactions.
- Tenant-to-shard routing.
- Database migrations.

WebApplicationFactory will host the API during testing.

Testcontainers will provide isolated SQL Server
test environments.

Integration tests must never use production databases.

## 5. Frontend Testing

Vitest and React Testing Library will test:

- Reusable components.
- Form validation.
- Conditional rendering.
- Loading and error states.
- User interactions.
- Permission-based interface behavior.

Frontend permission tests do not replace
backend authorization testing.

## 6. End-to-End Testing

Playwright will test complete application workflows.

Critical scenarios:

1. User registration and login.
2. Creating an organization.
3. Inviting a team member.
4. Accepting an invitation.
5. Creating a project.
6. Creating and assigning tasks.
7. Updating task status.
8. Switching between tenants.
9. Rejecting unauthorized access.
10. Logging out.

## 7. Multi-Tenant Testing

The system must verify:

- Isolation between tenants sharing the same shard.
- Isolation between tenants on different shards.
- Rejection of unauthorized tenant identifiers.
- Prevention of cross-tenant reads and writes.
- Correct tenant-to-shard mapping.
- Tenant-specific permission enforcement.

## 8. Performance Testing

Proposed performance targets:

- Support 20 concurrent users.
- Support a test dataset of 10,000 tasks.
- Standard API response time below 500 ms at p95.

A load testing tool such as k6 will be evaluated.

These targets must be measured before being
reported as achieved.

## 9. Backup and Recovery Testing

Tests will verify:

- Full backup creation.
- Differential backup creation.
- Successful database restoration.
- Catalog and shard recovery consistency.
- Recovery time and recovery point objectives.

## 10. Testing Project Structure

Backend:

- TaskFlow.UnitTests
- TaskFlow.IntegrationTests

Frontend:

- Component and unit test files.
- End-to-end test directory.

Test code will be maintained in the corresponding
backend or frontend repository.

## 11. Quality Gates

Before merging a feature into dev:

- Application builds successfully.
- All mandatory automated tests pass.
- No unresolved critical security defects.
- Feature acceptance criteria are satisfied.
- Documentation is updated where necessary.

The target for BLL line coverage is at least 80%.

Critical authentication and tenant isolation scenarios
must be tested regardless of coverage percentage.

## 12. Continuous Testing

Tests will run:

- During feature development.
- Before opening pull requests.
- On GitHub pull requests targeting dev or main.
- Before deployment.
- During post-deployment smoke testing.

A failed mandatory test must prevent deployment.

## 13. Test Evidence

The project will retain:

- Automated test results.
- Coverage reports.
- CI workflow results.
- Performance test results.
- Backup restoration evidence.
- Defect reports.

## 14. Official References

- https://xunit.net/docs/getting-started/v3/getting-started
- https://learn.microsoft.com/en-us/aspnet/core/test/integration-tests
- https://learn.microsoft.com/en-us/ef/core/testing/choosing-a-testing-strategy
- https://dotnet.testcontainers.org/modules/mssql/
- https://github.com/coverlet-coverage/coverlet
- https://nextjs.org/docs/app/guides/testing/vitest
- https://nextjs.org/docs/app/guides/testing/playwright
