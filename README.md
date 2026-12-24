
# TaskFlow

## Multi-Tenant Project & Team Management System

TaskFlow is a multi-tenant SaaS platform designed to help organizations manage projects, teams, tasks, workflows, and collaboration through a centralized and secure application.

## Project Objectives

- Provide a centralized project management platform.
- Support multiple organizations through multi-tenancy.
- Ensure secure authentication and authorization.
- Implement Role-Based Access Control (RBAC).
- Maintain tenant data isolation.
- Support database scalability through sharding.
- Ensure data protection through backup and recovery.
- Follow professional software engineering practices.
- Automate testing, integration, and deployment.

## System Architecture

TaskFlow follows a three-tier architecture:

1. Presentation Tier: Next.js frontend.
2. Application Tier: ASP.NET Core backend.
3. Data Tier: SQL Server databases.

The backend is internally organized into:

- API Layer
- Business Logic Layer (BLL)
- Data Access Layer (DAL)

## Technology Stack

| Category | Technology |
|---|---|
| Frontend | Next.js, TypeScript |
| Styling | Tailwind CSS |
| UI/UX | Figma |
| Backend | ASP.NET Core, .NET 11 |
| Database | SQL Server |
| ORM | Entity Framework Core Code First |
| Authentication | ASP.NET Core Identity |
| Authorization | RBAC and permission-based policies |
| Multi-Tenancy | Tenant-based data isolation |
| Scalability | Database Sharding |
| API Documentation | OpenAPI and Scalar |
| Containerization | Docker and Docker Compose |
| Backend Testing | xUnit, Moq |
| Frontend Testing | Vitest, Playwright |
| Version Control | Git and GitHub |
| Project Management | GitHub Projects and Issues |
| CI/CD | GitHub Actions |
| Staging | Microsoft Azure |
| Production | Amazon Web Services |
| Disaster Recovery | Full and Differential Backups |

The technology stack is provisional until the technology research phase is completed.

## Repositories

The project is organized into three independent repositories:

- TaskFlow.Docs
- TaskFlow.Backend
- TaskFlow.Frontend

## Development Methodology

TaskFlow follows an Agile, feature-based development methodology.

Each feature is planned, documented, implemented, tested, reviewed, and integrated through GitHub Issues and pull requests.

## Documentation

| Directory | Description |
|---|---|
| 01-Project-Initiation | Project vision and overview |
| 02-Requirements | System and user requirements |
| 03-Technology-Research | Technology research and evaluation |
| 04-Architecture | System architecture |
| 05-Database-Design | Database schema and ER diagrams |
| 06-Authentication | Authentication design |
| 07-Authorization | Roles and permissions |
| 08-Multi-Tenancy | Tenant isolation strategy |
| 09-Sharding | Database sharding strategy |
| 10-UI-UX | Figma designs and storyboards |
| 11-Testing | Testing strategies and results |
| 12-Docker | Containerization strategy |
| 13-CI-CD | Automated integration and deployment |
| 14-Deployment | Azure and AWS infrastructure |
| 15-Backup-Recovery | Backup and restoration strategies |
| 16-Monitoring | Logging and monitoring |
| 17-Security | Security policies and practices |
| 18-Project-Planning | Development workflow and roadmap |
| 19-Architecture-Decisions | Architecture Decision Records |
| 20-Final-Report | Final academic report |
| Assets | Diagrams and visual resources |

## Project Status

Currently in the Project Initiation phase.

## Author

Bilal Harb
