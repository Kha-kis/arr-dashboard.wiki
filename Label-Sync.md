# Label Sync Guide

Label Sync mirrors a tag from one service onto a tag or label in another. Pick a source service and tag (e.g., a "kids" tag in Sonarr), pick a destination service and tag (e.g., a "kids" label in Plex), and Label Sync keeps the destination in sync. Works any-to-any across Sonarr, Radarr, Plex, Jellyfin, and Emby — including same-service rules.

## Overview

A Label Sync rule is a directed mapping:

```
[Source]                    [Destination]
  Sonarr "kids" tag    ──→    Plex "kids" label
  Plex "favorites"     ──→    Sonarr "favorites" tag
  Sonarr (instance A)  ──→    Sonarr (instance B)
```

The workflow is:

1. **Configure** — Define a rule with source service + source tag and destination service + destination instance + destination tag
2. **Match** — On a 5-minute scheduler tick (with a 60-minute per-rule cooldown), Label Sync reads tagged items from the source and resolves them to items on the destination
3. **Apply** — The destination tag/label is created if absent and merged additively onto matched items

Label Sync is the propagation half of the auto-tag/sync pipeline. Pair it with [[Auto-Tagger]] if you want criteria-based tagging at the source plus mirroring to other services.

---

## Getting Started

### Prerequisites

You need at least one source instance and one destination instance configured in Settings:

- **Sonarr / Radarr** — for *arr-side tags
- **Plex / Jellyfin / Emby** — for media-server-side labels

A rule can use any service as either source or destination, including same-service rules (e.g., Sonarr → Sonarr to mirror tags between two Sonarr instances).

### Access Label Sync

1. Log in to Arr Dashboard
2. Click **Label Sync** in the sidebar (Maintenance section)
3. The page lists your existing rules with last-run status and a "Run now" button per rule

---

## How It Works

### Source and Destination

Each rule declares:

| Field | Description |
|-------|-------------|
| **Source Service** | One of `sonarr`, `radarr`, `plex`, `jellyfin`, `emby` |
| **Source Instance** | A specific instance, or "all instances of this service" |
| **Source Tag Name** | The tag/label to read from the source |
| **Destination Service** | One of `sonarr`, `radarr`, `plex`, `jellyfin`, `emby` |
| **Destination Instance** | A specific instance (always required) |
| **Destination Tag Name** | The tag/label to apply on the destination (created if absent) |

The destination is always a single specific instance. The source can be a single instance or all enabled instances of a service — the latter is convenient for users running multiple Sonarrs (e.g., 1080p + 4K) who want both to feed a single Plex instance.

### Cross-Service Identity Matching

When source and destination are different services, Label Sync needs to match items across systems. It does this via TMDb ID, populated during the regular library/cache sync. An item without a TMDb ID on either side cannot be cross-mapped, so it will not receive the destination tag.

For same-service rules (e.g., Sonarr → Sonarr or Plex → Plex), the matching uses the service's native identity (item ID).

### Additive Merge

Tags are always merged into the destination's existing tag list — never replaced. If an item already has the destination tag, the rule is a no-op for that item.

### What Label Sync Does NOT Do

- **No removal.** If a source item loses its tag later, Label Sync does not remove the destination tag. This is a deliberate v1 limitation; bidirectional state tracking would change the rule's surface significantly.
- **No conflict resolution.** Multiple rules writing different destination tags to the same item will all apply additively. There is no "last writer wins" mode.
- **No filtering.** Unlike [[Auto-Tagger]], Label Sync has no criteria DSL — it propagates an existing tag verbatim. If you need filtering (e.g., "only sync the kids tag for items also tagged 'family'"), use Auto-Tagger to seed a more specific source tag and sync that.

### Scheduler

A scheduler runs every 5 minutes and selects rules that are either:

- Never run (no `lastRunAt`), or
- Last run more than 60 minutes ago

For each due rule, the scheduler executes the source → destination flow and persists the result.

### Concurrency

Two ticks of the scheduler cannot overlap (a singleton in-flight guard skips the second). Within a tick, rules execute serially.

---

## Configuration

### Creating a Rule

1. Click **Add Rule** on the Label Sync page
2. Give the rule a **Name** (shown in the rules list and scheduler logs)
3. Pick **Source Service** from the dropdown (Sonarr, Radarr, Plex, Jellyfin, Emby)
4. Pick **Source Instance** — either a specific instance, or "all instances" of the source service
5. Enter the **Source Tag Name** — the tag/label name on the source side (case-sensitive)
6. Pick **Destination Service** from the dropdown
7. Pick **Destination Instance** — always a specific instance (required)
8. Enter the **Destination Tag Name** — the tag/label to write. Created automatically on the destination if it does not exist.
9. Toggle **Enabled** — disabled rules are skipped by the scheduler
10. Save the rule

### Run Now

Each rule has a **Run now** button that executes the rule immediately and persists the result (`lastRunAt`, `lastRunStatus`, `lastRunMessage`).

---

## Composition with Auto-Tagger

Label Sync propagates tags. [[Auto-Tagger]] creates tags. Together they form a two-stage pipeline:

```
[Auto-Tagger]                       [Label Sync]
  Genre = "Anime" rule    ──→        Sonarr "Anime" tag    ──→        Plex "Anime" label
  CF Score > 1000 rule    ──→        Radarr "Premium" tag  ──→        Jellyfin "Premium" label
```

This split keeps each engine focused. Auto-Tagger handles "when should this tag exist?" (criteria-based). Label Sync handles "where else should this tag live?" (propagation).

You can also use Label Sync standalone if you tag items manually in Sonarr/Radarr/Plex and want those tags mirrored elsewhere.

---

## Operations

### Status and Telemetry

Each rule row on the Label Sync page shows:

| Field | Meaning |
|-------|---------|
| **Last Run At** | Timestamp of the last execution (scheduled or on-demand) |
| **Last Run Status** | `success` (all items propagated), `partial` (some items failed), or `failed` (rule errored before any propagation) |
| **Last Run Message** | A breakdown like `"Scanned 2 source instances, found 47 tagged items, matched 42 on destination, applied 38 labels (4 already had it)"` or a failure reason |

### Internal Run Totals

The executor tracks five counts per run, exposed in the run message:

| Counter | Meaning |
|---------|---------|
| `sourceInstancesScanned` | How many source instances were walked |
| `taggedItemsFound` | Total source items carrying the source tag |
| `destMatchesFound` | Source items that resolved to a destination item |
| `labelsApplied` | Items where the destination tag was actually written (excludes items that already had it) |
| `failures` | Items that errored during the destination write |

A `partial` status means `failures > 0` but at least one application succeeded. A `failed` status means the entire run errored before any application.

---

## Best Practices

### Use Stable Tag Names

Source and destination tag names are stored verbatim. Renaming a tag on the source means the rule stops matching until you update the rule (or rename the source tag back). Pick names you intend to keep.

### Pair with Auto-Tagger for Criteria-Driven Workflows

If you find yourself manually tagging items in Sonarr/Radarr just so Label Sync can propagate the tag, [[Auto-Tagger]] is the better tool. Define the criteria once, let Auto-Tagger maintain the source tag, let Label Sync handle the rest.

### Verify Library Cache Coverage Before Going Wide

Cross-service rules depend on TMDb IDs being populated in both source and destination caches. If either cache is missing TMDb IDs, items cannot be cross-mapped. Check Settings → Services for cache health before assuming a rule is broken.

### Treat the Destination as Append-Only

Because Label Sync never removes a tag, the destination accumulates labels over time. This is fine for tags representing fixed truths (e.g., "anime", "kids") but less ideal for transient state ("currently watching"). Use `Run now` after deleting a destination tag to re-establish a clean baseline.

---

## Troubleshooting

### "Rule shows 0 labels applied even though source items have the tag"

**Causes:**

- The source tag name is misspelled or has different casing (tags are case-sensitive on most services)
- TMDb IDs are missing on either side, so cross-service matching fails
- The destination instance does not contain matching items

**Solutions:**

1. Confirm the source tag name matches exactly in the source service (open Settings → Tags in Sonarr/Radarr or the labels list in Plex)
2. Check Settings → Services and refresh the library cache for both source and destination
3. Verify the destination has the items you expect (a Plex library that doesn't include the source content cannot match)

### "Same-service rule (e.g., Sonarr → Sonarr) matches everything"

**Cause:** Same-service rules use native item IDs, not TMDb IDs. If both instances reference the same content but with different IDs (e.g., separate Sonarr DBs), the rule will not match correctly.

**Solution:** Same-service rules work best when both instances share the same underlying content database, or when both share TMDb IDs that can be used as the cross-key. Verify with one or two test items via "Run now" before relying on the rule.

### "Destination tag not appearing in Plex/Jellyfin/Emby"

**Causes:**

- The Plex/Jellyfin/Emby instance's user account does not have permission to write labels
- The tag was applied but the media server's UI is showing cached data

**Solutions:**

1. Confirm the API token configured for the destination instance has write access
2. Refresh metadata for the affected library in the destination service
3. Check the dashboard's Label Sync run message for `labelsApplied` count; if non-zero, the write did happen on the API side

### "Rule shows last_run_status: failed"

**Cause:** The executor errored before any item was processed — typically an unreachable instance, an unsupported service in the URL, or an authentication failure.

**Solutions:**

1. Read the `lastRunMessage` for the specific reason
2. Check Settings → Services for connectivity to both source and destination
3. Verify both instances are enabled

### "I want to remove a destination tag when the source tag is removed"

**Status:** Not supported in v1. Label Sync is additive-only. To remove a destination tag, delete it manually from the destination service.

This is a deliberate v1 limitation — bidirectional sync semantics would require change-tracking infrastructure that is out of scope for the initial release.

---

## API Reference

All endpoints require a session cookie.

### List Rules

```
GET /api/label-sync/rules
```

Returns the user's rules sorted by `createdAt` descending.

### Create Rule

```
POST /api/label-sync/rules
Content-Type: application/json

{
  "name": "Sonarr kids → Plex kids",
  "enabled": true,
  "sourceService": "sonarr",
  "sourceInstanceId": null,
  "sourceTagName": "kids",
  "destService": "plex",
  "destInstanceId": "<plex-instance-uuid>",
  "destTagName": "kids"
}
```

`sourceInstanceId: null` means "all enabled Sonarr instances owned by this user." `destInstanceId` is always a specific instance ID.

Both source and destination instances are validated for ownership and enablement at create time. Returns 404 if either is missing, disabled, or owned by a different user.

### Update Rule

```
PATCH /api/label-sync/rules/:id
Content-Type: application/json

{ "enabled": false }
```

Any subset of fields can be updated. Source/destination changes are re-validated against the user's instances.

### Delete Rule

```
DELETE /api/label-sync/rules/:id
```

### Run Rule On Demand

```
POST /api/label-sync/rules/:id/run
```

Executes the rule immediately and persists `lastRunAt`, `lastRunStatus`, `lastRunMessage`. Disabled rules return HTTP 400 — enable the rule first.

Response shape:

```json
{
  "rule": {
    "id": "...",
    "name": "Sonarr kids → Plex kids",
    "lastRunAt": "2026-05-01T12:34:56Z",
    "lastRunStatus": "success",
    "lastRunMessage": "Scanned 2 source instances, found 47 tagged items, matched 42 on destination, applied 38 labels.",
    ...
  }
}
```
