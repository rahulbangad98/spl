# `ciam_uuid_map` — Schema Reference

The KV Store collection `ciam_uuid_map` is the source of truth for the CIAM
GUID ↔ Akamai UUID mapping.

## Primary key

`_key` is set to the **CIAM GUID** at write time. This is what makes the
maintenance pipeline an upsert: writing a row whose `_key` already exists
updates the existing document; writing a new `_key` inserts. The collection
is never truncated by normal runs.

## Fields

| Field              | Type   | Required | Description                                                                                          |
|--------------------|--------|----------|------------------------------------------------------------------------------------------------------|
| `_key`             | string | yes      | Equals `ciam_guid`. Drives the upsert.                                                               |
| `ciam_guid`        | string | yes      | Source: `context.acmGuid` from `index=sec_prod_ciam`.                                                |
| `akamai_uuid`      | string | yes      | Source: `userRiskData.uuid` from `index=sec_prod_akamai`.                                            |
| `first_seen`       | number | yes      | Epoch seconds. The earliest correlated login-success time we have ever observed for this `_key`.     |
| `last_seen`        | number | yes      | Epoch seconds. The most recent correlated login-success time. Refreshed every run if newer.          |
| `ip_at_last_seen`  | string | no       | IP from the side (CIAM or WAF) whose row contributed `last_seen`.                                    |
| `ua_at_last_seen`  | string | no       | User-Agent from the same side.                                                                       |
| `partial_username` | string | no       | `context.partial_username` from CIAM, if available. Useful for analyst pivots.                       |
| `http_status`      | number | no       | HTTP status of the login event that defined `last_seen`.                                             |
| `waf_action`       | string | no       | One of `allow`, `alert`, `monitor`. Never `tarpit` (filtered out at extraction time).                |
| `source`           | string | yes      | Which extraction wrote the row last: `incremental`, `backfill`, or `manual`.                         |
| `updated_at`       | number | yes      | Epoch seconds at the moment of the last write. Drives monitoring + checkpointing.                    |

## Indexes (MongoDB-style, declared in `collections.conf`)

| Index name              | Definition                              | Used by                                                |
|-------------------------|-----------------------------------------|--------------------------------------------------------|
| `idx_akamai_uuid`       | `{"akamai_uuid": 1}`                    | Reverse lookup `uuid_to_ciam_lookup` (UUID → GUID).    |
| `idx_updated_at`        | `{"updated_at": -1}`                    | Health monitor / "rows changed in last N minutes".     |
| `idx_last_seen`         | `{"last_seen": -1}`                     | Staleness reports / retention reviews.                 |
| `idx_source_updated`    | `{"source": 1, "updated_at": -1}`       | Audit: "everything written by the backfill yesterday." |

At 7M+ rows, **dropping any of these indexes will turn lookups into a full
collection scan**. Confirm `splunkd` actually built them after install with:

```
| rest /servicesNS/-/-/storage/collections/config/ciam_uuid_map
| spath path=accelerated_fields output=accelerated_fields
```

## Conflict rule (used by `mapping_merge_and_upsert`)

For an incoming row whose `ciam_guid` already exists in the collection:

- `first_seen` ← `min(existing.first_seen, new.first_login_time)`
- `last_seen`  ← `max(existing.last_seen, new.last_success)`
- The "latest-wins" fields (`akamai_uuid`, `ip_at_last_seen`, `ua_at_last_seen`,
  `http_status`, `waf_action`) take values from whichever side has the newer
  `last_seen`. If the incoming row is newer, we coalesce
  `new` → `existing`; otherwise `existing` → `new`.
- `partial_username` ← `coalesce(new, existing)` (we never want to drop a
  username we already had if the new event didn't include one).
- `source` ← the macro argument (`"incremental"`, `"backfill"`, or `"manual"`).
- `updated_at` ← `now()`.

The chosen rule means: **the most recent successful login wins for the mapped
UUID.** If your team prefers a different conflict policy (e.g. the very first
mapping wins and is immutable), the change is localized to
`mapping_merge_and_upsert` in `default/macros.conf`.

## Companion collection: `ciam_uuid_map_runlog`

One row per scheduled run. Used by:

1. The health monitor — alerts on stale / failed / volume-shifted runs.
2. The incremental search itself — reads `max(window_latest)` of the most
   recent successful run as the next run's `earliest`. This is the
   checkpointing mechanism that lets a missed schedule catch up automatically
   without losing data.

Fields: `run_id`, `search_name`, `window_earliest`, `window_latest`,
`events_in`, `rows_upserted`, `rows_inserted`, `rows_updated`, `duration_sec`,
`status` (`success` or `failed`), `error_message`, `run_at`.
