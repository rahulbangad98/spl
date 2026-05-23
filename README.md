# spl — `ciam_uuid_mapping` Splunk app

A Splunk app that delivers a **KV Store-backed lookup** mapping
**CIAM GUID ↔ Akamai UUID**, populated incrementally from
`sec_prod_akamai` and `sec_prod_ciam`.

It replaces the existing CSV-based job
(`| outputlookup login_ok_uuids.csv`) with a centralized,
upsert-maintained KV Store collection that scales to 7M+ rows and
exposes both forward and reverse lookups.

---

## Repository layout

```
spl/
├── README.md                          # this file
├── docs/
│   ├── schema.md                      # KV collection fields + indexes + conflict rule
│   ├── runbook.md                     # install, backfill, day-2 ops, full-rebuild
│   └── example_spl.md                 # consumer recipes (replace cross-index joins)
└── splunk_app/
    └── ciam_uuid_mapping/             # drop-in Splunk app
        ├── default/
        │   ├── app.conf
        │   ├── collections.conf       # ciam_uuid_map + ciam_uuid_map_runlog
        │   ├── transforms.conf        # forward + reverse lookup definitions
        │   ├── macros.conf            # reusable SPL fragments
        │   ├── savedsearches.conf     # incremental + backfill + health monitor
        │   └── data/ui/nav/default.xml
        ├── metadata/
        │   └── default.meta           # RBAC: read=*, write=admins/writers
        └── searches/                  # standalone .spl files (macro-free)
            ├── 01_extract_pairs_incremental.spl
            ├── 02_upsert_tail.spl
            ├── 03_backfill_one_shot.spl
            ├── 04_health_monitor.spl
            └── 05_consumer_examples.spl
```

---

## Install

```bash
# from a search head (or via a SHC deployer / app deployment server):
cp -R splunk_app/ciam_uuid_mapping $SPLUNK_HOME/etc/apps/
$SPLUNK_HOME/bin/splunk restart
```

The app ships disabled-by-default for the **backfill** search and
enabled for the **incremental update** + **health monitor**. See
[`docs/runbook.md`](docs/runbook.md) for the first-run smoke-test, the
one-shot backfill procedure, and operational checks.

---

## What's in the box

| Artifact                          | Purpose                                                                                                       |
|-----------------------------------|---------------------------------------------------------------------------------------------------------------|
| `ciam_uuid_map`                   | KV Store collection. Primary key = CIAM GUID. Indexed on `akamai_uuid` (reverse), `updated_at`, `last_seen`.  |
| `ciam_uuid_map_runlog`            | KV Store collection. One row per scheduled run. Drives the health monitor and the incremental checkpoint.     |
| `ciam_to_uuid_lookup`             | Lookup definition — input `ciam_guid`, outputs `akamai_uuid` and metadata.                                    |
| `uuid_to_ciam_lookup`             | Reverse lookup — input `akamai_uuid`, outputs `ciam_guid` and metadata.                                       |
| `ciam_uuid_map_incremental_update`| Saved search, every 15 min. Extracts new pairs, merges with existing rows, upserts. Never wipes.              |
| `ciam_uuid_map_backfill`          | Saved search, **disabled by default**. One-shot population from 10/14/2025 → now, one calendar day at a time. |
| `ciam_uuid_map_health_monitor`    | Saved search, every 15 min. Alerts on stale / failed / volume-shifted runs.                                   |

---

## Mapping ticket acceptance criteria → delivered artifacts

| Acceptance criterion                                                                          | Where it lives                                                                                                            |
|-----------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| Centralized KV-store-backed mapping, packaged as a collection + lookup definition             | `default/collections.conf`, `default/transforms.conf`                                                                     |
| Schema with at least `ciam_guid`, `akamai_uuid`, `last_seen`, `updated_at`                    | `default/collections.conf` + [`docs/schema.md`](docs/schema.md)                                                           |
| 7M+ rows with acceptable lookup latency                                                       | `accelerated_fields.*` in `default/collections.conf`; reverse lookup keyed by `idx_akamai_uuid`                           |
| Append + update every run, **never wipe** the collection                                      | `mapping_merge_and_upsert` macro → `outputlookup append=true` with `_key = ciam_guid`. See [`docs/schema.md`](docs/schema.md) "Conflict rule"|
| Operational pipeline that extracts from both indexes, normalizes, dedupes, validates          | `mapping_extract_pairs` macro (mirrors the team's validated correlation: 2-second bin + shared session/ip/tltsid/token/ua)|
| Scheduled (15 min / hourly) and incremental (no full-history rescan)                          | `ciam_uuid_map_incremental_update` saved search; checkpointing via `mapping_checkpoint_earliest` macro + `ciam_uuid_map_runlog` |
| RBAC for read vs. write                                                                       | `metadata/default.meta` (read = all users, write = `admin`, `sc_admin`, `ciam_mapping_writer`)                            |
| Monitoring / alerting on failures + volume shifts                                             | `ciam_uuid_map_health_monitor` saved search (4 checks: stale, failed, volume drop, volume spike)                          |
| Documentation, example SPL, runbook, conflict rules, full-rebuild procedure                   | `docs/schema.md`, `docs/runbook.md`, `docs/example_spl.md`, `searches/05_consumer_examples.spl`                            |

---

## Quick start for consumers

After install, replace your old cross-index `join` patterns with a
`lookup`:

```
index=sec_prod_akamai "userRiskData.uuid"=* earliest=-15m latest=now
| eval akamai_uuid='userRiskData.uuid'
| lookup uuid_to_ciam_lookup akamai_uuid OUTPUT ciam_guid partial_username
| stats count by akamai_uuid ciam_guid partial_username
```

More patterns in [`docs/example_spl.md`](docs/example_spl.md) and
`splunk_app/ciam_uuid_mapping/searches/05_consumer_examples.spl`.

---

## How the upsert behavior works (the requirement that needed extra care)

The ticket calls out specifically:

> KV store will need to have the feature to be able to append to current,
> and update/add every time query is ran.

This is implemented as follows:

1. The maintenance saved search extracts a small batch of new pairs
   (one rolling 20-minute window).
2. `mapping_merge_and_upsert` does a `| lookup ciam_uuid_map_writer
   ciam_guid OUTPUT ...` against the existing collection — bringing the
   *current* row alongside the new one for every key in the batch.
3. The two are merged with explicit rules: `first_seen` keeps the
   earlier value; `last_seen` keeps the later value; "hot" fields
   (`akamai_uuid`, `ip_at_last_seen`, `ua_at_last_seen`, `http_status`,
   `waf_action`) take the side with the newer `last_seen`;
   `partial_username` is a coalesce.
4. `_key` is set to `ciam_guid` and the rows are written with
   `outputlookup append=true ciam_uuid_map_writer`. With `append=true`,
   matching keys are **updated in place** and new keys are inserted —
   crucially, **rows that aren't in the batch are not touched**, so the
   collection is never replaced.

The same path is used by the incremental search, the manual one-row
refresh, and the chunked backfill — there is exactly one merge + upsert
implementation, in [`default/macros.conf`](splunk_app/ciam_uuid_mapping/default/macros.conf).
