---
title: "ID Type Reference"
description: "Maps client_config ID fields to raw type values in matching_master_us and describes how each ID is handled before delivery."
---

# Reference: ID Type Reference

This page maps the `client_config` ID fields to the raw `type` values in `matching_master_us`, and describes how each ID is handled before it lands in a client's Delta table.

Source: `ID_TYPE_CLASSIFICATION` dict in `sambatv-notebooks/identity-matching/reconcile_client_views.py`

---

## ID Categories

### MAIDs (`maids` column)

Sub-type values are comma-separated (e.g. `'IDFA,AAID'`).

| Config sub-type | Raw `type` values in `matching_master_us` | Delivery in client table |
|---|---|---|
| `AAID` | `spring_aaid`, `xandr_aaid`, `tap_hardware_android_ad_id` | As-is (raw MAID) |
| `IDFA` | `spring_idfa`, `xandr_idfa`, `tap_hardware_idfa` | As-is (raw MAID) |
| `CTV` | `spring_did`, `tap_hardware_tv`, `xandr_dynamicdevice`, `xandr_openudid`, `xandr_rida`, `xandr_sha1`, `xandr_windowsadid` | As-is (raw CTV device ID) |

MAIDs and CTV IDs are **not encoded** — they are delivered as the original device identifiers.

---

### HEMs (`hems` column)

Sub-type values are comma-separated (e.g. `'SHA256,MD5'`).

| Config sub-type | Raw `type` values in `matching_master_us` | Delivery in client table |
|---|---|---|
| `MD5` | `liveintent_hem_md5` | As-is (pre-hashed MD5 HEM) |
| `SHA256` | `liveintent_hem_sha256` | As-is (pre-hashed SHA256 HEM) |

HEMs are already hashed at ingestion time — they are delivered as the stored hash value, not re-hashed.

---

### IPs (`ips` column)

Single value (not comma-separated).

| Config value | Raw `type` values | Delivery in client table |
|---|---|---|
| `SHA256` | `ip` | `sha2(raw_id, 256)` |
| `MD5` | `ip` | `md5(raw_id)` |
| `SHA1` | `ip` | `sha1(raw_id)` |
| `RAW` | `ip` | Raw IP address — requires explicit contractual approval |

See [Compliance Rules](04-compliance-rules.md) for IP delivery constraints.

---

### samba_tv (`samba_tv` column)

| Config value | Raw `type` values | Delivery in client table |
|---|---|---|
| `true` | `sdadid` | `encode_id(raw_id, partner_code)` — always partner-encoded |

`sdadid` is the Samba TV device ad ID. It is always encoded; raw `sdadid` is never deliverable externally. See [Compliance Rules](04-compliance-rules.md).

---

### TiVo (`include_tivo` column)

| Config value | Source table | Delivery in client table |
|---|---|---|
| `true` | `identity.match_master.matching_master_tivo_us` | `hh_id` = encoded; `id` = `encode_id(sha1(raw_id), partner_code)` |

TiVo data is joined via `UNION ALL` and has `match_key_type = 'samba_tv'` in the client table.

---

## Output Schema

All client Delta tables share the same schema regardless of which ID types are enabled:

| Column | Description |
|---|---|
| `hh_id` | Partner-encoded household ID |
| `id` | The match key (MAID, HEM hash, hashed/raw IP, or encoded samba_tv/TiVo ID) |
| `match_key_type` | Category label: `maid`, `hem`, `ip`, or `samba_tv` |
| `uid_firsttime` | Timestamp when this ID was first seen in the graph |
| `uid_lasttime` | Timestamp when this ID was last seen in the graph |

The `match_key_type` column reflects the logical category, not the raw `type` value. For example, all MAID sub-types (`AAID`, `IDFA`, `CTV`) appear as `match_key_type = 'maid'`.
