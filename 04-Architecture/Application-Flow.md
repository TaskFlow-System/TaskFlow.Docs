# Application Request and Authentication Flows

## 1. General API Request Flow

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant API
    participant BLL
    participant DAL
    participant Database

    User->>Frontend: Perform action
    Frontend->>API: Send HTTPS request
    API->>API: Authenticate request
    API->>BLL: Execute service operation
    BLL->>BLL: Validate business rules
    BLL->>DAL: Execute authorized data operation
    DAL->>Database: Query or update data
    Database-->>DAL: Database result
    DAL-->>BLL: Operation result
    BLL-->>API: DTO and application result
    API-->>Frontend: HTTP response
    Frontend-->>User: Display result
```

## 2. Authentication Flow

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Auth as Authentication Service
    participant Catalog as Catalog Database

    User->>Frontend: Start sign-in
    Frontend->>Auth: Initiate authentication flow
    User->>Auth: Authenticate
    Auth->>Catalog: Validate identity and account
    Catalog-->>Auth: Account information

    alt Authentication successful
        Auth-->>Frontend: Complete secure session exchange
        Frontend-->>User: Authenticated application
    else Authentication failed
        Auth->>Catalog: Record security event
        Auth-->>Frontend: Authentication failure
        Frontend-->>User: Display error
    end
```

The detailed token exchange will be finalized after
authentication library validation.

## 3. Tenant-Aware Authorization Flow

```mermaid
flowchart TD
    A[Incoming protected request]
    A --> B{Valid identity and session?}
    B -->|No| X[401 Unauthorized]
    B -->|Yes| C{Valid tenant membership?}
    C -->|No| Y[403 Forbidden]
    C -->|Yes| D{Required permission granted?}
    D -->|No| Y
    D -->|Yes| E[Resolve tenant shard]
    E --> F[Load tenant-scoped resource]
    F --> G{Resource access authorized?}
    G -->|No| Z[Reject request]
    G -->|Yes| H[Execute business operation]
    H --> I[Persist changes and audit record]
    I --> J[Return response]
```

## 4. Cross-Tenant Protection

A user may belong to multiple organizations.

The currently selected tenant must be validated
against trusted membership data.

A permission granted in one tenant must never
authorize operations in another tenant.

## 5. Error Handling

The application will provide consistent HTTP responses.

| Status Code | Meaning |
|---|---|
| 200 | Successful request |
| 201 | Resource created |
| 204 | Successful response without content |
| 400 | Invalid request |
| 401 | Authentication required or invalid |
| 403 | Access forbidden |
| 404 | Resource not found |
| 409 | Resource conflict |
| 429 | Too many requests |
| 500 | Unexpected server error |

A 404 response may be used to avoid revealing
the existence of inaccessible resources.

Internal exception details must not be exposed
to production users.
