# Deployment Architecture

## 1. Objective

Provide independent development, staging and
production environments using containerization.

## 2. Environment Mapping

| Environment | Branch | Platform |
|---|---|---|
| Development | feature/* | Local computer |
| Staging | dev | Microsoft Azure |
| Production | main | Amazon Web Services |

## 3. Deployment Pipeline Diagram

```mermaid
flowchart TD
    F[Feature Branch] --> PR[Pull Request]
    PR --> CI[Build, Test and Security Checks]
    CI --> Q{All checks passed?}
    Q -->|No| FIX[Fix and retest]
    FIX --> CI
    Q -->|Yes| DEV[Merge into dev]
    DEV --> AZURE[Azure Staging]
    AZURE --> TEST[Staging Validation]
    TEST --> READY{Release approved?}
    READY -->|No| FIX
    READY -->|Yes| MAIN[Merge dev into main]
    MAIN --> RELEASE[Production quality checks]
    RELEASE --> AWS[AWS Production]
    AWS --> HEALTH[Post-deployment Smoke Tests]
```

## 4. Runtime Deployment Diagram

```mermaid
flowchart TD
    U[User Browser]
    U -->|HTTPS| RP[Reverse Proxy]

    subgraph Docker Environment
        RP --> FE[Next.js Container]
        FE --> API[ASP.NET Core Container]
        API --> SQL[SQL Server Container]

        SQL --> C[(Catalog)]
        SQL --> S1[(Shard 01)]
        SQL --> S2[(Shard 02)]
    end

    SQL --> V[Persistent Data Volume]
    SQL --> B[Protected Off-host Backup Storage]
```

## 5. Staging Environment

Azure staging will be used for:

- Integrated feature validation.
- End-to-end testing.
- Migration testing.
- Deployment verification.
- Pre-production demonstrations.

Only synthetic or approved test data will be used.

## 6. Production Environment

AWS production will host the validated application release.

Production deployment requires:

- Successful CI checks.
- Compatible frontend and backend versions.
- Reviewed database migrations.
- Protected deployment credentials.
- Backup and rollback procedures.
- Post-deployment health checks.

## 7. Initial Deployment Limitations

The initial deployment may host all application
containers on one virtual machine per environment.

This is a logical three-tier architecture with
co-located infrastructure for the academic release.

It does not provide physical tier separation
or high availability.

If physical tier separation is required,
additional infrastructure will be provisioned.

## 8. Security Requirements

- HTTPS communication.
- Private database access.
- Independent environment credentials.
- Network restrictions.
- Persistent database storage.
- Off-host backup storage.
- Least-privilege deployment permissions.

## 9. Scalability

Future improvements may include:

- Separate database servers.
- Additional application instances.
- Additional database shards.
- Distributed caching.
- Load balancing.
- Centralized monitoring.

These improvements are not required to demonstrate
the initial functional architecture.
