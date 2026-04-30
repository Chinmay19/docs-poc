---
title: "DAG Reference"
description: "Schedule, tasks, parameters, and branching logic for the Matching-Master-Export Airflow DAG."
---

# Reference: DAG Reference

DAG: `Matching-Master-Export`  
Source: `samba-airflow-dags/dags/identity/dags/matching_app/matching_master_export.py`

---

## Schedule

```
00 06 * * *   (daily at 06:00 UTC)
```

`catchup = false`, `max_active_runs = 1`.

---

## Branch Logic

The DAG runs different task paths depending on the day of the week:

```
check-day-of-week (BranchPythonOperator)
    │
    ├── Monday → sensor-matching-master-us → [extract tasks] → weekly-done → reconcile-client-views
    │
    └── Tue–Sun ─────────────────────────────────────────────────────────→ reconcile-client-views
```

The `reconcile-client-views` task always runs. On Monday it runs after the weekly export chain; on other days it runs directly after the branch.

---

## Tasks

| Task ID | Type | Runs on | Description |
|---|---|---|---|
| `check-day-of-week` | `BranchPythonOperator` | Daily | Branches to weekly path (Monday) or directly to reconcile (Tue–Sun) |
| `sensor-matching-master-us` | `ExternalTaskSensor` | Monday | Waits for `Match-Processing-Master-Table-US` DAG to complete (execution date at 05:00 UTC, timeout 6h) |
| `extract-extended-matching-master` | `BigQueryExtractOperatorAsync` | Monday | Exports full dataset (all `has_samba_tv` values) from BQ to GCS as Parquet/Snappy |
| `extract-filtered-matching-master` | `BigQueryExtractOperatorAsync` | Monday | Exports filtered dataset (`has_samba_tv = true` only) from BQ to GCS for Snowflake upload |
| `compute-tivo-table` | `DatabricksSubmitRunOperator` | Monday | Runs `matching_master_tivo_us` notebook — builds TiVo Delta table on S3 |
| `run_gcs_to_s3_delta_notebook` | `DatabricksSubmitRunOperator` | Monday | Runs `matching_master_gcs_to_s3_delta` notebook — writes extended export to S3 as Delta, partitioned by `matching_yyyymmdd` |
| `truncate-snowflake-matching-master-table` | `SnowflakeSqlOperator` | Monday | Truncates `IDENTITY_SHARED_GRAPHS.MAPPINGS.MATCHING_MASTER` before reload |
| `load-snowflake-matching-master-table` | `SnowflakeSqlOperator` | Monday | Loads filtered GCS Parquet into Snowflake via `COPY INTO` |
| `weekly-done` | `EmptyOperator` | Monday | Gate task; `trigger_rule = none_failed_min_one_success` |
| `reconcile-client-views` | `DatabricksSubmitRunOperator` | Daily | Runs `reconcile_client_views` notebook on serverless Databricks — creates/refreshes/drops per-client Delta tables and shares |

---

## Task Parameters

### reconcile-client-views

| Parameter | Monday value | Tue–Sun value |
|---|---|---|
| `catalog_name` | `identity` (prod) / `identity_staging` (dev) | same |
| `schema_name` | `match_master` | same |
| `share_prefix` | `sambatv` (prod) / `dev_sambatv` (dev) | same |
| `force_refresh` | `true` | `false` |

### run_gcs_to_s3_delta_notebook

| Parameter | Value |
|---|---|
| `gcs_path` | `gs://samba-bigquery-export-us-central1/expire_us/export_matching_master_extended_<70d-window>` |
| `s3_path` | `s3://samba-data-processing/partner-data-processing/matching_master/source_type=samba_graph` (prod) |
| `partition_date` | Yesterday's date (`yyyymmdd`) |

### Databricks cluster (weekly tasks)

| Setting | Value |
|---|---|
| Workers | 8 |
| Spark adaptive query execution | Enabled |
| Adaptive partition coalescing | Enabled |
| Delta optimizeWrite | Enabled |
| Delta autoCompact | Enabled |
| GCP credentials | `/dbfs/gcp/service-account-key.json` |
| Timeout | 3600s |

The reconcile task runs on **serverless** (no cluster config needed).

---

## Data Window

The weekly export covers a **70-day rolling window**:

```python
window_range = "{{ macros.date.yyyymmdd(shift_back_days=70) }}_{{ macros.date.yyyymmdd(shift_back_days=1) }}"
```

The BQ table IDs and GCS paths include this window in their names.

---

## Environment Differences

| Config | Production | Dev |
|---|---|---|
| GCS project | `samba-match-processing` | `screen6-bigquery-dev` |
| GCS base path | `gs://…/expire_us/` | `gs://…/dev/expire_us/` |
| S3 matching master | `s3://samba-data-processing/partner-data-processing/matching_master/…` | `s3://samba-data-processing-users/chinmay.pathak/delta/matching-master/` |
| S3 TiVo | `s3://samba-data-processing/partner-data-processing/matching_master/source_type=tivo_matching/` | `s3://samba-data-processing-users/chinmay.pathak/delta/tivo-matching/` |
| Databricks catalog | `identity` | `identity_staging` |
| Share prefix | `sambatv` | `dev_sambatv` |
| Snowflake table | `IDENTITY_SHARED_GRAPHS.MAPPINGS.MATCHING_MASTER` | `…TEST_MATCHING_MASTER` |

---

## Alerts

On task failure: email to `s6-alert-list@samba.tv`. Retries: 1.  
The DAG is tagged `us-graph` for filtering in the Airflow UI.
