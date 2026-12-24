# DevOps and CI/CD Technology Research

## 1. Objective

Automate application building, testing and deployment
using a secure and reproducible development workflow.

## 2. Selected Technologies

| Technology | Purpose |
|---|---|
| Git | Version control |
| GitHub | Source code hosting |
| GitHub Issues | Feature and defect tracking |
| GitHub Projects | Project planning |
| GitHub Actions | CI/CD automation |
| Docker | Containerization |
| Docker Compose | Multi-container orchestration |
| Azure | Staging environment |
| AWS | Production environment |
| OpenID Connect | Cloud deployment authentication |

GitHub Container Registry will be evaluated for
container image storage.

## 3. Repository Strategy

TaskFlow will maintain three repositories:

- TaskFlow.Docs
- TaskFlow.Backend
- TaskFlow.Frontend

Each repository will maintain its own relevant
source files, version history and workflows.

## 4. Branching Strategy

Main branches:

- main: Stable production releases.
- dev: Integrated development and staging.
- feature/*: Individual features.
- fix/*: Bug fixes.
- hotfix/*: Urgent production fixes.

Features must be merged through pull requests.

Direct changes to main must be avoided.

## 5. Continuous Integration

Continuous Integration automatically validates changes.

Backend pipeline:

1. Restore NuGet dependencies.
2. Build the solution.
3. Execute unit tests.
4. Execute integration tests.
5. Generate coverage reports.
6. Scan dependencies.
7. Build the application container image.

Frontend pipeline:

1. Install locked dependencies.
2. Run linting.
3. Run TypeScript checks.
4. Run unit and component tests.
5. Build the application.
6. Execute required end-to-end tests.

Failed mandatory checks must stop the pipeline.

## 6. Continuous Deployment

Deployment environments:

| Environment | Branch | Platform |
|---|---|---|
| Local development | feature/* | Developer computer |
| Staging | dev | Microsoft Azure |
| Production | main | Amazon Web Services |

A successful push to dev will trigger staging deployment.

Merging dev into main will trigger production CI/CD.

Production deployment must continue only if all
mandatory validation steps succeed.

## 7. Cross-Repository Release Management

Backend and frontend are separate repositories.

A release must identify compatible versions of both
applications.

Container image identifiers and source commit hashes
will be recorded to support reproducible deployments.

A production release must correspond to versions
validated together in staging.

## 8. Docker

Docker will package applications and their runtime
dependencies into portable containers.

Advantages:

- Consistent development environments.
- Reproducible application builds.
- Simplified deployment.
- Dependency isolation.
- Easier integration testing.

Official base images will be used.

Multi-stage Docker builds will reduce unnecessary
runtime dependencies and image size.

## 9. Docker Compose

Docker Compose will coordinate local services:

- Next.js frontend.
- ASP.NET Core backend.
- SQL Server.
- Optional distributed cache.

The SQL Server instance may initially contain
the catalog database and both shard databases.

Persistent volumes will preserve database files.

Database volumes are not a replacement for backups.

Health checks will verify service readiness.

## 10. Container Security

The application must:

- Use trusted and patched base images.
- Run as a non-root user where supported.
- Avoid embedding secrets in images.
- Restrict unnecessary network access.
- Scan images for vulnerabilities.
- Persist and protect authentication keys.
- Use versioned image identifiers.

SQL Server production containers must use an
appropriately licensed edition, such as Express.

Developer edition is for non-production use only.

## 11. Database Deployment

EF Core migrations will be committed to source control.

Deployment will:

1. Create or verify a database backup.
2. Apply reviewed catalog migrations.
3. Apply reviewed migrations to every shard.
4. Verify schema consistency.
5. Deploy compatible application versions.
6. Run health checks and smoke tests.

Migrations must not run concurrently from
multiple application instances.

## 12. Deployment Authentication

GitHub Actions should authenticate to Azure and AWS
using OpenID Connect where supported.

Short-lived deployment credentials are preferred
over permanently stored cloud access keys.

Cloud permissions must follow least privilege.

Production deployment credentials must be restricted
to approved production workflows and branches.

## 13. Secrets Management

Sensitive information includes:

- Database connection strings.
- Authentication keys.
- Email provider credentials.
- Deployment credentials.

Secrets must not be committed to GitHub.

Development, staging and production must maintain
independent configuration and secrets.

## 14. Rollback Strategy

Previously validated application images will be retained.

If a release fails:

- Stop the affected deployment.
- Review deployment logs.
- Restore a compatible previous application version.
- Recover the database when necessary.
- Verify application health.
- Record the incident.

Database rollback requires separate planning because
schema changes may not be safely reversible.

## 15. Branch Protection and Quality Gates

Where supported by the GitHub plan:

- Require pull requests.
- Require successful status checks.
- Prevent force pushes.
- Protect production branches.

If automated branch protection is unavailable,
the developer must manually enforce the merge checklist.

Deployment workflows must independently reject
failed builds and tests.

## 16. Monitoring and Deployment Evidence

The project will record:

- Workflow execution results.
- Test reports.
- Container image versions.
- Deployment history.
- Health check results.
- Release and rollback information.

## 17. Official References

- https://docs.github.com/en/actions
- https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax
- https://docs.github.com/en/actions/concepts/security/openid-connect
- https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches
- https://docs.docker.com/compose/
- https://docs.docker.com/build/building/multi-stage/
- https://docs.docker.com/compose/how-tos/use-secrets/
- https://learn.microsoft.com/en-us/sql/linux/configure/environment-variables
