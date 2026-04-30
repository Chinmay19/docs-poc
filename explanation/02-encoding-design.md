---
title: "Encoding Design"
description: "Why and how hh_id and sdadid are partner-encoded before delivery, and where in the pipeline it happens."
---

# Explanation: Encoding Design

Before any identity data leaves Samba's systems via Delta Share, household IDs and Samba device ad IDs are transformed into opaque, partner-specific tokens. This page explains why that encoding exists, how it is implemented, and where in the pipeline it happens.

---

## Why Encoding

**`hh_id` (household ID)** is an internal Samba identifier. Delivering it raw to external partners would allow them to correlate Samba household graphs across different client relationships — essentially building a cross-client identity spine they were never contracted for. Partner-specific encoding breaks that linkage: two clients receiving data for the same household get different encoded values and cannot join them.

**`sdadid` (Samba TV device ad ID)** is a persistent device identifier tied to a TV. Exposing it raw would allow external tracking of individual devices outside the contracted use case. Encoding it per-partner limits its usefulness to the specific partner relationship.

The encoding is deterministic per `(value, partner_code)` pair — the same input always produces the same output for a given partner. This means the encoded value is stable across weekly refreshes, which is necessary for partners to join on it across deliveries.

---

## The Encoding Function

```sql
identity.match_master.encode_id(value STRING, partner_code STRING) → STRING
```

This is a Unity Catalog UDF. It takes the raw value and a per-client key and returns an encoded string. The UDF implementation lives in the `identity.match_master` schema.

---

## Where Encoding Keys Are Stored

Each client has a unique encoding key stored in the Databricks secret scope:

- **Scope**: `identity-partner-keys`
- **Key pattern**: `powered-by/prod-<client_name>-powered-by-samba`

The key is read at runtime by the reconcile notebook:

```python
partner_code = dbutils.secrets.get(scope=SECRET_SCOPE, key=f"powered-by/prod-{client_name}-powered-by-samba")
```

It is never written to any table, log, or share artifact. Databricks masks the value in all notebook outputs. The encoding key exists only in the secret scope and in the in-memory query string during execution.

---

## Where Encoding Happens in the Query

The reconcile notebook builds a SQL query for each client using a CTE pattern. Encoding is applied in two places:

**1. `hh_id` — encoded once for all rows via CTE:**

```sql
WITH encoded_hh AS (
    SELECT
        identity.match_master.encode_id(hh_id, '<partner_code>') AS hh_id,
        id AS raw_id,
        type,
        match_key_type,
        uid_firsttime,
        uid_lasttime
    FROM matching_master_latest
    WHERE ...
)
```

By encoding `hh_id` once in the CTE, the UDF is called only once per row regardless of how many ID type branches the client has. This is a deliberate performance optimization — calling `encode_id` in every branch of a `UNION ALL` would multiply UDF invocations by the number of branches.

**2. `sdadid` (samba_tv rows) — `id` encoded per branch:**

```sql
SELECT
    e.hh_id,   -- already encoded by CTE
    identity.match_master.encode_id(e.raw_id, '<partner_code>') AS id,
    ...
FROM encoded_hh e
WHERE e.type IN ('sdadid')
```

For `samba_tv` rows, both `hh_id` and `id` are encoded. `hh_id` comes pre-encoded from the CTE; `id` (the device ID) is encoded in the branch itself.

**3. TiVo rows — both `hh_id` and `id` encoded:**

```sql
SELECT
    identity.match_master.encode_id(t.hh_id, '<partner_code>') AS hh_id,
    identity.match_master.encode_id(sha1(t.id), '<partner_code>') AS id,
    ...
FROM matching_master_tivo_us t
```

TiVo rows are fetched from their own source table (not the `encoded_hh` CTE), so both values are encoded inline. TiVo `id` is SHA1-hashed before encoding as an additional obfuscation step.

---

## What Is Not Encoded

| ID type | Why not encoded |
|---|---|
| MAIDs (AAID, IDFA, CTV device IDs) | Device ad IDs are designed for external use; encoding would break their utility for the partner |
| HEMs (MD5/SHA256 email hashes) | Already one-way hashed at ingestion; encoding would make them unusable for matching |
| Hashed IPs | The hash itself is the privacy mechanism; encoding would stack unnecessarily |

Raw IPs are the exception: they are a special case governed by [Compliance Rules](04-compliance-rules.md) and should not be delivered without explicit approval regardless of encoding.

---

## Implications for Engineers

- **The encoding key in the query is a secret.** The generated SQL contains the partner code as a string literal. It must never be logged, printed, or written to a shared artifact. The reconcile notebook avoids this by design — the `generate_select_sql` function returns SQL that is passed directly to `spark.sql()` without being stored.

- **Changing an encoding key invalidates the client's history.** If the key for a client is rotated, all previously encoded values change. The client would no longer be able to join historical deliveries to the new output. Key rotation should only happen if the client explicitly requests it and understands the consequence.

- **Delta Share recipients cannot inspect the query.** When a table is shared via Delta Sharing, the recipient accesses the data through the share — they see the encoded output, not the SQL that produced it. The encoding key is never exposed to the recipient.
