---
title: "Reconcile Logic"
description: "How the reconcile notebook decides when to create, refresh, skip, or drop a client's Delta table and share."
---

# Explanation: Reconcile Logic

The reconcile notebook (`sambatv-notebooks/identity-matching/reconcile_client_views.py`) is the single component responsible for keeping per-client Delta tables and Delta Shares in sync with the `client_config` table. It runs daily as part of the `Matching-Master-Export` DAG.

This page explains how it decides what to do for each client and why.

---

## Inputs

The notebook takes four parameters (passed by the DAG as notebook widgets):

| Parameter | What it controls |
|---|---|
| `catalog_name` | Which catalog to operate on (`identity` or `identity_staging`) |
| `schema_name` | Schema within the catalog (`match_master`) |
| `share_prefix` | Prefix for share names (`sambatv` or `dev_sambatv`) |
| `force_refresh` | When `true`, bypasses the change-detection check and refreshes all active clients |

---

## Execution Flow

The notebook runs in five stages:

### Stage 1 — Read State

```python
active_clients, inactive_clients = get_client_config()
existing_table_names = get_existing_tables()
existing_shares = get_existing_shares()
```

- `client_config` is read in full and split into active and inactive dicts
- Existing tables are discovered by querying `information_schema` for managed Delta tables matching `%_match_master`
- Existing shares are discovered from `SHOW SHARES`, filtered by the naming prefix/suffix convention

All three reads happen before any DDL. The notebook has a full picture of current state before it makes any changes.

### Stage 2 — Validate

```python
validate_client_config(active_clients)
```

Before any DDL runs, all active clients are validated in one pass. The validator checks:

- `client_name` format (lowercase alphanumeric + underscores)
- At least one ID type is enabled
- All `maids` sub-types are valid
- All `hems` sub-types are valid
- `ips` is a known hash method or NULL
- `lookback_days` is positive
- `recipient_name` is set
- The encoding key exists in the secret scope

If any client fails validation, the notebook raises an exception and stops — **no DDL runs at all**. This is a deliberate fail-fast design: a bad config row should not cause partial state where some clients are refreshed and others are not.

### Stage 3 — Reconcile Active Clients

For each active client, the notebook applies this decision tree:

```
table exists?
    └── NO  →  create path
            CREATE TABLE AS SELECT (CTAS)
            CREATE SHARE IF NOT EXISTS
            ALTER SHARE ADD TABLE
            GRANT SELECT TO RECIPIENT
            → result: "created"

    └── YES
          config_changed? (updated_at > now - 24h)  OR  force_refresh = true?
              └── YES  →  refresh path
                      INSERT OVERWRITE <table> <select_sql>
                      (share and recipient grant are untouched)
                      → result: "updated"

              └── NO   →  skip
                      → result: "skipped"
```

**Why INSERT OVERWRITE instead of DROP + CTAS on refresh?**  
`INSERT OVERWRITE` on an existing Delta table preserves the Delta Share binding. The share points to the table by name, not by table identity — so as long as the table exists and the share is attached, the recipient's connection remains valid across data refreshes. Dropping and recreating the table would break the share link and require DDL to re-attach it.

**Why 24-hour window for change detection?**  
`updated_at` is checked against `now - 24 hours`. This window covers one full DAG run cycle. A config change made at any point during the day will be picked up on the next daily run. Using `updated_at` rather than a version counter or checksum keeps the implementation simple and avoids storing additional state.

### Stage 4 — Reconcile Stale Clients

```python
removed = reconcile_stale_clients(active_clients, inactive_clients, existing_table_names, existing_shares)
```

Stale clients are tables that exist in the schema but are not in the active client list. For each stale table:

1. Revoke the recipient's SELECT grant on the share (if a recipient is known)
2. Remove the table from the share
3. Drop the share
4. Drop the table

The recipient revocation happens first so access is removed before the underlying data is deleted. Failures in the revocation step do not block the drop — the notebook swallows exceptions from the revoke call because the share will be dropped anyway.

### Stage 5 — Report

```python
result = {
    "created": sorted(created),
    "updated": sorted(updated),
    "removed": sorted(removed),
    "skipped": sorted(skipped),
}
print(f"Reconcile complete: {result}")
```

The final output is a summary dict printed to the notebook output, which is visible in the Databricks job run log.

---

## Monday Behavior

On Mondays, the DAG passes `force_refresh = true`. This means every active client goes through the refresh path regardless of whether their config changed. The rationale is that `matching_master_us` was updated with a new weekly partition earlier in the day — all client tables should reflect the new data before the day ends.

The `force_refresh` flag only affects the active client path (Stage 3). Stale client cleanup (Stage 4) always runs regardless of the flag.

---

## Error Handling

- **Secret read failure**: if the encoding key for a client cannot be read, that client is skipped with an error print. Other clients continue. This prevents a single missing secret from blocking all clients.
- **Validation failure**: raises immediately, no DDL runs.
- **Share already exists**: `CREATE SHARE IF NOT EXISTS` is idempotent.
- **Table already in share**: `ALTER SHARE ADD TABLE` swallows "already exists" errors.
- **Recipient revoke failure on drop**: swallowed — the share and table are dropped regardless.

---

## Idempotency

The notebook is designed to be safe to run multiple times. Running it twice in succession with no config changes produces `skipped` for all clients on the second run. Running it with `force_refresh = true` multiple times refreshes all clients each time — this is intentional and safe, though costly for large client counts.
