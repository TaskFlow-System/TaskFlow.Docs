# ADR-005: Containerized Multi-Cloud Deployment

## Status

Proposed pending cloud account validation.

## Context

TaskFlow requires GitHub CI/CD, Azure staging
and AWS production deployment.

The project has limited financial resources.

## Alternatives

- Manual deployment.
- Managed application hosting.
- Kubernetes.
- Containerized virtual machine deployment.

## Decision

Use Docker and Docker Compose for application packaging.

Use GitHub Actions for continuous integration
and continuous deployment.

The dev branch targets Azure staging.

The main branch targets AWS production.

Initially deploy one virtual machine per environment.

## Rationale

- Satisfies the academic deployment requirements.
- Consistent environments across cloud providers.
- Reduced operational complexity.
- Supports reproducible deployment.

## Consequences

Positive:

- Automated testing and deployment.
- Portable application containers.

Negative:

- Requires virtual machine administration.
- Infrastructure costs depend on cloud usage.
- Initial deployment has limited high availability.

Exact cloud services and instance sizes must be
confirmed before provisioning.
