---
title: "client_config Schema"
description: "Column definitions, valid values, and constraints for the identity.match_master.client_config table."
---

# Reference: client_config Schema

Table: `identity.match_master.client_config`  
DDL source: `sambatv-notebooks/identity-matching/ops/client_config.py`

---

## Columns

| Column | Type | Required | Description |
|---|---|---|---|
| `client_name` | STRING | Yes | Unique client identifier. Used verbatim in table names, share names, and secret keys. Must be lowercase alphanumeric + underscores only. |
| `recipient_name` | STRING | Yes (when active) | Databricks recipient object name. The reconcile notebook uses this to `GRANT SELECT ON SHARE` to the recipient. |
| `lookback_days` | INT | Yes | Number of days of uid history to expose. Filters on `uid_lasttime >= date_sub(date_trunc('week', current_date()), lookback_days)`. Valid range: 1–365. |
| `maids` | STRING | No | Comma-separated MAID sub-types to include. Valid values: `IDFA`, `AAID`, `CTV`. Set to `NULL` to exclude all MAIDs. |
| `hems` | STRING | No | Comma-separated HEM sub-types. Valid values: `SHA256`, `MD5`. Set to `NULL` to exclude all HEMs. |
| `ips` | STRING | No | IP inclusion and hash method. Valid values: `SHA256`, `MD5`, `SHA1`, `RAW`. Set to `NULL` to exclude IPs. `RAW` requires explicit contractual approval — see [Compliance Rules](04-compliance-rules.md). |
| `cookies` | BOOLEAN | No | Reserved for future use. Set to `False`. |
| `samba_tv` | BOOLEAN | No | Include `sdadid` (Samba TV device ad ID) rows. IDs are partner-encoded before delivery. |
| `include_tivo` | BOOLEAN | No | Append TiVo rows via UNION ALL from `matching_master_tivo_us`. Both `hh_id` and `id` are encoded for TiVo rows. |
| `active` | BOOLEAN | Yes | When `false`, the reconcile notebook drops the client's table and share on the next run. |
| `updated_at` | TIMESTAMP | Yes | Must be bumped on every config change. The reconcile notebook checks whether this changed in the last 24 hours to decide whether to refresh a client's table. |

---

## Constraints

```sql
-- lookback must be positive and ≤ 1 year
CHECK (lookback_days > 0 AND lookback_days <= 365)

-- ips must be a known method or NULL
CHECK (ips IN ('SHA256', 'MD5', 'SHA1', 'RAW') OR ips IS NULL)

-- client_name must be lowercase alphanumeric/underscores
CHECK (client_name RLIKE '^[a-z0-9_]+$')

-- at least one ID type must be enabled
CHECK (
    maids IS NOT NULL OR hems IS NOT NULL OR ips IS NOT NULL
    OR cookies = true OR samba_tv = true
)
```

Note: these constraints exist as DDL comments in `client_config.py` and are enforced at runtime by `validate_client_config()` in the reconcile notebook. The soft validation runs before any DDL, so a bad row fails loud before any tables are touched.

---

## Example Row

```sql
INSERT INTO identity.match_master.client_config
  (client_name, recipient_name, lookback_days, maids, hems, ips, cookies, samba_tv, include_tivo, active, updated_at)
VALUES
  ('acme', 'acme-recipient', 90, 'IDFA,AAID', 'SHA256', 'SHA256', false, true, false, true, current_timestamp())
```

---

## Audit Query

```sql
SELECT client_name, active, maids, hems, ips, samba_tv, include_tivo, lookback_days, updated_at
FROM identity.match_master.client_config
WHERE updated_at >= current_timestamp() - INTERVAL 24 HOURS
ORDER BY updated_at DESC;
```
