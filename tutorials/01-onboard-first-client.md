---
title: "Onboard Your First Client"
description: "A step-by-step learning walkthrough for onboarding a test client in the staging environment."
---

# Tutorial: Onboard Your First Client

This tutorial walks you through onboarding a fictional client ("acme") in the **staging** environment. The goal is to understand how every piece of the system connects — the config table, the secret scope, the Databricks recipient, and what the reconcile notebook does with all of it.

By the end you will have:
- An encoding key provisioned in the secret scope
- A `client_config` row inserted
- A Delta table (`acme_match_master`) created by the reconcile notebook
- A Delta Share (`dev_sambatv_acme_matchingmaster`) wired to a recipient

**This tutorial uses staging only.** Catalog: `identity_staging`. Share prefix: `dev_sambatv`.
Do not run these steps against the production catalog (`identity`) without following [How-to: Onboard a New Client](../how-to/01-onboard-new-client.md) instead.

---

## Prerequisites

- Databricks workspace access: `https://dbc-992a5856-b2ed.cloud.databricks.com`
- Permission to write to Databricks secret scope `identity-partner-keys`
- Permission to create recipients in the workspace
- Access to the `identity_staging.match_master` catalog and schema

---

## Step 1 — Create the Encoding Key

Every client gets a unique encoding key stored in the `identity-partner-keys` secret scope. The key is used by the `encode_id` UDF to transform `hh_id` and `sdadid` values into partner-specific opaque tokens before the data lands in the share.

In the Databricks UI, go to **Secrets** (or use the CLI):

```bash
databricks secrets put-secret identity-partner-keys \
  powered-by/prod-acme-powered-by-samba \
  --string-value "your-32-char-random-key-here" \
  --profile <your db profile configured in cli>
```

The key pattern is always: `powered-by/prod-<client_name>-powered-by-samba`.

**Expected outcome:** running the following in a notebook returns the key without error:

```python
dbutils.secrets.get(scope="identity-partner-keys", key="powered-by/prod-acme-powered-by-samba")
# Returns: '[REDACTED]'  ← Databricks masks the value, but no exception = key exists
```

---

## Step 2 — Create the Databricks Recipient

A recipient is the Databricks object that represents the external party you are sharing data with. It holds the activation link or token that the client uses to connect.

In the Databricks UI, navigate to **Delta Sharing → Recipients → New Recipient**.

- Name: `acme-recipient`
- Authentication: databricks (add databricks metastore id provided by the client)

**Expected outcome:** the recipient appears in `SHOW RECIPIENTS` output.

---

## Step 3 — Insert the Client Config Row

Open the ops notebook:
`sambatv-notebooks/identity-matching/ops/client_config_ops.py`

Set the catalog widget to `identity_staging` and run the widget initialization cell first.

Then find the **Add a New Client** section and edit the values:

```python
NEW_CLIENT = dict(
    client_name    = "acme",
    recipient_name = "acme-recipient",
    lookback_days  = 90,
    maids          = "IDFA,AAID",
    hems           = "SHA256",
    ips            = "SHA256",
    cookies        = False,
    samba_tv       = True,
    include_tivo   = False,
    active         = True,
)
```

Run the insert cell.

**Expected outcome:**

```python
spark.sql("SELECT * FROM identity_staging.match_master.client_config WHERE client_name = 'acme'").display()
# Shows one row with active = true
```

---

## Step 4 — Understand What Will Happen Next

You have just inserted a config row. Nothing else has changed yet — no Delta table exists, no share exists. The reconcile notebook creates those.

The reconcile notebook runs daily as part of the `Matching-Master-Export` DAG (06:00 UTC). You can also run it manually to see it in action right now.

Open `sambatv-notebooks/identity-matching/reconcile_client_views.py` and set the widgets:

| Widget | Value |
|---|---|
| `catalog_name` | `identity_staging` |
| `schema_name` | `match_master` |
| `share_prefix` | `dev_sambatv` |
| `force_refresh` | `false` |

Run **Run All**.

**Expected output (watch the cell outputs):**

```
Active clients: ['acme']
Inactive clients: []
Force refresh: False
Validation passed for 1 active client(s)
Existing tables: []           ← no table yet
Existing shares: {}           ← no share yet
  Created share: dev_sambatv_acme_matchingmaster
  Added identity_staging.match_master.acme_match_master to share dev_sambatv_acme_matchingmaster
  Granted RECIPIENT acme-recipient on share dev_sambatv_acme_matchingmaster
Created: identity_staging.match_master.acme_match_master
Reconcile complete: {'created': ['acme'], 'updated': [], 'removed': [], 'skipped': []}
```

---

## Step 5 — Verify the Output

**Check the table exists and has data:**

```sql
SELECT COUNT(*) FROM identity_staging.match_master.acme_match_master;
-- Should return a non-zero row count (subject to staging data availability)
```

**Check the schema:**

```sql
DESCRIBE identity_staging.match_master.acme_match_master;
-- Columns: hh_id, id, match_key_type, uid_firsttime, uid_lasttime
```

**Check the share:**

```sql
SHOW GRANTS ON SHARE `dev_sambatv_acme_matchingmaster`;
-- Should show RECIPIENT acme-recipient with SELECT privilege
```

**Check that IDs are encoded (not raw):**

```sql
SELECT hh_id, id, match_key_type FROM identity_staging.match_master.acme_match_master LIMIT 5;
-- hh_id and samba_tv rows: opaque encoded strings, not raw integers or device IDs
-- MAID/HEM rows: id column contains the original MAID/HEM value (not encoded — by design)
```

---

## Step 6 — Run a Second Time to See Idempotency

Run the reconcile notebook again with the same widgets.

**Expected output:**

```
Skipped (no changes): ['acme']
Reconcile complete: {'created': [], 'updated': [], 'removed': [], 'skipped': ['acme']}
```

The notebook detected that the table already exists, the config has not changed in the last 24 hours, and `force_refresh` is false — so it skipped. No duplicate work, no DDL executed.

---

## Step 7 — Modify Config and Re-run

Now update the config to trigger a refresh. In `client_config_ops.py`, run the "Change lookback window" cell:

```sql
UPDATE identity_staging.match_master.client_config
SET lookback_days = 60, updated_at = current_timestamp()
WHERE client_name = 'acme'
```

Re-run the reconcile notebook.

**Expected output:**

```
Refreshed: identity_staging.match_master.acme_match_master (config changed)
Reconcile complete: {'created': [], 'updated': ['acme'], 'removed': [], 'skipped': []}
```

The notebook detected `updated_at` changed within the last 24 hours — so it refreshed the table data with `INSERT OVERWRITE`. The Delta Share binding was not touched; the client's connection remains valid.

---

## What You Learned

- The `client_config` row is the single source of truth for what a client receives.
- The encoding key must exist in the secret scope before the reconcile notebook runs — validation fails fast if it is missing.
- The reconcile notebook is idempotent: create on first run, refresh if config changed, skip otherwise.
- Modifying a config row triggers a data refresh on the next run automatically via `updated_at`.
- Delta Share bindings (share + recipient grant) are created once and preserved across data refreshes.

---

## Next Steps

- For the same steps in production: [How-to: Onboard a New Client](../how-to/01-onboard-new-client.md)
- To understand the full pipeline that produces `matching_master_us`: [Explanation: Architecture](../explanation/01-architecture.md)
- To understand how encoding works: [Explanation: Encoding Design](../explanation/02-encoding-design.md)
