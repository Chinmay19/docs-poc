---
title: "Deactivate or Reactivate a Client"
description: "Remove a client's Delta table and share, or restore them on the next reconcile run."
---

# How-to: Deactivate or Reactivate a Client

---

## Deactivate a Client

Setting `active = false` marks the client for removal. On the **next reconcile run**, the notebook will:

1. Revoke the recipient's SELECT grant on the share
2. Remove the table from the share
3. Drop the share
4. Drop the client's Delta table

```sql
UPDATE identity.match_master.client_config
SET active = false, updated_at = current_timestamp()
WHERE client_name = '<client_name>';
```

The client loses data access as soon as the next reconcile run completes (~06:00 UTC daily).

**The `client_config` row is not deleted.** It stays as an inactive record for audit purposes.

---

## Verify Removal

After the next reconcile run:

```sql
-- Table should be gone
SHOW TABLES IN identity.match_master LIKE '<client_name>_match_master';
-- Returns empty

-- Share should be gone
SHOW SHARES LIKE 'sambatv_<client_name>_matchingmaster';
-- Returns empty
```

The reconcile log will show:
```
Dropped table: identity.match_master.<client_name>_match_master
Dropped share: sambatv_<client_name>_matchingmaster
```

---

## Reactivate a Client

```sql
UPDATE identity.match_master.client_config
SET active = true, updated_at = current_timestamp()
WHERE client_name = '<client_name>';
```

On the next reconcile run, the notebook treats the client as new (no table exists) and recreates the Delta table, share, and recipient grant from scratch.

The client will need a new activation link — the previous one is invalidated when the share is dropped.

---

## If You Need Immediate Removal

By default, removal happens on the next scheduled run. If you need the client's access revoked immediately (e.g. contract termination), trigger a manual reconcile run — see [How-to: Force a Refresh](04-force-refresh.md). Run with `force_refresh = false`; the deactivation path is always triggered for inactive clients regardless of that flag.
