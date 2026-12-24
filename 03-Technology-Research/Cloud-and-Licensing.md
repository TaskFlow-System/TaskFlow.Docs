# Cloud Infrastructure and Licensing Research

## 1. Objective

Deploy TaskFlow using affordable, secure and
reproducible cloud infrastructure.

Microsoft Azure will host staging.

Amazon Web Services will host production.

## 2. Azure Staging Services

| Service | Purpose |
|---|---|
| Azure Virtual Machines | Application hosting |
| Azure Virtual Network | Network isolation |
| Azure Managed Disks | Persistent storage |
| Azure Blob Storage | Off-host database backups |
| Azure Monitor | Infrastructure monitoring |
| Azure VM Run Command | Candidate deployment mechanism |

## 3. AWS Production Services

| Service | Purpose |
|---|---|
| Amazon EC2 | Application hosting |
| Amazon VPC | Network isolation |
| Amazon EBS | Persistent storage |
| Amazon S3 | Off-host database backups |
| Amazon CloudWatch | Infrastructure monitoring |
| AWS IAM | Identity and access management |
| AWS Systems Manager | Candidate deployment mechanism |

## 4. Deployment Architecture

The initial deployment will use one Linux virtual
machine per environment.

Docker Compose will run:

- HTTPS reverse proxy.
- Next.js frontend.
- ASP.NET Core backend.
- SQL Server 2025 Express.
- Optional distributed cache.

Caddy will be evaluated as the HTTPS reverse proxy.

## 5. Virtual Machine Requirements

Proposed initial specifications:

- x86-64 CPU architecture.
- 2 virtual CPU cores.
- 8 GB RAM.
- Persistent storage sized for data and backups.
- Supported Linux operating system.

Candidate instances:

- Azure Standard_B2s_v2.
- AWS m7i-flex.large.

Final instance selection depends on available credits,
regional availability, pricing and performance testing.

ARM instances must not be selected for the native
SQL Server Linux container.

## 6. Database Deployment

Each environment will contain:

- TaskFlow_Catalog.
- TaskFlow_Shard_01.
- TaskFlow_Shard_02.

The initial deployment may host all three databases
within one SQL Server instance.

This demonstrates logical horizontal sharding
but does not provide physical server isolation
or high availability.

The architecture must allow shards to be moved
to independent database servers later.

## 7. Database Hosting Alternatives

The following managed services were considered:

- Azure SQL Database.
- Amazon RDS for SQL Server.

Self-managed SQL Server on virtual machines
is preferred for the initial academic deployment.

Reasons:

- Full control over SQL Server configuration.
- Native full and differential backup implementation.
- Consistent Docker deployment on both clouds.
- Ability to demonstrate database administration.

This approach requires manual infrastructure
maintenance, updates and backup scheduling.

## 8. Environment Isolation

Staging and production must have separate:

- Databases.
- Network configurations.
- Deployment permissions.
- Authentication keys.
- Secrets.
- Backup locations.

Staging must not access production data.

## 9. Licensing Considerations

| Technology | Licensing or cost consideration |
|---|---|
| .NET and ASP.NET Core | Open-source |
| EF Core | Open-source |
| Next.js and React | Open-source |
| SQL Server Express | Free database edition with limits |
| SQL Server Developer | Non-production use only |
| Docker Desktop | Free for eligible educational use |
| GitHub Actions | Plan-based usage allowance |
| OpenIddict | Apache 2.0 license |
| Valkey | BSD license |
| AutoMapper | License eligibility must be reviewed |
| Figma | Plan-based limitations |
| Azure and AWS | Usage-based cloud services |

Open-source software does not imply free hosting.

Licenses for installed dependency versions must
be verified before release.

## 10. Student Benefits

Azure for Students offers eligible students
100 USD in Azure credits for 12 months.

Eligible new AWS customers can receive 100 USD
in initial credits and earn up to 100 USD more.

AWS Free plan availability is temporary.

The project must verify account eligibility,
available services and remaining credits.

The AWS deployment is initially an academic
production demonstration, not a commitment
to indefinite commercial hosting.

## 11. Cost Management

Cloud costs may include:

- Virtual machine runtime.
- Persistent storage.
- Public IP addresses.
- Network traffic.
- Backup storage.
- Monitoring and logging.
- Domain registration if required.

Cost-control strategy:

- Configure budget alerts.
- Monitor credit consumption.
- Deallocate staging compute when not needed.
- Delete unused resources.
- Limit unnecessary log ingestion.
- Avoid unnecessary managed services.
- Keep backups before removing infrastructure.

Budget alerts are not guaranteed spending limits.

Actual regional costs must be calculated before
provisioning cloud resources.

## 12. Backup Storage

Azure staging backups will use a protected
Azure storage location.

AWS production backups will use a protected
Amazon S3 storage location.

Backups must be encrypted, access-restricted
and stored separately from database files.

Retention must preserve the full backup needed
by every retained differential backup.

## 13. References

- https://azure.microsoft.com/en-us/free/students
- https://aws.amazon.com/free/
- https://azure.microsoft.com/en-us/pricing/calculator/
- https://calculator.aws/
- https://learn.microsoft.com/en-us/sql/linux/install-upgrade/setup
- https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/general-purpose/bsv2-series
- https://aws.amazon.com/ec2/instance-types/m7i/
- https://docs.docker.com/subscription-billing/desktop-license/
- https://docs.github.com/en/billing/
- https://caddyserver.com/docs/automatic-https
