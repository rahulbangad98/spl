# Example SPL Usage for Consumers

Copy-paste recipes for using the `ciam_uuid_map` lookup in your dashboards
and saved searches. These replace the cross-index `join` patterns the
ticket flagged as too slow / too costly.

---

## Forward: CIAM GUID → Akamai UUID

```
index=sec_prod_ciam sourcetype="ciam:transmit" earliest=-15m latest=now
| eval ciam_guid='context.acmGuid'
| lookup ciam_to_uuid_lookup ciam_guid
    OUTPUT akamai_uuid last_seen ip_at_last_seen ua_at_last_seen
| where isnotnull(akamai_uuid)
| stats count by ciam_guid akamai_uuid
```

The `OUTPUT` clause is the contract — you can omit fields you don't need
to keep result sets small.

---

## Reverse: Akamai UUID → CIAM GUID

```
index=sec_prod_akamai "userRiskData.uuid"=* earliest=-15m latest=now
| eval akamai_uuid='userRiskData.uuid'
| lookup uuid_to_ciam_lookup akamai_uuid
    OUTPUT ciam_guid partial_username last_seen
| where isnotnull(ciam_guid)
| stats count by akamai_uuid ciam_guid partial_username
```

---

## Replacing a cross-index `join`

**Old pattern (slow / costly — what the ticket asks us to retire):**

```
index=sec_prod_akamai ...
| join type=left userRiskData.uuid
    [search index=sec_prod_ciam ...
     | rename context.acmGuid as ciam_guid, userRiskData.uuid as uuid]
```

**New pattern:**

```
index=sec_prod_akamai "userRiskData.uuid"=* earliest=-1h latest=now
| eval akamai_uuid='userRiskData.uuid'
| lookup uuid_to_ciam_lookup akamai_uuid OUTPUT ciam_guid partial_username
| stats count by ciam_guid akamai_uuid partial_username
```

The lookup short-circuits the join entirely; it touches only the rows of
the KV store whose key matches an event in the result set.

---

## Filter by recency / source

```
| inputlookup ciam_to_uuid_lookup
    where updated_at > relative_time(now(), "-1h")
    AND source = "incremental"
| eval updated_at_human = strftime(updated_at, "%Y-%m-%d %H:%M:%S")
| table ciam_guid akamai_uuid updated_at_human
```

The `where` clause is pushed down to MongoDB by Splunk because
`updated_at` and `source` are both in `accelerated_fields.idx_source_updated`.

---

## "Mapping is missing for this event" diagnostic

```
index=sec_prod_akamai "userRiskData.uuid"=* earliest=-15m
| eval akamai_uuid='userRiskData.uuid'
| lookup uuid_to_ciam_lookup akamai_uuid OUTPUT ciam_guid
| where isnull(ciam_guid)
| stats count by akamai_uuid
```

If a UUID legitimately lacks a CIAM counterpart (e.g. failed login that
never reached Transmit), it will not be in `ciam_uuid_map`. That is by
design — the extraction filters to login *successes* on both sides.

---

## Cardinality / data quality check

```
| inputlookup ciam_uuid_map
| stats dc(ciam_guid)   as distinct_guids,
        dc(akamai_uuid) as distinct_uuids,
        count           as total_rows
| eval guids_per_uuid = round(distinct_guids / distinct_uuids, 4)
```

`distinct_guids == total_rows` always (because `_key = ciam_guid`).
`guids_per_uuid > 1.0` means at least one Akamai UUID is mapped to multiple
CIAM GUIDs, which can be valid (re-enrolled customer) but is worth
investigating if the ratio jumps suddenly.

---

## Stale rows (no login in N days)

```
| inputlookup ciam_uuid_map where last_seen < relative_time(now(), "-30d")
| stats count by source
```

You may eventually want a retention saved search that deletes rows whose
`last_seen` is older than your data-retention policy. That is intentionally
not part of this app — define the policy first, then add a DELETE search.
