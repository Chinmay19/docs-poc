---
title: "Naming Conventions"
description: "Table, share, secret key, GCS, and S3 naming patterns derived from client_name."
---

# Reference: Naming Conventions

All names are derived from `client_name` — the value in `client_config.client_name`. Keeping names consistent means the reconcile notebook can discover tables and shares automatically using pattern matching.

---

## client_name Requirements

- Lowercase alphanumeric characters and underscores only
- No hyphens, spaces, or uppercase letters
- Examples: `acme`, `acme_corp`, `partner_one`

---

## Delta Table

| Environment | Pattern | Example |
|---|---|---|
| Production | `identity.match_master.<client_name>_match_master` | `identity.match_master.acme_match_master` |
| Staging | `identity_staging.match_master.<client_name>_match_master` | `identity_staging.match_master.acme_match_master` |

---

## Delta Share

| Environment | Pattern | Example |
|---|---|---|
| Production | `sambatv_<client_name>_matchingmaster` | `sambatv_acme_matchingmaster` |
| Staging | `dev_sambatv_<client_name>_matchingmaster` | `dev_sambatv_acme_matchingmaster` |

The reconcile notebook discovers existing shares by matching the prefix (`sambatv_` or `dev_sambatv_`) and suffix (`_matchingmaster`) — any share that does not match this pattern is ignored.

---

## Encoding Key (Secret Scope)

| Scope | Key pattern | Example |
|---|---|---|
| `identity-partner-keys` | `powered-by/prod-<client_name>-powered-by-samba` | `powered-by/prod-acme-powered-by-samba` |

The key name is the same in both production and staging runs — the reconcile notebook always reads from this pattern regardless of environment.

---

## BQ Export Tables (Weekly)

| Table | Pattern |
|---|---|
| Extended (all rows) | `samba_matching_master_us.export_matching_master_extended_<yyyymmdd>_<yyyymmdd>` |
| Filtered (has_samba_tv=true) | `samba_matching_master_us.export_matching_master_<yyyymmdd>_<yyyymmdd>` |

The date range is a 70-day window: `shift_back_days=70` to `shift_back_days=1` relative to the DAG execution date.

---

## GCS Paths (Weekly Export)

| Environment | Base path |
|---|---|
| Production | `gs://samba-bigquery-export-us-central1/expire_us/` |
| Dev | `gs://samba-bigquery-export-us-central1/dev/expire_us/` |

Full path appends the BQ table ID: `<base_path><table_id>/part_*.parquet`

---

## S3 Paths (Delta)

| Dataset | Path |
|---|---|
| Matching master | `s3://samba-data-processing/partner-data-processing/matching_master/source_type=samba_graph` |
| TiVo matching | `s3://samba-data-processing/partner-data-processing/matching_master/source_type=tivo_matching/` |

Partitioned by `matching_yyyymmdd`.
