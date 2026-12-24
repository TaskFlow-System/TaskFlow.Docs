# ADR-003: Authentication and Authorization

## Status

Proposed for technical validation.

## Context

TaskFlow requires secure authentication,
session management and tenant-aware RBAC.

## Alternatives

- Custom authentication implementation.
- ASP.NET Core Identity with a standards-based token server.
- External identity provider.

## Decision

Use ASP.NET Core Identity for account management.

Evaluate OpenIddict for OAuth 2.0 and OpenID Connect.

Implement permission-based and resource-based
authorization in addition to tenant-scoped RBAC.

Use secure server-managed browser sessions.

## Rationale

- Avoid unnecessary implementation of security primitives.
- Supports advanced authentication requirements.
- Allows custom tenant roles and permissions.
- Provides reusable authorization mechanisms.

## Consequences

Positive:

- Improved security and separation of responsibilities.
- Centralized account management.

Negative:

- Increased authentication configuration complexity.
- Requires careful session and token lifecycle management.

OpenIddict adoption requires integration testing
before this decision is finalized.
