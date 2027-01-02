# OpenMetadata Integration Architecture

**Project:** Enterprise Energy Data Platform  
**Metadata catalogue:** OpenMetadata 2.1.0  
**Source database:** PostgreSQL 14

## 1. Overview

OpenMetadata is deployed locally as a metadata-management layer alongside the existing PostgreSQL-based Enterprise Energy Data Platform.

The integration discovers and catalogs database metadata. It does not replace PostgreSQL, alter the application's ingestion framework, or move operational records into the OpenMetadata metadata database.

## 2. Logical architecture

```text
Windows host
│
├── PostgreSQL 14
│   └── energy_platform
│       ├── staging
│       │   ├── assets
│       │   ├── customers
│       │   ├── meter_readings
│       │   └── weather_observations
│       ├── audit
│       │   ├── ingestion_runs
│       │   └── pipeline_watermarks
│       └── public
│
└── Docker Compose environment
    ├── OpenMetadata server
    ├── OpenMetadata ingestion service
    ├── OpenMetadata metadata PostgreSQL
    └── Elasticsearch
             │
             └── PostgreSQL metadata connector
                  → database/schema/table/column metadata
```

The OpenMetadata ingestion service connects to the host PostgreSQL instance using the Docker host gateway name `host.docker.internal` and PostgreSQL port `5432`.

The metadata database used internally by OpenMetadata is separate from the project's `energy_platform` database. Its PostgreSQL service port is not published on the Windows host, avoiding a host-port conflict.

The Docker Compose deployment, its five services, startup dependencies, published ports, persistent storage, and environment-file boundary are documented in [OpenMetadata Docker Deployment](../deployment/openmetadata-docker-deployment.md).

## 3. Database connection

The OpenMetadata database service was configured with:

| Setting | Value |
|---|---|
| Service name | `Enterprise_Energy_Platform` |
| Connector | PostgreSQL |
| Host | `host.docker.internal` |
| Port | `5432` |
| Database | `energy_platform` |
| User | `energy_user` |
| Authentication | Basic authentication |

The PostgreSQL host-based authentication configuration was updated with a narrowly scoped rule allowing the OpenMetadata Docker network to connect to the specified database as the specified user. The exact local network range and credentials are intentionally not published in this repository.

Connectivity from the ingestion container was tested successfully.

## 4. Ingestion scope and results

The ingestion workflow included:

- Database filter: include `energy_platform`.
- Schema filter: include `staging`, `audit`, and `public`.
- Table ingestion: all tables.
- Stored procedures: excluded.

The database contains the two project schemas `staging` and `audit`, as well as PostgreSQL's standard `public` schema. The six project tables (40 columns) are distributed across `staging` and `audit`; the `public` schema contains no project tables. The current OpenMetadata Explorer view displays the two project schemas. An earlier discovery result counted three schemas, including `public`.

| Project asset | Count |
|---|---:|
| Database | 1 |
| Project schemas | 2 (`staging`, `audit`) |
| Project tables | 6 |
| Columns | 40 |
| Active tables | 4 |
| Reserved, currently empty tables | 2 |

Metadata and Lineage ingestion succeeded. The optional Usage Agent failed because the `pg_stat_statements` relation required by its query was not available in the source PostgreSQL instance. This prevented usage/query-history collection; it did not invalidate the successful metadata discovery and lineage ingestion. Usage ingestion is deferred, and database privileges or server configuration were not broadened solely to enable it.

## 5. Evidence screenshots

The repository includes screenshots of the registered PostgreSQL database service and the initial metadata/governance configuration:

- [PostgreSQL database service](../screenshots/PostgreSQL%20database%20service.png)
- [Metadata ingestion results](../screenshots/Metadata%20ingestion%20results.png)
- [Metering domain](../screenshots/Metering%20domain.png)
- [Meter readings governance](../screenshots/Meter%20readings%20governance.png)

## 6. Security and operational considerations

- Keep database credentials and administrator passwords outside source control.
- Do not publish local `.env` files, database dumps, Docker volumes, or PostgreSQL data directories.
- Keep PostgreSQL network access restricted to the required database, account, and Docker network.
- Treat the OpenMetadata metadata database as separate infrastructure with its own backup and access-control requirements.
- Review connector permissions before enabling optional usage or query-history collection.
- Do not expose the local OpenMetadata instance publicly without appropriate authentication, network controls, TLS, and operational hardening.

## 7. Scope and limitations

This is a local development and portfolio implementation. It demonstrates metadata discovery and initial governance configuration; it is not a production deployment blueprint.

The current catalogue contains metadata for the existing PostgreSQL database. It does not yet demonstrate complete end-to-end lineage across every ingestion transformation, report, or downstream data product.

The current governance configuration assigns domains, owners, and Confidential classification to the four active tables. Tier assignments are present for the two active staging tables; the two audit tables remain un-tiered pending a defined criticality policy. The two reserved empty tables remain unassigned until they contain active data and their ownership and business meaning are established. Observability currently reports data-quality/asset-health coverage for 0 of 6 catalogued tables; this means no tables are covered by configured quality/health checks, not that all six tables are unhealthy.

For the governance procedure and current table-level status, see:

- [OpenMetadata Governance Setup](../governance/openmetadata-governance-setup.md)
- [Governance Status](../governance/governance-status.md)
