# ADR-004: Continuous Testing Strategy

## Status

Accepted.

## Context

The application must be tested throughout development.

Untested or failing features must not be deployed.

## Alternatives

- Manual testing only.
- Testing after implementation.
- Continuous automated and manual testing.

## Decision

Implement continuous testing using:

- xUnit.
- WebApplicationFactory.
- Testcontainers.
- Vitest.
- React Testing Library.
- Playwright.

Execute mandatory automated tests during CI.

## Rationale

- Detect defects early.
- Prevent regressions.
- Validate business rules and tenant isolation.
- Improve release confidence.

## Consequences

Positive:

- Reliable and maintainable features.
- Reproducible testing evidence.

Negative:

- Additional development effort.
- CI execution time and resource consumption.
