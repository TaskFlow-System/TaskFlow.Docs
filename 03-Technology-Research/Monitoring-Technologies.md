# Monitoring and Logging Technology Research

## 1. Objective

Provide visibility into TaskFlow availability,
performance, failures, security and user activities.

## 2. Technologies

| Technology | Purpose | Status |
|---|---|---|
| ILogger | Application logging | Selected |
| Serilog | Structured logging | Candidate |
| ASP.NET Core Health Checks | Service availability | Selected |
| SQL Server ActivityLogs | Application auditing | Selected |
| OpenTelemetry | Observability instrumentation | Candidate |
| Prometheus | Metrics collection | Optional |
| Grafana | Monitoring dashboards | Optional |
| Azure Monitor | Staging infrastructure monitoring | Candidate |
| Amazon CloudWatch | Production monitoring | Candidate |

## 3. Application Logging

The application will record:

- Application startup and shutdown.
- API request failures.
- Unhandled exceptions.
- Database connection failures.
- Shard routing failures.
- Authentication failures.
- Deployment-related events.

Structured logging will make events easier
to search, filter and analyze.

## 4. Log Levels

- Debug.
- Information.
- Warning.
- Error.
- Critical.

Production logging must avoid unnecessary
debug information and sensitive data.

## 5. Application Audit Logging

An ActivityLogs entity will record auditable
business operations.

Proposed audit information:

- ActivityLogId.
- TenantId.
- UserId.
- Action.
- EntityName.
- EntityId.
- Description.
- OldValues.
- NewValues.
- TimestampUtc.
- CorrelationId.

Sensitive values must be excluded or redacted.

## 6. Auditable Activities

The system will record:

- Tenant creation and modification.
- Member invitations and removal.
- Role and permission changes.
- Team creation and modification.
- Project creation and modification.
- Task creation, assignment and status changes.
- Deletion and archival operations.
- Administrative and sensitive access operations.

Successful business mutations and their audit records
should be committed consistently within the same
database transaction when possible.

Failed security actions require separate event logging.

## 7. Security Event Monitoring

Security events will include:

- Failed login attempts.
- Account lockouts.
- Password changes.
- Session revocation.
- Refresh token reuse detection.
- Unauthorized access attempts.
- Suspicious cross-tenant requests.

Security events must be monitored and reviewed.

## 8. Application Health Checks

Proposed endpoints:

- /health/live
- /health/ready

Health monitoring will verify:

- Application availability.
- Catalog database connectivity.
- Shard database connectivity.
- Critical dependency availability.

Public health responses must not expose sensitive
infrastructure details.

Detailed health information is restricted
to authorized administrators.

## 9. Observability

OpenTelemetry will be evaluated for:

- Logs.
- Metrics.
- Distributed traces.

Important metrics:

- API response time.
- Request count.
- Error rate.
- CPU and memory usage.
- Database connectivity.
- Backup success and failure.

## 10. Alerting

Alerts should notify administrators about:

- Application unavailability.
- Database or shard failures.
- Repeated authentication failures.
- Critical application exceptions.
- Failed backups.
- High resource consumption.

## 11. Data Protection

Logs must not contain:

- Plaintext passwords.
- Authentication tokens.
- Connection strings.
- Secret keys.
- Verification codes.

Audit records must be protected from
unauthorized modification and deletion.

Log retention policies will be defined separately
from database backup retention.

## 12. Monitoring Implementation Priority

Initial implementation:

- Structured application logs.
- Database audit records.
- Security event logs.
- Basic health checks.
- Backup monitoring.

Advanced observability dashboards will be
introduced if time and infrastructure permit.

## 13. References

- https://learn.microsoft.com/en-us/dotnet/core/diagnostics/observability-with-otel
- https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/health-checks
- https://github.com/serilog/serilog-aspnetcore
- https://opentelemetry.io/
- https://prometheus.io/
- https://grafana.com/
