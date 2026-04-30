---
title: "Compliance Rules"
description: "Non-negotiable export rules for sdid, sdadid, hhid, and IP delivery through the Delta Share system."
---

# Reference: Compliance Rules

These rules are non-negotiable for any external data delivery through the Delta Share system. Violations must be flagged before a client is onboarded or a config change is applied.

---

## Hard Rules

| ID type | Rule |
|---|---|
| `sdid` (internal samba ID) | **Never export** — raw or encoded, in any form |
| `sdadid` (Samba TV device ad ID) | **Always partner-encoded** before delivery. `samba_tv = true` is safe because the reconcile notebook always calls `encode_id` on this type. |
| `hhid` (household ID) | **Always partner-encoded** before delivery. The reconcile notebook encodes `hh_id` in the CTE for every row. |
| Raw IPs | **Do not share externally by default.** SHA256 hash is the standard. `RAW` is only permitted with explicit contractual approval. |

---

## IP Hashing

The default for IP delivery is `SHA256`. The following methods are supported:

| `ips` config value | What is delivered |
|---|---|
| `SHA256` | `sha2(ip, 256)` |
| `MD5` | `md5(ip)` |
| `SHA1` | `sha1(ip)` |
| `RAW` | Raw IP address — requires explicit contractual and legal approval before use |
| `NULL` | IPs not included |

Use `SHA256` unless the client has a specific contractual requirement for another method.

---

## Encoding

Partner encoding is applied by the `encode_id` UDF:

```sql
identity.match_master.encode_id(value, partner_code)
```

The `partner_code` for each client is stored in Databricks secret scope `identity-partner-keys` under the key `powered-by/prod-<client_name>-powered-by-samba`. The encoding key is never written to any table, share, or log — it is read from the secret scope at runtime and embedded only in the query body (which Delta Share recipients cannot inspect).

---

## What Is Safe to Expose Without Encoding

| ID type | Can be delivered as-is |
|---|---|
| MAID (AAID, IDFA, CTV device IDs) | Yes — device ad IDs are designed for external use |
| HEMs (MD5, SHA256 hashes) | Yes — already hashed at ingestion |
| Hashed IPs | Yes — only the hash is delivered |

---

## Review Checklist Before Onboarding

- [ ] No `sdid` in any config or query — this column does not exist in `matching_master_us` and is blocked at the source
- [ ] `samba_tv = true` only if contracted — `sdadid` is exposed (encoded)
- [ ] `ips` is not `RAW` unless explicitly approved in writing
- [ ] `hhid` is always encoded — the reconcile notebook handles this automatically, but confirm encoding key exists in secret scope before activating
- [ ] `include_tivo = true` only if TiVo data is in scope for the client
