# Runbook — `ciam_uuid_mapping`

Operational guide for the team that owns the KV Store-backed CIAM GUID ↔
Akamai UUID lookup.

---

## 1. Architecture at a glance

```
  sec_prod_akamai           sec_prod_ciam
        |                          |
        +------- correlate --------+
                    |
                    v
           (ciam_guid, akamai_uuid)
                    |
        merge with existing KV row
       (first_seen min, last_seen max,
        latest-wins for hot fields)
                    |
                    v
        outputlookup append=true
        ciam_uuid_map_writer
                    |
                    v
         KV: ciam_uuid_map (~7M rows)
              ^                   ^
              |                   |
   ciam_to_uuid_lookup     uuid_to_ciam_lookup
        (forward)               (reverse)
              \                   /
               \                 /
                consumer searches
```

Three saved searches keep this running:

| Saved search                          | Schedule         | What it does                                                                                                  |
|---------------------------------------|------------------|---------------------------------------------------------------------------------------------------------------|
| `ciam_uuid_map_incremental_update`    | every 15 minutes | Reads checkpoint from runlog, extracts new pairs, merges + upserts, writes a runlog row.                      |
| `ciam_uuid_map_backfill`              | disabled         | One-shot. Walks 10/14/2025 → now in 24-hour chunks. Same upsert path as the incremental job.                  |
| `ciam_uuid_map_health_monitor`        | every 15 minutes | Reads the runlog and alerts on stale / failed / volume-shifted incremental runs.                              |

---

## 2. First-time install

1. **Pre-flight.** Confirm the user running the saved searches has write
   access to the KV store. The shipped `metadata/default.meta` grants write
   to `admin`, `sc_admin`, and a custom role `ciam_mapping_writer`. Create
   that role (or edit the `.meta` file) before installing if you want
   least-privilege ownership.
2. **Drop the app.** Copy `splunk_app/ciam_uuid_mapping/` into
   `$SPLUNK_HOME/etc/apps/` on the search-head tier (or push via your
   deployer / SHC bundle process). Restart `splunkd`.
3. **Verify the collection exists and is indexed:**

   ```
   | rest /servicesNS/-/-/storage/collections/config/ciam_uuid_map
   ```

   You should see `accelerated_fields.idx_akamai_uuid`,
   `accelerated_fields.idx_updated_at`, etc.
4. **Smoke-test the lookups with no data yet:**

   ```
   | makeresults | eval ciam_guid="not-a-real-guid"
   | lookup ciam_to_uuid_lookup ciam_guid OUTPUT akamai_uuid
   ```

   Should return one row with `akamai_uuid` empty (not an error).
5. **Run the incremental once manually** to confirm the write path:
   open the saved search, "Run" with default time. Then:

   ```
   | inputlookup ciam_uuid_map | head 5
   ```

   should return rows. And:

   ```
   | inputlookup ciam_uuid_map_runlog_lookup | sort - run_at | head 1
   ```

   should show `status=success`.

---

## 3. Backfill (initial population from 10/14/2025)

**Run this exactly once, then disable it again.**

1. Edit `default/savedsearches.conf` (or in the UI), set
   `disabled = 0` on `ciam_uuid_map_backfill`.
2. Dispatch it manually. It will fan out one sub-search per calendar day
   from 10/14/2025 to now. Each chunk uses the same merge logic as the
   incremental job.
3. Watch the runlog:

   ```
   | inputlookup ciam_uuid_map_runlog_lookup
   | where search_name="ciam_uuid_map_backfill"
   | stats count, sum(rows_upserted) as total_rows, max(run_at) as last_chunk
       by status
   ```

4. When `total_rows` is in the expected range (a few million for the full
   window) and there are no `status=failed` rows, set `disabled = 1` again.
5. Confirm row count:

   ```
   | inputlookup ciam_uuid_map | stats count
   ```

---

## 4. Day-2 operations

### "How do I see what changed in the last hour?"

```
| inputlookup ciam_to_uuid_lookup where updated_at > relative_time(now(), "-1h")
| stats count by source
```

### "An incremental run failed — what now?"

1. Check the most recent runlog entry:

   ```
   | inputlookup ciam_uuid_map_runlog_lookup
   | sort - run_at | head 5
   | table run_at search_name status window_earliest window_latest
           rows_upserted error_message
   ```

2. The next scheduled run will pick up where the last *successful* run
   ended (because `mapping_checkpoint_earliest` reads `max(window_latest)
   where status="success"`), so a single failure won't lose data — the
   following run will simply have a wider window.

3. If failures persist, the usual suspects are:

   - KV store quota exceeded — check `splunkd.log` for
     `KvStoreLookup ... quota`.
   - One of the source indexes (`sec_prod_akamai`, `sec_prod_ciam`)
     was decommissioned or renamed.
   - Search-head capacity — long correlation searches may queue.

### "How do I force a one-key refresh?"

```
| makeresults
| eval ciam_guid="<the-guid>", _key="<the-guid>",
       akamai_uuid="<the-uuid>",
       first_seen=now(), last_seen=now(),
       source="manual", updated_at=now()
| outputlookup append=true ciam_uuid_map_writer
```

### "How do I delete a single row?"

```
| inputlookup ciam_uuid_map where _key="<the-guid>"
| outputlookup ciam_uuid_map_writer
| eval _key="<the-guid>"
```

…actually deleting through SPL is cumbersome. Prefer the REST endpoint:

```
curl -ku admin:... -X DELETE \
  "https://<sh>:8089/servicesNS/nobody/ciam_uuid_mapping/storage/collections/data/ciam_uuid_map/<the-guid>"
```

### "How do I do a full rebuild?"

A full rebuild is destructive. Only do this if the collection is corrupt or
the conflict-rule has changed and we need to start clean.

1. Take a backup:

   ```
   | inputlookup ciam_uuid_map | outputlookup ciam_uuid_map_backup_YYYYMMDD.csv
   ```

2. Truncate the collection (REST):

   ```
   curl -ku admin:... -X DELETE \
     "https://<sh>:8089/servicesNS/nobody/ciam_uuid_mapping/storage/collections/data/ciam_uuid_map"
   ```

3. Re-enable and run `ciam_uuid_map_backfill`.
4. Disable `ciam_uuid_map_backfill`.
5. Verify count vs. backup.

---

## 5. Monitoring

`ciam_uuid_map_health_monitor` raises an alert when **any** of:

- the most recent incremental run is more than 60 minutes old
  (`check_stale=1`),
- the most recent incremental run has `status != "success"`
  (`check_failed=1`),
- the most recent run upserted < 1 row while the trailing-6 average
  was > 10 (`check_volume_drop=1` — extraction broken, or one of the
  source indexes is empty),
- the most recent run upserted > 10× the trailing-6 average
  (`check_volume_spike=1` — runaway window, likely a missed
  schedule that exploded into a 24-hour catch-up).

Connect `action.email.to` to your on-call distribution list, or replace
with a webhook to Slack / PagerDuty.

---

## 6. Performance notes

- **At 7M rows the indexes matter.** With `idx_akamai_uuid`, the reverse
  lookup is sub-second. Without it, expect 30–90 s per `lookup`.
- **`lookup` vs `inputlookup`.** Per-event enrichment in user searches
  should always use `| lookup ciam_to_uuid_lookup ...`. The KV store will
  only fetch the rows whose keys appear in the search results, not the
  whole collection. Use `inputlookup` only when you genuinely need the
  full table (audit / dump).
- **Incremental window size.** 20 minutes is conservative. If
  `events_in` per run is regularly > 50k, shrink to 10 minutes and run
  every 5; if it's tiny, push to 60 minutes / hourly to reduce dispatch
  overhead.
- **Avoid `| join` on top of the lookup.** That defeats the whole point
  of moving to a KV store. Use `| lookup` for enrichment.
