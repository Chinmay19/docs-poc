---
title: "Onboard a New Client"
description: "Production steps to provision a new partner on Matching Master Delta Share."
---

# How-to: Onboard a New Client

Steps to onboard a new partner to Matching Master Delta Share in **production**.

---

## Prerequisites

- [ ] Contract signed and ID types agreed (check which of MAIDs / HEMs / IPs / samba_tv / TiVo are in scope)
- [ ] Databricks workspace access with permission to write secrets and create recipients
- [ ] `client_name` decided — lowercase alphanumeric and underscores only (e.g. `acme_corp`)
- [ ] Databricks Unity Catalog permissions on `identity.match_master`

---

## Step 1 — Provision the Encoding Key

The key must exist before the config row is inserted. The reconcile notebook validates its presence and fails loudly if it is missing.

```bash
databricks secrets put-secret identity-partner-keys \
  powered-by/prod-<client_name>-powered-by-samba \
  --string-value "<key>" \
  --profile cp-dev
```

Verify:
```python
dbutils.secrets.get(scope="identity-partner-keys", key="powered-by/prod-<client_name>-powered-by-samba")
# No exception = key exists
```

See [Naming Conventions](../reference/05-naming-conventions.md) for the key pattern.

---

## Step 2 — Create the Databricks Recipient

In the Databricks UI: **Delta Sharing → Recipients → New Recipient**.

- Set the name to match what you will put in `recipient_name` in the config row
- Save the activation link — send it to the client after the share is created

---

## Step 3 — Insert the Client Config Row

Open `sambatv-notebooks/identity-matching/ops/client_config_ops.py`.  
Ensure the `catalog_name` widget is set to `identity` (production).

Edit the **Add a New Client** cell:

```python
NEW_CLIENT = dict(
    client_name    = "<client_name>",
    recipient_name = "<recipient_name>",
    lookback_days  = 90,           # adjust per contract
    maids          = "IDFA,AAID",  # or None if not in scope
    hems           = "SHA256",     # or None
    ips            = "SHA256",     # or None — RAW requires explicit approval
    cookies        = False,        # reserved, leave False
    samba_tv       = True,         # or False
    include_tivo   = False,        # or True if contracted
    active         = True,
)
```

Run the insert cell. See [client_config Schema](../reference/01-client-config-schema.md) for all valid values.

**Check compliance before saving:** confirm every ID type in the config is contractually permitted.  
See [Compliance Rules](../reference/04-compliance-rules.md) — particularly the rules for `ips = 'RAW'` and `samba_tv`.

---

## Step 4 — Verify on the Next Reconcile Run

The `Matching-Master-Export` DAG runs daily at 06:00 UTC. After the next run, verify:

```sql
-- Table created
SELECT COUNT(*) FROM identity.match_master.<client_name>_match_master;

-- Share created and recipient granted
SHOW GRANTS ON SHARE `sambatv_<client_name>_matchingmaster`;
```

The reconcile notebook logs output in the Databricks job run. Look for:

```
Created: identity.match_master.<client_name>_match_master
```

If you cannot wait for the scheduled run, trigger a manual reconcile — see [How-to: Force a Refresh](04-force-refresh.md).

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Validation fails with "encoding key not found" | Secret not provisioned or wrong key name | Re-check Step 1 and [Naming Conventions](../reference/05-naming-conventions.md) |
| Validation fails with "no ID types enabled" | All ID type fields are NULL or False | Set at least one of `maids`, `hems`, `ips`, `cookies`, `samba_tv` |
| `client_name` validation error | Capital letters, spaces, or special chars | Use lowercase alphanumeric + underscores only |
| `recipient_name` validation error | `recipient_name` is NULL | Required for active clients — set before inserting |
| Table created but share not visible to client | Activation link not used by client yet | Resend activation link from Databricks UI |
