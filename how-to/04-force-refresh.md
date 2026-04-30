---
title: "Force a Refresh"
description: "Trigger an out-of-cycle data refresh for all active clients without waiting for the next scheduled run."
---

# How-to: Force a Refresh

The reconcile notebook normally skips clients whose config has not changed since the last run. A forced refresh bypasses that check and re-runs `INSERT OVERWRITE` for all active clients, regardless of whether their config changed.

---

## When to Force a Refresh

- A client reports stale or missing data and you cannot wait for the next scheduled Monday run
- You manually updated `matching_master_us` outside the normal weekly pipeline and need clients to see the new data immediately
- You need to verify a config change took effect without waiting 24 hours
- A reconcile run failed mid-way and some clients were not refreshed

---

## Option 1 — Trigger via Airflow DAG (Recommended)

The `Matching-Master-Export` DAG automatically passes `force_refresh = true` on Monday runs. For an out-of-cycle forced refresh, trigger the DAG manually from the Airflow UI.

1. Open the Airflow UI
2. Find the `Matching-Master-Export` DAG
3. **Trigger DAG w/ config** and set:
   ```json
   { "force_refresh": "true" }
   ```

Note: a manual trigger on a non-Monday will skip the weekly BQ→GCS→S3 tasks (the branch operator checks the day of week of the `logical_date`) and run only the reconcile task. That is the correct behavior for a data-only refresh.

---

## Option 2 — Run the Notebook Directly

Open `sambatv-notebooks/identity-matching/reconcile_client_views.py`.

Set the widgets:

| Widget | Production value | Staging value |
|---|---|---|
| `catalog_name` | `identity` | `identity_staging` |
| `schema_name` | `match_master` | `match_master` |
| `share_prefix` | `sambatv` | `dev_sambatv` |
| `force_refresh` | `true` | `true` |

Run **Run All**.

All active clients will be refreshed regardless of `updated_at`.

---

## Expected Output

```
Active clients: ['client_a', 'client_b', ...]
Force refresh: True
Validation passed for N active client(s)
Refreshed: identity.match_master.client_a_match_master (force_refresh)
Refreshed: identity.match_master.client_b_match_master (force_refresh)
...
Reconcile complete: {'created': [], 'updated': ['client_a', 'client_b', ...], 'removed': [], 'skipped': []}
```

No clients should appear in `skipped` when `force_refresh = true`.

---

## Monday Behavior (Automatic)

Every Monday, the DAG passes `force_refresh = true` to the reconcile task automatically:

```python
"force_refresh": "{{ 'true' if logical_date.weekday() == 0 else 'false' }}",
```

This ensures all client tables are fully repopulated after the new weekly partition lands in `matching_master_us`. No manual action is needed on Mondays.
