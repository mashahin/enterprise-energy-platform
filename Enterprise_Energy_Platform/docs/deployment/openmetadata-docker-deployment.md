# OpenMetadata Docker Deployment

**Project:** Enterprise Energy Data Platform  
**OpenMetadata:** 2.1.0  
**Deployment method:** Docker Compose on Windows with Docker Desktop  
**Status:** Local development / portfolio environment

## 1. Purpose and deployment boundary

OpenMetadata is deployed as a supporting metadata-management service for the Enterprise Energy Data Platform. It discovers and catalogs metadata from the project's existing PostgreSQL database; it does not replace the application database or the Python ingestion pipelines.

The deployment contains two distinct PostgreSQL environments:

1. **Project PostgreSQL 14 on the Windows host** — stores the `energy_platform` database and its `staging` and `audit` schemas.
2. **OpenMetadata's internal PostgreSQL service in Docker** — stores metadata-platform and related service state used by the OpenMetadata deployment.

These databases have different purposes and must not be confused. The internal database is not a copy of the project's energy data.

## 2. Deployment location and configuration

The Docker Compose deployment is maintained separately from the Python project.

Example local layout:

```text
C:\Users\DAD\Desktop\
├── openmetadata-docker\
│   └── docker-compose-postgres.yml
└── Enterprise_Energy_Platform_Milestone_3\
    └── Enterprise_Energy_Platform\
        └── .env
```

The OpenMetadata Compose directory does **not** currently contain its own `.env` file.

The `.env` file under `Enterprise_Energy_Platform\` belongs to the Python/PostgreSQL project. Docker Compose does not automatically load that file when the Compose command is run from the separate `openmetadata-docker\` directory. The two configuration scopes are independent.

The Compose YAML uses environment-variable substitutions with defaults. In the current setup, Compose therefore resolves those values from the process environment when supplied and otherwise uses the defaults declared in the YAML. This guide intentionally does not reproduce credentials, passwords, encryption keys, or other secret values.

**Security note:** A dedicated `.env` file in the OpenMetadata deployment directory, excluded from version control, is a recommended future improvement for deployment-specific secrets and configuration. Do not copy the Python project's `.env` into the OpenMetadata directory without first checking that its variables are intended for the Compose deployment. Do not commit either file.

## 3. Container architecture

The Compose configuration defines five services:

| Service | Role |
|---|---|
| `postgresql` | Internal PostgreSQL database for OpenMetadata platform state |
| `elasticsearch` | Search and indexing backend |
| `execute-migrate-all` | One-shot database migration job run during startup |
| `openmetadata-server` | OpenMetadata application and API |
| `ingestion` | Airflow-based ingestion service for metadata workflows |

The OpenMetadata server and ingestion service use the OpenMetadata 2.1.0 image line. The internal PostgreSQL image is also versioned for the 2.1.0 deployment; the Elasticsearch image is 9.3.0.

### Startup dependencies

The Compose configuration establishes a startup sequence rather than starting every component independently:

1. The internal PostgreSQL and Elasticsearch services start and report healthy.
2. The migration service waits for those dependencies and applies the required migrations.
3. The OpenMetadata server waits for migration completion.
4. The ingestion/Airflow service runs as part of the same Compose deployment.

This dependency structure helps prevent the application server from starting before its metadata database has been initialized.

## 4. Network and published ports

The services communicate over the Compose application network, named `app_net` in the YAML. The configured Docker subnet is `172.16.240.0/24`.

The Compose file publishes these service ports on the Docker host:

| Component | Host port | Purpose |
|---|---:|---|
| OpenMetadata UI / API | `8585` | Browser access to OpenMetadata |
| OpenMetadata server port | `8586` | Additional server/API port |
| Airflow | `8080` | Ingestion workflow interface |
| Elasticsearch HTTP | `9200` | Search service endpoint |
| Elasticsearch transport | `9300` | Elasticsearch node transport |

The internal PostgreSQL service port is not published to the Windows host in this configuration. Avoid exposing internal service ports or administrative interfaces beyond what is needed for local development.

The OpenMetadata web interface is available locally at:

```text
http://localhost:8585
```

## 5. Persistent storage

The Compose deployment uses persistent storage so that container replacement does not automatically discard platform state.

| Storage | Purpose |
|---|---|
| `./docker-volume/db-data-postgres` | Bind-mounted data directory for OpenMetadata's internal PostgreSQL service |
| `ingestion-volume-dag-airflow` | Persistent Airflow-related state |
| `ingestion-volume-dags` | Ingestion DAG files |
| `ingestion-volume-tmp` | Temporary ingestion workspace |
| `es-data` | Elasticsearch data |

The PostgreSQL bind-mount path is relative to the Compose project directory. Keep the deployment directory and its data directory intact when maintaining this local environment.

**Important:** Do not use `docker compose down --volumes` as a routine stop command. The `--volumes` option removes Compose-managed volumes and can delete persisted OpenMetadata/Airflow/Elasticsearch state. Back up required state before any deliberate volume removal or deployment rebuild.

## 6. Connection to the project PostgreSQL database

The metadata ingestion service runs inside Docker but the source database runs on the Windows host. The configured connection therefore uses Docker Desktop's host gateway name rather than `localhost`:

| Setting | Value |
|---|---|
| OpenMetadata database service | `Enterprise_Energy_Platform` |
| Connector | PostgreSQL |
| Host | `host.docker.internal` |
| Port | `5432` |
| Database | `energy_platform` |
| Database user | `energy_user` |
| Authentication | Basic authentication |

The host PostgreSQL instance has a narrowly scoped host-based authentication rule for the required database, user, and Docker network. Credentials and the exact authentication rule are not published here.

The project database remains the source of truth for energy-platform records. OpenMetadata's internal PostgreSQL service stores metadata-platform state; it does not host the project's operational tables.

## 7. Starting and inspecting the deployment

Run PowerShell from the OpenMetadata Compose directory:

```powershell
Set-Location "C:\Users\DAD\Desktop\openmetadata-docker"

docker compose -f docker-compose-postgres.yml up -d
```

Check service state:

```powershell
docker compose -f docker-compose-postgres.yml ps
```

Review logs for a specific service:

```powershell
docker compose -f docker-compose-postgres.yml logs --tail=100 openmetadata-server
docker compose -f docker-compose-postgres.yml logs --tail=100 ingestion
```

To stop the services while retaining their persistent storage:

```powershell
docker compose -f docker-compose-postgres.yml down
```

The `down` command removes the containers and Compose network but, without `--volumes`, retains the named volumes and bind-mounted data.

The YAML declares a top-level Compose `version` value. Recent Docker Compose releases treat this field as obsolete and ignore it; the warning does not by itself indicate that the deployment failed. The working Compose file is documented as deployed and is not modified by this guide.

## 8. Metadata ingestion outcome and known limitation

The PostgreSQL connector successfully completed metadata and lineage ingestion in the current implementation. The connection test reported 8 of 9 capabilities passing.

The optional Usage Agent did not complete because the source PostgreSQL instance did not have the `pg_stat_statements` relation available to the query used by the agent. This prevented query-usage collection; it did not prevent the successful metadata discovery and lineage ingestion.

Usage analytics are deferred. The project does not broaden database privileges or change PostgreSQL server configuration solely to enable this optional capability.

## 9. Security and maintenance

- Keep both project and deployment environment files out of source control.
- Do not publish passwords, API tokens, Fernet/encryption keys, or rendered Compose configuration containing resolved secrets.
- If a real credential or secret has ever been committed to a public repository, rotate it; deleting the visible line alone is not sufficient.
- Restrict PostgreSQL access to the required database, account, and Docker network.
- Do not expose the local OpenMetadata or Airflow interfaces publicly without appropriate authentication, TLS, network restrictions, and operational hardening.
- Preserve Docker volumes and the PostgreSQL bind-mounted data directory when stopping or updating the deployment.
- Back up the OpenMetadata metadata database and other required persistent state before upgrades or maintenance.
- Review release compatibility before changing OpenMetadata, Elasticsearch, or database image versions.

## 10. Scope

This is a local development and portfolio deployment, not a production-ready reference architecture. It demonstrates containerized deployment of a metadata platform alongside an existing PostgreSQL-based data platform, including service dependencies, persistent storage, network connectivity, and metadata ingestion.

For the logical integration architecture and source-database details, see [OpenMetadata Integration Architecture](../architecture/openmetadata-integration.md). For table-level governance configuration, see [OpenMetadata Governance Setup](../governance/openmetadata-governance-setup.md) and [Governance Status](../governance/governance-status.md).
