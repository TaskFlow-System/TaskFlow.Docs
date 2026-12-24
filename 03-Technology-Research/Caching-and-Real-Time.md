# Caching and Real-Time Communication Research

## 1. Objective

Improve TaskFlow performance and provide responsive
collaboration features without unnecessary complexity.

## 2. Technologies

| Technology | Purpose | Status |
|---|---|---|
| TanStack Query | Frontend API caching | Selected |
| IMemoryCache | Backend in-memory caching | Selected |
| IDistributedCache | Distributed cache abstraction | Candidate |
| Valkey | Distributed cache engine | Candidate |
| HybridCache | Multi-level caching | Candidate |
| SignalR | Real-time communication | Candidate |

## 3. Caching Strategy

TaskFlow will use caching for suitable read-heavy data:

- Task priorities.
- Project status definitions.
- Dashboard statistics.
- Frequently requested configuration data.

SQL Server remains the authoritative data source.

Caching must not be required for database consistency
or application correctness.

## 4. In-Memory Caching

IMemoryCache is suitable for the initial application
deployment with a single backend instance.

Advantages:

- Simple implementation.
- Low latency.
- No external infrastructure.
- Integration with ASP.NET Core.

Limitation:

Cached data is not shared across backend instances
and is lost when the application restarts.

## 5. Distributed Caching

Distributed caching allows multiple application
instances to share cached data.

Valkey will be evaluated because it is open-source
and uses a BSD license.

Compatibility with the selected .NET cache client
must be verified.

Distributed caching is optional for the initial release
but the architecture should allow its introduction.

## 6. Multi-Tenant Cache Isolation

Tenant-specific cache keys must include the tenant ID.

Example keys:

- tenant:{TenantId}:dashboard
- tenant:{TenantId}:project:{ProjectId}
- tenant:{TenantId}:task-priorities

User-specific responses must also include the
necessary user and authorization context.

Authentication tokens and critical authorization
decisions must not be stored in general data caches.

## 7. Cache Expiration and Invalidation

The application will use:

- Time-based expiration.
- Cache invalidation after successful data updates.
- Tenant-aware cache keys.
- Configurable expiration periods.

Initial expiration values will be determined
through performance and consistency testing.

## 8. Real-Time Communication

ASP.NET Core SignalR will be evaluated for:

- Task assignment notifications.
- Project updates.
- Kanban board updates.
- Comment notifications.
- Notification counters.

SignalR supports WebSockets and fallback transports.

Real-time events must be sent only after the relevant
database operation has successfully committed.

## 9. SignalR Security

Real-time connections must be authenticated.

The application must:

- Verify tenant membership before joining groups.
- Verify access to project-specific groups.
- Prevent cross-tenant message delivery.
- Revalidate access when reconnecting.
- Remove connections when access is revoked.
- Avoid sending unnecessary sensitive information.

SignalR groups must not replace authorization.

## 10. Notification Persistence

Notifications must be stored in the database.

SignalR provides instant delivery but does not
replace persistent notification records.

Users must be able to retrieve unread notifications
after reconnecting or logging in again.

## 11. Implementation Priority

The initial application will support:

- Persistent notifications.
- Standard REST API data retrieval.
- Frontend query caching.
- Basic backend caching where justified.

SignalR and distributed caching will be introduced
after the core functionality is stable and tested.

## 12. Testing Requirements

- Cache hit and miss behavior.
- Cache expiration.
- Cache invalidation after updates.
- Cross-tenant cache isolation.
- Database fallback when the cache is unavailable.
- Authorized real-time event delivery.
- Unauthorized group access rejection.

## 13. References

- https://learn.microsoft.com/en-us/aspnet/core/performance/caching/overview
- https://learn.microsoft.com/en-us/aspnet/core/performance/caching/hybrid
- https://valkey.io/topics/introduction/
- https://redis.io/legal/licenses/
- https://learn.microsoft.com/en-us/aspnet/core/signalr/introduction
- https://learn.microsoft.com/en-us/aspnet/core/signalr/groups
- https://tanstack.com/query/latest/docs/framework/react/overview
