---
title: "Modify a Client's Config"
description: "Change ID types, lookback window, IP hashing method, or TiVo flag for an existing client."
---

# How-to: Modify a Client's Config

Use the cells in `sambatv-notebooks/identity-matching/ops/client_config_ops.py`.

**Rule:** always bump `updated_at = current_timestamp()` in every UPDATE. The reconcile notebook detects changes by checking whether `updated_at` changed in the last 24 hours. If you forget, the data will not refresh until Monday's forced refresh.

---

## Change MAID Sub-types

Enable all MAID sub-types (IDFA + AAID + CTV):
```sql
UPDATE identity.match_master.client_config
SET maids = 'IDFA,AAID,CTV', updated_at = current_timestamp()
WHERE client_name = '<client_name>';
```

Restrict to mobile only:
```sql
UPDATE identity.match_master.client_config
SET maids = 'IDFA,AAID', updated_at = current_timestamp()
WHERE client_name = '<client_name>';
```

Disable MAIDs entirely:
```sql
UPDATE identity.match_master.client_config
SET maids = NULL, updated_at = current_timestamp()
WHERE client_name = '<client_name>';
```

Valid sub-type values: `IDFA`, `AAID`, `CTV` (comma-separated, case-insensitive).  
See [ID Type Reference](../reference/02-id-type-reference.md) for which raw `id_type` values each maps to.

---

## Change HEM Sub-types

Enable SHA256 only:
```sql
UPDATE identity.match_master.client_config
SET hems = 'SHA256', updated_at = current_timestamp()
WHERE client_name = '<client_name>';
```

Enable both SHA256 and MD5:
```sql
UPDATE identity.match_master.client_config
SET hems = 'SHA256,MD5', updated_at = current_timestamp()
WHERE client_name = '<client_name>';
```

Disable HEMs:
```sql
UPDATE identity.match_master.client_config
SET hems = NULL, updated_at = current_timestamp()
WHERE client_name = '<client_name>';
```

---

## Change IP Hashing Method

SHA256 (default — required unless otherwise agreed):
```sql
UPDATE identity.match_master.client_config
SET ips = 'SHA256', updated_at = current_timestamp()
WHERE client_name = '<client_name>';
```

MD5:
```sql
UPDATE identity.match_master.client_config
SET ips = 'MD5', updated_at = current_timestamp()
WHERE client_name = '<client_name>';
```

RAW (unhashed) — only when contractually approved:
```sql
UPDATE identity.match_master.client_config
SET ips = 'RAW', updated_at = current_timestamp()
WHERE client_name = '<client_name>';
```

Disable IPs:
```sql
UPDATE identity.match_master.client_config
SET ips = NULL, updated_at = current_timestamp()
WHERE client_name = '<client_name>';
```

See [Compliance Rules](../reference/04-compliance-rules.md) before using `RAW`.

---

## Change Lookback Window

```sql
UPDATE identity.match_master.client_config
SET lookback_days = 60, updated_at = current_timestamp()
WHERE client_name = '<client_name>';
```

Valid range: 1–365 days. The lookback filters on `uid_lasttime >= date_sub(date_trunc('week', current_date()), <lookback_days>)`.

---

## Enable or Disable TiVo

Enable:
```sql
UPDATE identity.match_master.client_config
SET include_tivo = true, updated_at = current_timestamp()
WHERE client_name = '<client_name>';
```

Disable:
```sql
UPDATE identity.match_master.client_config
SET include_tivo = false, updated_at = current_timestamp()
WHERE client_name = '<client_name>';
```

When `include_tivo = true`, TiVo rows are appended via `UNION ALL` from `matching_master_tivo_us`. Both `hh_id` and `id` are encoded for TiVo rows.

---

## Enable or Disable samba_tv IDs

```sql
UPDATE identity.match_master.client_config
SET samba_tv = true, updated_at = current_timestamp()
WHERE client_name = '<client_name>';

-- or

SET samba_tv = false, updated_at = current_timestamp()
```

`samba_tv = true` exposes `sdadid` values, which are **always partner-encoded** before delivery. See [Compliance Rules](../reference/04-compliance-rules.md).

---

## Verify the Change Will Take Effect

After any UPDATE, confirm `updated_at` is recent:
```sql
SELECT client_name, active, maids, hems, ips, samba_tv, include_tivo, lookback_days, updated_at
FROM identity.match_master.client_config
WHERE client_name = '<client_name>';
```

The next scheduled reconcile run (daily at 06:00 UTC) will pick up the change automatically.  
To apply immediately, see [How-to: Force a Refresh](04-force-refresh.md).
