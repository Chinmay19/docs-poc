---
title: "Matching Master Delta Share"
description: "Deliver per-client, partner-encoded identity mapping tables to external partners via Databricks Delta Sharing."
---

# Matching Master Delta Share

The Matching Master Delta Share system delivers per-client, partner-encoded identity mapping tables to external partners via Databricks Delta Sharing. Each client receives a live Delta table scoped to the ID types they are contracted for, refreshed daily.

## System at a Glance

- **Source**: `identity.match_master.matching_master_us` — the canonical US identity graph, updated weekly
- **Per-client output**: an encoded Delta table (`<client>_match_master`) shared via a dedicated Databricks share
- **Cadence**: daily reconcile at ~06:00 UTC; full data refresh on Mondays
- **Config-driven**: all client parameters live in `identity.match_master.client_config` — no code changes needed to onboard or modify a client

## Who Should Read What

| You want to… | Start here |
|---|---|
| Onboard a new client for the first time (learning) | [Tutorial: Onboard Your First Client](tutorials/01-onboard-first-client.md) |
| Onboard a client in production | [How-to: Onboard a New Client](how-to/01-onboard-new-client.md) |
| Change a client's ID types, lookback, or TiVo flag | [How-to: Modify Client Config](how-to/02-modify-client-config.md) |
| Deactivate or reactivate a client | [How-to: Deactivate a Client](how-to/03-deactivate-client.md) |
| Trigger an out-of-cycle data refresh | [How-to: Force a Refresh](how-to/04-force-refresh.md) |
| Look up column definitions and valid values | [Reference: client_config Schema](reference/01-client-config-schema.md) |
| Look up which ID types map to which raw types | [Reference: ID Type Reference](reference/02-id-type-reference.md) |
| Understand the DAG schedule and task graph | [Reference: DAG Reference](reference/03-dag-reference.md) |
| Check export compliance rules | [Reference: Compliance Rules](reference/04-compliance-rules.md) |
| Look up table, share, or secret naming patterns | [Reference: Naming Conventions](reference/05-naming-conventions.md) |
| Understand how the full pipeline fits together | [Explanation: Architecture](explanation/01-architecture.md) |
| Understand why and how encoding works | [Explanation: Encoding Design](explanation/02-encoding-design.md) |
| Understand when tables are created vs. refreshed vs. skipped | [Explanation: Reconcile Logic](explanation/03-reconcile-logic.md) |

## Key Files

| File | Repo | Purpose |
|---|---|---|
| `dags/identity/dags/matching_app/matching_master_export.py` | `samba-airflow-dags` | Airflow DAG — orchestrates weekly export + daily reconcile |
| `identity-matching/reconcile_client_views.py` | `sambatv-notebooks` | Databricks notebook — creates/refreshes/drops client tables and shares |
| `identity-matching/ops/client_config_ops.py` | `sambatv-notebooks` | Ops notebook — day-to-day `client_config` management |
| `identity-matching/ops/client_config.py` | `sambatv-notebooks` | DDL — `client_config` table definition |
| `identity-matching/matching_master_gcs_to_s3_delta.py` | `sambatv-notebooks` | Databricks notebook — writes weekly export to S3 as Delta |
