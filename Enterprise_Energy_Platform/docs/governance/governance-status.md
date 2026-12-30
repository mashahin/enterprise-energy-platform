# Data Governance — Implementation Status

**Checkpoint:** December 29, 2026  
**Platform:** OpenMetadata 2.1.0  
**Database:** PostgreSQL `energy_platform`

## Catalogue coverage

| Asset type | Discovered |
|---|---:|
| Database | 1 |
| Schemas | 3 |
| Tables | 6 |
| Columns | 40 |

### Discovered tables and current status

| Schema | Table | Operational status | Governance status |
|---|---|---|---|
| staging | assets | Planned; currently unused and empty | Purpose and column descriptions entered; governance assignments deferred |
| staging | customers | Active | Initial governance configured |
| staging | meter_readings | Active | Initial governance configured |
| staging | weather_observations | Planned; currently unused and empty | Purpose and column descriptions entered; governance assignments deferred |
| audit | ingestion_runs | Active audit table | Governance configured: Data Platform Operations domain, Data Platform Operations Group owner, Confidential tag |
| audit | pipeline_watermarks | Active audit table | Governance configured: Data Platform Operations domain, Data Platform Operations Group owner, Confidential tag |

The assets and weather-observations tables are reserved for future development. Their descriptions in OpenMetadata document intended schema purpose, not verified or currently populated business data.

## Completed

- [x] OpenMetadata 2.1.0 deployed locally using Docker Compose.
- [x] PostgreSQL database service `Enterprise_Energy_Platform` registered.
- [x] Metadata ingestion discovered the database, schemas, tables, and columns.
- [x] Metadata and Lineage ingestion completed successfully.
- [x] Metering domain created.
- [x] Metering Operations Department team created.
- [x] Metering Data Group created; existing `admin` user added as a member.
- [x] Metering domain owner set to Metering Data Group.
- [x] Custom `DataSensitivity` classification created.
- [x] `Confidential` tag created under DataSensitivity.
- [x] `staging.meter_readings` assigned the Metering domain, Metering Data Group owner, Tier 1, and Confidential tag.
- [x] `staging.customers` assigned the Metering domain, Metering Data Group owner, Tier 1, and Confidential tag.
- [x] Table and column descriptions entered for `staging.meter_readings` and `staging.customers`.
- [x] Intended-purpose table and column descriptions entered for the currently unused `staging.assets` and `staging.weather_observations` tables.

## Deferred or not yet completed

- [ ] Usage ingestion — deferred because query-history access was unavailable in the connection capability test.
- [x] `audit.ingestion_runs` and `audit.pipeline_watermarks` assigned to the Data Platform Operations domain and Data Platform Operations Group; both tagged Confidential.
- [ ] Decide whether the planned assets and weather-observations tables need domain, owner, tier, or sensitivity assignments when they are activated.
- [x] Initial governance assignments completed for the four active tables; planned empty staging tables remain intentionally unassigned.
- [x] OpenMetadata screenshots captured for the service, ingestion results, domain configuration, and governed tables.

## Governance configuration

### audit.ingestion_runs

| Attribute | Current value |
|---|---|
| Domain | Data Platform Operations |
| Owner | Data Platform Operations Group |
| Tier | Unassigned |
| Sensitivity tag | Confidential |
| Tag classification | DataSensitivity |
| Certification | Unset |

### audit.pipeline_watermarks

| Attribute | Current value |
|---|---|
| Domain | Data Platform Operations |
| Owner | Data Platform Operations Group |
| Tier | Unassigned |
| Sensitivity tag | Confidential |
| Tag classification | DataSensitivity |
| Certification | Unset |


### staging.meter_readings

| Attribute | Current value |
|---|---|
| Domain | Metering |
| Owner | Metering Data Group |
| Tier | Tier 1 |
| Sensitivity tag | Confidential |
| Tag classification | DataSensitivity |
| Certification | Unset |

### staging.customers

| Attribute | Current value |
|---|---|
| Domain | Metering |
| Owner | Metering Data Group |
| Tier | Tier 1 |
| Sensitivity tag | Confidential |
| Tag classification | DataSensitivity |
| Certification | Unset |

### Planned staging tables

| Table | Current state | Governance assignments |
|---|---|---|
| `staging.assets` | Empty; reserved for future development | Deferred |
| `staging.weather_observations` | Empty; reserved for future development | Deferred |

## Evidence screenshots

The following screenshots document the running service, successful metadata ingestion, domain configuration, and the meter-readings table governance:

- [PostgreSQL database service](../screenshots/PostgreSQL%20database%20service.png)
- [Metadata ingestion results](../screenshots/Metadata%20ingestion%20results.png)
- [Metering domain](../screenshots/Metering%20domain.png)
- [Meter readings governance](../screenshots/Meter%20readings%20governance.png)
- [Customers table governance](../screenshots/Customers%20table%20governance.png)
- [Ingestion runs governance](../screenshots/Ingestion%20runs%20governance.png)
- [Pipeline watermarks governance](../screenshots/Pipeline%20watermarks%20governance.png)

## Next work

Initial governance is configured for all four active tables. Revisit the planned assets and weather-observations tables when their ingestion pipelines and actual data contents are defined. Validate assignments against organizational policy as the platform evolves. Preserve the existing PostgreSQL schema, records, and ingestion pipelines.

See [OpenMetadata Governance Setup](openmetadata-governance-setup.md) for the implementation procedure.
