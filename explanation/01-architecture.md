---
title: "Architecture"
description: "How the weekly export pipeline and daily Delta Share reconcile fit together end-to-end."
---

# Explanation: Architecture

The Matching Master Delta Share system has two distinct flows that share a single Airflow DAG: a **weekly export pipeline** that refreshes the underlying data, and a **daily reconcile** that keeps per-client Delta tables and shares in sync with the config table.

---

## System Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│  Weekly (Monday only)                                                   │
│                                                                         │
│  Match-Processing-Master-Table-US (upstream DAG)                        │
│    └── builds matching_master_us in BigQuery                            │
│          │                                                              │
│          ▼  [ExternalTaskSensor]                                        │
│  BigQuery (samba_matching_master_us dataset)                            │
│    ├── export_matching_master_extended_*   ──▶  GCS (Parquet/Snappy)   │
│    │                                              │                     │
│    │                                              ▼  [Databricks]       │
│    │                                        S3 Delta table              │
│    │                                        (source_type=samba_graph)  │
│    │                                                                     │
│    └── export_matching_master_*  ──▶  GCS  ──▶  Snowflake              │
│         (has_samba_tv=true only)                                        │
│                                                                         │
│  Also on Monday:                                                        │
│    matching_master_tivo_us notebook  ──▶  S3 Delta (TiVo table)        │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│  Daily (every day, after weekly chain on Monday)                        │
│                                                                         │
│  client_config table  ──▶  reconcile_client_views notebook             │
│    (identity.match_master)     │                                        │
│                                ├── for each active client:              │
│                                │     read encoding key (secret scope)  │
│                                │     SELECT from matching_master_us     │
│                                │     with encoded hh_id + filtered IDs │
│                                │     → Delta table (<client>_match_master)│
│                                │     → Delta Share (sambatv_<client>_   │
│                                │       matchingmaster)                  │
│                                │     → GRANT to Databricks recipient   │
│                                │                                        │
│                                └── for each inactive client:            │
│                                      revoke recipient                   │
│                                      drop share                         │
│                                      drop table                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Weekly Pipeline

The weekly pipeline runs every Monday and has one job: refresh the base data.

**Upstream dependency**: `Match-Processing-Master-Table-US` builds `matching_master_us` in BigQuery. The export DAG waits for it with an `ExternalTaskSensor` (timeout 6h).

**Two BQ exports run in parallel:**

1. **Extended table** (`export_matching_master_extended_*`): full dataset including all rows. Used to write the S3 Delta table — this is the source that feeds the per-client Delta tables on Databricks.

2. **Filtered table** (`export_matching_master_*`): `has_samba_tv = true` rows only. Used to refresh the Snowflake table (`IDENTITY_SHARED_GRAPHS.MAPPINGS.MATCHING_MASTER`), which is a separate delivery channel with its own downstream consumers.

**TiVo table** is computed in parallel with the BQ exports via a separate Databricks notebook (`matching_master_tivo_us`). It produces `matching_master_tivo_us` on S3, which the reconcile notebook joins for clients with `include_tivo = true`.

**GCS is the staging area** between BigQuery and Databricks. Parquet files land in `gs://samba-bigquery-export-us-central1/expire_us/` and are read by the `matching_master_gcs_to_s3_delta` notebook, which writes them to S3 as a partitioned Delta table.

---

## Daily Reconcile

The reconcile notebook is the engine that translates `client_config` rows into live Delta tables and shares. It runs every day on serverless Databricks.

The notebook's decision logic for each client:

```
client in client_config
    ├── active = false  →  drop table + share (cleanup)
    └── active = true
          ├── table does not exist  →  CTAS + create share + grant recipient (new client)
          ├── table exists + config changed (updated_at < 24h ago)  →  INSERT OVERWRITE
          ├── table exists + force_refresh = true  →  INSERT OVERWRITE
          └── table exists + no changes  →  skip
```

On Monday, the DAG passes `force_refresh = true` so all clients are refreshed after the new partition lands. On other days, only clients with recent config changes are refreshed.

For a detailed walkthrough of the reconcile logic see [Explanation: Reconcile Logic](03-reconcile-logic.md).

---

## What Each Destination Is For

| Destination | Format | Consumer |
|---|---|---|
| S3 Delta (`source_type=samba_graph`) | Delta, partitioned by `matching_yyyymmdd` | Databricks Unity Catalog — source for per-client Delta Share tables |
| S3 Delta (`source_type=tivo_matching`) | Delta, partitioned by `matching_yyyymmdd` | Same — joined for clients with `include_tivo = true` |
| Snowflake (`MATCHING_MASTER`) | Table, refreshed weekly | Separate downstream — not related to Delta Share delivery |
| Per-client Delta tables + shares | Delta Share | External partners via Databricks Delta Sharing protocol |

---

## Key Design Choices

**Config-driven, zero code changes for clients.** All client-specific behavior is encoded in `client_config`. Adding, modifying, or removing a client requires only a SQL update — the reconcile notebook handles all DDL and share management automatically.

**Encoding happens at query time, not at rest.** `matching_master_us` stores raw IDs. The encoding UDF runs during the `SELECT` that builds each client's table. This means the encoding key is never written to any persistent storage or share artifact — only the encoded result is.

**Delta Share bindings are preserved on data refresh.** When a client's table is refreshed via `INSERT OVERWRITE`, the share and recipient grant are untouched. The external partner's connection remains valid across weekly refreshes.

**Monday is the canonical refresh.** The weekly pipeline brings new data into `matching_master_us`. The Monday `force_refresh = true` ensures all client tables pick up the new partition the same day it lands. Daily runs between Mondays only refresh clients whose config changed.
