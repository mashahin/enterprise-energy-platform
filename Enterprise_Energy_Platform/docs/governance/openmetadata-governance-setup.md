# OpenMetadata 2.1.0 — Governance Setup

**Project:** Enterprise Energy Data Platform  
**Implementation checkpoint:** December 29, 2026  
**Status:** Initial governance configured for all four active tables; two additional staging tables documented as planned assets.

## 1. Purpose and scope

This guide records the working steps used to configure initial data governance in OpenMetadata 2.1.0 for the project's PostgreSQL database, `energy_platform`.

The work adds a metadata catalogue and governance context without changing PostgreSQL table structures, records, or existing ingestion pipelines.

## 2. Initial catalogue

The OpenMetadata database service is named `Enterprise_Energy_Platform`. Metadata ingestion discovered:

| Asset type | Count |
|---|---:|
| Database | 1 |
| Schemas | 3 |
| Tables | 6 |
| Columns | 40 |

Discovered tables:

- `staging.assets` — currently unused and empty; reserved for future development.
- `staging.customers` — active staging table.
- `staging.meter_readings` — active staging table.
- `staging.weather_observations` — currently unused and empty; reserved for future development.
- `audit.ingestion_runs`
- `audit.pipeline_watermarks`

The `public` schema was discovered but contained no tables.

Metadata and Lineage ingestion succeeded. Usage ingestion did not complete because the PostgreSQL connection test reported that query-history access was unavailable. Usage ingestion is deferred; broad database privileges were not added to address this optional capability.

## 3. Working navigation in this installation

The following paths were confirmed in the installed OpenMetadata 2.1.0 interface:

| Task | Navigation |
|---|---|
| Open domains | Data Marketplace → Domains |
| Manage classifications | Govern → Classification |
| Manage teams and users | Settings → Members → Teams |

The interface did not expose the older Governance → Domains navigation path or a Classic Mode switch.

## 4. Create the Metering domain

A domain named `Metering` was created through **Data Marketplace → Domains**.

Description:

> Business domain responsible for electricity metering data, including meter readings, consumption measurements, voltage, power factor, and related source-system information.

The domain was opened successfully and subsequently assigned an owner.

## 5. Configure an owner team

Under **Settings → Members → Teams**, the following teams were created:

| Team | Type | Purpose |
|---|---|---|
| `Metering Operations` | Department | Operational organizational unit |
| `Metering Data Group` | Group | Operational group used for asset ownership |

The existing OpenMetadata `admin` user was added as a member of `Metering Data Group`.

In this installation, the empty Department team did not appear in the Owner selector. The Group became selectable after it was created and populated with the existing administrator account. The Add Team form did not expose a Parent Team field, so the Group remains standalone.

The `Metering` domain owner was set to `Metering Data Group`.

## 6. Create a data-sensitivity classification

Under **Govern → Classification**, the installation already contained system classifications including Certification, KnowledgeCenter, PersonalData, PII, and Tier. These were left unchanged.

A separate custom classification was created:

| Field | Value |
|---|---|
| Name | `DataSensitivity` |
| Display name | `Data Sensitivity` |
| Description | Information security classification defining the sensitivity and handling requirements of enterprise data assets |
| Mutually Exclusive | Yes |

A tag was then created under this classification:

| Field | Value |
|---|---|
| Name | `Confidential` |
| Display name | `Confidential` |
| Description | Non-public enterprise data requiring controlled access and protection against unauthorized disclosure |

The asset tag selector displayed the tag as `Confidential`, without necessarily showing the parent classification name. The assignment was verified in the table's **Tags** section.

### Important distinction

- **DataSensitivity → Confidential** is the custom information-sensitivity tag.
- **Certification** is a separate classification used for certification/reliability labels such as Bronze, Silver, and Gold.
- **Tier** is a separate asset classification.
- The Certification field on the governed tables was left unset.

The existing system classifications were not repurposed.

## 7. Governance of active staging tables

### staging.meter_readings

The following metadata was assigned to `energy_platform.staging.meter_readings`:

| Attribute | Value |
|---|---|
| Domain | Metering |
| Owner | Metering Data Group |
| Tier | Tier 1 |
| Tag | Confidential |
| Tag classification | DataSensitivity |
| Certification | Unset |

The table description and column descriptions were also entered in OpenMetadata.

### staging.customers

The following metadata was assigned to `energy_platform.staging.customers`:

| Attribute | Value |
|---|---|
| Domain | Metering |
| Owner | Metering Data Group |
| Tier | Tier 1 |
| Tag | Confidential |
| Tag classification | DataSensitivity |
| Certification | Unset |

The table description and all five column descriptions were entered. The `service_location` field was confirmed by the project owner not to contain actual customer or service addresses; its description explicitly identifies it as a generalized location identifier. Sensitivity assignments should continue to be reviewed against actual data content and organizational policy.

## 8. Governance of audit tables

The two audit tables are assigned to the **Data Platform Operations** domain and owned by **Data Platform Operations Group**. This reflects the group's responsibility for platform operations, ingestion execution records, and processing checkpoints.

### audit.ingestion_runs

| Attribute | Value |
|---|---|
| Domain | Data Platform Operations |
| Owner | Data Platform Operations Group |
| Tier | Unassigned |
| Tag | Confidential |
| Tag classification | DataSensitivity |
| Certification | Unset |

The table and column descriptions were entered. The `details` examples reviewed contained ingestion counts, overlap-window configuration, and watermark timestamps. No customer identifiers or credentials were observed in the sampled values. Confidential was selected because the records expose non-public pipeline execution behaviour and operational timing.

### audit.pipeline_watermarks

| Attribute | Value |
|---|---|
| Domain | Data Platform Operations |
| Owner | Data Platform Operations Group |
| Tier | Unassigned |
| Tag | Confidential |
| Tag classification | DataSensitivity |
| Certification | Unset |

The table and all five column descriptions were entered. Confidential was selected because watermark records expose internal processing checkpoints and pipeline state.

The same group owns the Data Platform Operations domain and both audit tables. Domain ownership expresses accountability for the domain; asset ownership identifies the team responsible for the individual data assets.

## 9. Planned staging tables

The following tables are present in the catalogue but are currently unused, empty, and reserved for future development:

| Table | Intended structure | Current treatment |
|---|---|---|
| `staging.assets` | Asset identifier, asset type, facility association, source system, and ingestion timestamp | Intended-purpose table and column descriptions entered; domain, owner, tier, and sensitivity assignments deferred |
| `staging.weather_observations` | Station identifier, observation timestamp, temperature, precipitation, source system, and ingestion timestamp | Intended-purpose table and column descriptions entered; domain, owner, tier, and sensitivity assignments deferred |

Descriptions for these tables document planned design intent, not observed or validated business data. Governance assignments should be reconsidered when the corresponding ingestion pipelines are developed and the actual data contents and ownership are known.

## 10. Evidence screenshots

Screenshots captured from the OpenMetadata interface are stored in [`docs/screenshots/`](../screenshots/):

- [Metering domain](../screenshots/Metering%20domain.png)
- [Meter readings governance](../screenshots/Meter%20readings%20governance.png)
- [Customers table governance](../screenshots/Customers%20table%20governance.png)
- [Ingestion runs governance](../screenshots/Ingestion%20runs%20governance.png)
- [Pipeline watermarks governance](../screenshots/Pipeline%20watermarks%20governance.png)
- [Metadata ingestion results](../screenshots/Metadata%20ingestion%20results.png)
- [PostgreSQL database service](../screenshots/PostgreSQL%20database%20service.png)

## 11. Implementation lessons

1. Use the navigation labels present in the installed 2.1.0 interface rather than assuming older documentation paths.
2. Create domains, teams, classifications, and tags before assigning them to assets.
3. In this installation, a populated Group team was selectable as an Owner; the empty Department team was not.
4. Do not confuse Certification tags (Bronze/Silver/Gold) with data sensitivity.
5. The tag selector may display only the tag name. Verify the tag under the intended classification and in the asset's Tags section.
6. Leave the separate Certification field unset unless the asset has actually been certified under the project's certification policy.
7. Do not grant broad PostgreSQL privileges solely to enable query-history ingestion.
8. Do not apply governance assignments to planned tables solely because similar active tables have those assignments.
9. Preserve the existing database schema, data, and ingestion pipelines.

## 12. Next steps

Initial governance is complete for the four active tables. Revisit `staging.assets` and `staging.weather_observations` when their ingestion pipelines are developed and their actual data contents and ownership are known.
