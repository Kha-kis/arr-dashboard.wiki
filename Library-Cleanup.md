# Library Cleanup Guide

The Library Cleanup feature provides rule-based evaluation of your Sonarr and Radarr libraries with an approval workflow, allowing you to identify and remove unwanted content based on configurable criteria across 40+ condition types including watch data from Plex/Tautulli and request data from Jellyseerr/Overseerr.

## Overview

Library Cleanup automates what you would otherwise do manually: reviewing your library for content that no longer meets your standards and removing it in a controlled, auditable way.

The workflow follows four stages:

1. **Configure** -- Define cleanup rules with conditions, filters, and actions
2. **Evaluate** -- Run a preview to see what matches your rules
3. **Approve** -- Review matched items in the approval queue and approve or reject individually or in bulk
4. **Execute** -- Remove or unmonitor approved items via the Sonarr/Radarr API

Every action is logged for accountability, and the approval step ensures nothing is deleted without your explicit consent.

---

## Getting Started

### Prerequisites

1. At least one **Sonarr** or **Radarr** instance configured in Settings
2. (Optional) **Plex** and/or **Tautulli** for watch-aware cleanup rules
3. (Optional) **Jellyseerr/Overseerr** for request-aware cleanup rules

### Access Library Cleanup

1. Log in to Arr Dashboard
2. Click **Library Cleanup** in the sidebar
3. The page shows your cleanup configuration, rules, approval queue, logs, and statistics

---

## How It Works

### Evaluation Flow

When you run a preview or scheduled evaluation:

1. The system loads your library cache for all configured Sonarr/Radarr instances
2. Enrichment data is pre-fetched from Plex, Tautulli, and Seerr (if configured)
3. Each library item is evaluated against all enabled rules in priority order
4. Items matching a flagging rule are marked for cleanup
5. Items matching a **retention rule** are protected from cleanup regardless of other matches
6. If **Require Approval** is enabled, matched items enter the approval queue
7. If approval is not required, matched items are acted on immediately

### Retention Mode

Rules can be set to **retention mode**, which inverts their behavior: instead of flagging items for cleanup, they protect matching items. This is useful for rules like "Recently Active" that should shield items from deletion even if other rules flag them.

### Scheduled Runs

Cleanup can run automatically on a configurable interval (in hours). Each scheduled run follows the same evaluation flow and respects all safety settings including dry run mode and max removals per run.

### Concurrency Protection

Only one cleanup operation (preview or execution) can run at a time. Attempting to start a second operation while one is in progress returns a 409 Conflict error.

---

## Configuration

### Global Settings

The cleanup configuration is per-user (single-admin application):

| Setting | Description | Default |
|---------|-------------|---------|
| **Enabled** | Master toggle for scheduled cleanup runs | Off |
| **Interval (hours)** | How often automated evaluations run | 24 |
| **Dry Run Mode** | Evaluations flag items but never delete | On |
| **Max Removals Per Run** | Safety cap on items removed in a single execution | 10 |
| **Require Approval** | Items must be approved before deletion (recommended) | Yes |

### Creating Rules

Rules define what content gets flagged for cleanup (or protected via retention mode). Each rule specifies a condition type, parameters, and optional filters.

1. Click **Add Rule** in the cleanup configuration
2. Choose a **Rule Type** from one of the categories below
3. Configure the rule **Parameters** (each type has its own parameter form)
4. Optionally set **Filters** to narrow scope:
   - **Service Filter** -- Limit to Sonarr or Radarr only
   - **Instance Filter** -- Limit to specific instances
   - **Exclude Tags** -- Skip items with certain Sonarr/Radarr tags
   - **Exclude Titles** -- Skip items matching title patterns
   - **Plex Library Filter** -- Limit to specific Plex libraries
5. Choose an **Action**: Delete, Unmonitor, or Delete Files
6. Optionally enable **Retention Mode** to protect matching items instead of flagging them
7. Set a **Priority** (lower number = evaluated first)
8. Save the rule

Rules can be reordered by dragging or via the reorder endpoint.

---

## Rule Types

### Content Attributes

| Rule Type | Description | Key Parameters |
|-----------|-------------|----------------|
| **Age** | Flag items by how long they have been in the library | Operator (`older_than`/`newer_than`), Days |
| **Rating** | Flag items by TMDB rating score | Source (`tmdb`), Operator (`less_than`/`greater_than`), Score |
| **IMDb Rating** | Flag items by IMDb rating score | Operator, Score |
| **Status** | Flag items with specific statuses | Status values to match |
| **Unmonitored** | Flag unmonitored items | (boolean toggle) |
| **Genre** | Flag items by genre | Operator (`includes_any`/`excludes_all`), Genre list |
| **Year Range** | Flag items by release year | Operator (`before`/`after`/`between`), Year |
| **No File** | Flag items without files on disk | (boolean toggle) |
| **Quality Profile** | Flag items assigned to specific quality profiles | Profile names |
| **Language** | Flag items by language | Operator, Language list |
| **Runtime** | Flag items by runtime duration | Operator, Minutes |

### File Metadata

| Rule Type | Description | Key Parameters |
|-----------|-------------|----------------|
| **Video Codec** | Flag by video codec (x264, x265, AV1, etc.) | Operator (`is`/`is_not`), Codec list |
| **Audio Codec** | Flag by audio codec (AAC, DTS, TrueHD, etc.) | Operator, Codec list |
| **Resolution** | Flag by resolution (720p, 1080p, 2160p, etc.) | Operator, Resolution list |
| **HDR Type** | Flag by dynamic range (HDR, Dolby Vision, SDR, etc.) | Operator, Type list |
| **Custom Format Score** | Flag by Sonarr/Radarr custom format score | Operator, Score threshold |
| **Release Group** | Flag by release group name | Operator, Group list |
| **Audio Channels** | Flag by audio channel count (2, 6, 8) | Operator, Channel count |
| **File Path** | Flag by file path regex pattern | Operator (`matches`), Field, Pattern |
| **Tag Match** | Flag items with specific Sonarr/Radarr tags | Operator, Tag IDs |

### Seerr Integration Rules

These rules require a Jellyseerr or Overseerr instance to be configured.

| Rule Type | Description | Key Parameters |
|-----------|-------------|----------------|
| **Seerr: Requested By** | Flag items requested by specific users | User names |
| **Seerr: Request Age** | Flag items by request age | Operator, Days |
| **Seerr: Request Status** | Flag items by Seerr request status | Status values |
| **Seerr: Is 4K** | Flag items that are 4K requests | Boolean toggle |
| **Seerr: Modified Age** | Flag by when the request was last modified | Operator, Days |
| **Seerr: Modified By** | Flag by who last modified the request | User names |
| **Seerr: Is Requested** | Flag items that have (or lack) a Seerr request | Boolean toggle |
| **Seerr: Request Count** | Flag by number of requests for the item | Operator, Count |

### Plex Integration Rules

These rules require a Plex instance to be configured.

| Rule Type | Description | Key Parameters |
|-----------|-------------|----------------|
| **Plex: Last Watched** | Flag by when last watched in Plex | Operator, Days |
| **Plex: Watch Count** | Flag by total Plex play count | Operator, Count |
| **Plex: On Deck** | Flag items on someone's Continue Watching | Boolean toggle |
| **Plex: User Rating** | Flag by Plex user star rating | Operator, Rating |
| **Plex: Watched By** | Flag by which Plex users have watched | Operator, User names |
| **Plex: Collection** | Flag by Plex collection membership | Operator, Collection names |
| **Plex: Label** | Flag by Plex labels | Operator, Label names |
| **Plex: Added At** | Flag by when the item was added to Plex | Operator, Days |
| **Episode Completion** | Flag series by percentage of episodes watched | Operator, Percentage |

### Tautulli Integration Rules

These rules require a Tautulli instance to be configured.

| Rule Type | Description | Key Parameters |
|-----------|-------------|----------------|
| **Tautulli: Last Watched** | Flag by last watched date from Tautulli | Operator, Days |
| **Tautulli: Watch Count** | Flag by play count from Tautulli | Operator, Count |
| **Tautulli: Watched By** | Flag by which Tautulli users have watched | Operator, User names |

### Behavior-Aware Rules

| Rule Type | Description | Key Parameters |
|-----------|-------------|----------------|
| **User Retention** | Flag based on user retention patterns (watched by none/all/count) | Operator, Source (`plex`/`tautulli`) |
| **Staleness Score** | Weighted score combining watch activity, ratings, and size | Operator, Threshold (0-100) |
| **Recently Active** | Protect items with recent activity (best used as retention rule) | Protection days, Require activity toggle |

### Composite Rules

Composite rules let you combine multiple conditions with AND/OR logic. For example:

- "Size > 50GB **AND** Rating < 5.0 **AND** Not Watched in 90 Days"
- "Unmonitored **AND** No File on Disk" (dead entries cleanup)
- "Added > 1 Year Ago **AND** Watch Count = 0" (unwatched content)

Each condition within a composite rule uses the same parameter schema as its standalone rule type.

### Rule Actions

| Action | Description |
|--------|-------------|
| **Delete** | Remove the item from the Sonarr/Radarr instance entirely |
| **Unmonitor** | Stop monitoring the item without deleting |
| **Delete Files** | Delete the media files from disk |

---

## Evaluation and Preview

### Running a Preview

Before executing any cleanup, always run a preview:

1. Go to **Library Cleanup**
2. Click **Preview** to run an evaluation
3. The system evaluates all enabled rules against your library
4. Results show which items matched which rules and why

The preview is rate-limited to 5 runs per minute to prevent excessive API calls to your instances.

Preview results are capped at 200 items. If more items match, a warning indicates the total count.

### Understanding Preview Results

Each matched item shows:

| Field | Description |
|-------|-------------|
| **Title** | Movie or series name |
| **Instance** | Which Sonarr/Radarr instance the item belongs to |
| **Matched Rule** | Which rule flagged this item |
| **Reason** | Human-readable explanation of why it matched |
| **Action** | What will happen if approved (Delete, Unmonitor, Delete Files) |
| **Size on Disk** | File size |
| **Year** | Release year |
| **Rating** | Item rating |

### Prefetch Health

Preview results include a **prefetch health** report showing the status of enrichment data sources (Plex, Tautulli, Seerr). If a source failed to load, rules depending on that data may not match as expected.

### Explain Feature

For any library item, you can run the **Explain** function to see how it would be evaluated against all configured rules. The explain response shows:

- Per-rule match/no-match status with reasons
- Whether any retention rule protects the item
- The item's metadata used for evaluation

This is useful for debugging why a specific item is or is not being flagged.

---

## Approval Queue

When **Require Approval** is enabled (recommended):

### Reviewing Items

1. After evaluation, matched items appear in the **Approval Queue** with status "pending"
2. Each item shows the matched rule, reason, proposed action, size, year, and rating
3. Items can be filtered by status: pending, approved, rejected, expired, executing, executed

### Approving and Rejecting

| Action | What Happens |
|--------|-------------|
| **Approve** | Item is immediately executed (delete/unmonitor/delete files via the instance API) |
| **Reject** | Item is removed from the queue and will not be cleaned up |

### Bulk Actions

Select multiple items and approve or reject them all at once. Bulk approve triggers immediate execution for all selected items.

### Approval Expiration

Pending items have an expiration timestamp. If not reviewed before expiry, they are automatically marked as expired and must be re-evaluated in a future run.

---

## Executing Cleanup

### What Happens During Execution

When items are approved (individually or in bulk):

1. The system sends the appropriate API call to Sonarr/Radarr based on the rule's action:
   - **Delete** -- Removes the item from the instance
   - **Unmonitor** -- Sets the item to unmonitored
   - **Delete Files** -- Deletes media files from disk
2. The approval record is updated to "executed" with a timestamp
3. Results are logged in the audit log

### Safety Controls

- **Max Removals Per Run** -- Caps items removed in a single scheduled run
- **Require Approval** -- Prevents any automatic deletion without review
- **Dry Run Mode** -- Evaluates rules without taking any action
- **Rate Limiting** -- Execution is rate-limited to 3 runs per minute
- **Concurrency Guard** -- Only one operation (preview or execute) can run at a time

---

## Multi-Source Enrichment

The cleanup engine pre-fetches data from multiple sources before evaluation, giving rules access to rich metadata beyond what Sonarr/Radarr provide.

### Data Sources

| Source | Provides |
|--------|----------|
| **Sonarr/Radarr** | Title, year, genre, status, quality profile, size, tags, file metadata |
| **Plex** | Watch status, play count, on-deck status, user ratings, collections, labels, added date |
| **Tautulli** | Detailed watch history, per-user watch counts, last watched timestamps |
| **Seerr** | Request status, requester, request age, modification history, 4K flag |

### Field Options

The rule creation dialog dynamically loads available field values from your library cache. This includes distinct video codecs, audio codecs, resolutions, HDR types, release groups, Plex users, Tautulli users, Plex collections, Plex labels, and Sonarr/Radarr tags. Field options are cached for 5 minutes.

---

## Audit Logging

All cleanup operations are logged with full details:

| Field | Description |
|-------|-------------|
| **Status** | `completed`, `partial`, or `error` |
| **Items Evaluated** | Total items scanned |
| **Items Flagged** | Items matching cleanup rules |
| **Items Removed** | Items successfully deleted |
| **Items Unmonitored** | Items set to unmonitored |
| **Files Deleted** | Items whose files were deleted from disk |
| **Items Skipped** | Items skipped (retention rules, safety caps, etc.) |
| **Duration** | How long the run took (milliseconds) |
| **Details** | Per-item breakdown with rule matches and reasons |
| **Prefetch Health** | Status of enrichment data sources during the run |
| **Warnings** | Any non-fatal issues encountered |

Logs can be filtered by status and date range.

---

## Statistics

The Statistics view provides aggregated data about cleanup performance over a configurable period (1-365 days):

- **Run Totals** -- Total runs, successful, partial, and failed counts
- **Item Totals** -- Items evaluated, flagged, removed, unmonitored, and files deleted
- **Rule Effectiveness** -- Which rules are triggering most often, sorted by match count
- **Approval Funnel** -- Breakdown of pending, approved, rejected, and expired approvals

---

## Best Practices

### Start with Dry Run Mode

1. Enable **Dry Run Mode** when first configuring rules
2. Run previews and review what would be flagged
3. Use the Explain feature on specific items to verify rule behavior
4. Adjust rules until you are satisfied with the results
5. Disable Dry Run Mode when ready for real cleanup

### Always Require Approval

Keep **Require Approval** enabled, especially when starting out. This gives you a safety net to review every item before deletion.

### Use Exclude Filters

- **Exclude Tags** -- Tag important content in Sonarr/Radarr to protect it from all cleanup rules
- **Exclude Titles** -- Use patterns to skip specific titles
- **Plex Library Filter** -- Only evaluate specific Plex libraries

### Set Conservative Limits

- Start with a low **Max Removals Per Run** (e.g., 10-20)
- Increase gradually as you gain confidence in your rules
- This prevents a misconfigured rule from cleaning up your entire library

### Use Retention Rules

Set rules like **Recently Active** or **Plex: On Deck** to **retention mode** to protect content that is currently being watched, regardless of what other rules say.

### Combine Rules with Composite Logic

Use composite rules for precise targeting:

- "Size > 50GB **AND** Rating < 5.0 **AND** Not Watched in 90 Days"
- "Unmonitored **AND** No File on Disk" (dead entries cleanup)
- "Added > 1 Year Ago **AND** Watch Count = 0" (unwatched content)

### Back Up First

Before your first real cleanup execution, ensure you have a recent backup configured via the Backup system. While cleanup actions are logged, deleted files cannot be recovered.

---

## Troubleshooting

### "Preview shows no matches"

**Causes:**
- Rules are too specific or parameters are too strict
- No items in the library match the criteria
- Filters are excluding everything
- Rules are disabled

**Solutions:**
1. Review rule parameters and loosen criteria
2. Check exclude filters (tags, titles, libraries)
3. Verify the instance has library data cached
4. Use the Explain feature on a specific item to see per-rule evaluation details
5. Confirm rules are enabled

### "Enrichment data unavailable"

**Causes:**
- Plex/Tautulli/Seerr instance not configured in Settings
- Library cache not yet populated
- Connection to enrichment source failed

**Solutions:**
1. Verify the integration instance is configured and connected in Settings
2. Check the prefetch health in the preview results
3. Trigger a cache refresh for the enrichment source
4. Test the instance connection in Settings

### "Execution failed for some items"

**Causes:**
- Item already deleted from the instance
- Instance API returned an error
- Network timeout during execution

**Solutions:**
1. Check the audit log for specific error messages
2. Verify the instance is online and responding
3. Re-run evaluation and re-approve failed items

### "Approval queue is empty after evaluation"

**Causes:**
- Dry Run Mode is enabled (items are logged but not queued for approval)
- **Require Approval** is disabled (items were acted on immediately)
- Evaluation found no matches

**Solutions:**
1. Check if Dry Run Mode is enabled in the configuration
2. Review the evaluation preview for matched items
3. Verify rules are configured and enabled

### "Cleanup ran on items I didn't expect"

**Causes:**
- Rules are broader than intended
- Composite operator (AND/OR) logic is incorrect
- Exclude filters missing for protected content
- Retention rules not configured for content you want to keep

**Solutions:**
1. Review the matched rule and reason in the audit log
2. Add exclude tags to important content in Sonarr/Radarr
3. Add retention-mode rules (e.g., Recently Active, Plex: On Deck)
4. Adjust rule parameters or add more specific filters
5. Enable Dry Run Mode and re-evaluate before continuing

### "A cleanup operation is already in progress"

**Causes:**
- A preview or execution is currently running
- The concurrency guard prevents overlapping operations

**Solutions:**
1. Wait for the current operation to complete
2. If the operation appears stuck, restart the Arr Dashboard application

---

## API Reference

### Get Status

```bash
GET /api/library-cleanup/status
```

Returns cleanup engine health: last run result, prefetch health, next scheduled run, and pending approval count.

### Get Config

```bash
GET /api/library-cleanup/config
```

Returns the cleanup configuration with all rules. Auto-creates a default config if none exists.

### Update Config

```bash
PUT /api/library-cleanup/config
Content-Type: application/json

{
  "enabled": true,
  "intervalHours": 24,
  "dryRunMode": false,
  "maxRemovalsPerRun": 20,
  "requireApproval": true
}
```

### Get Field Options

```bash
GET /api/library-cleanup/field-options
```

Returns distinct values from the library cache for rule configuration dropdowns (codecs, resolutions, users, tags, etc.). Cached for 5 minutes.

### Create Rule

```bash
POST /api/library-cleanup/rules
Content-Type: application/json

{
  "name": "Old unwatched movies",
  "ruleType": "age",
  "parameters": { "operator": "older_than", "days": 365 },
  "action": "delete",
  "enabled": true,
  "priority": 1,
  "retentionMode": false
}
```

### Update Rule

```bash
PUT /api/library-cleanup/rules/:id
Content-Type: application/json

{
  "name": "Updated rule name",
  "parameters": { "operator": "older_than", "days": 180 }
}
```

### Delete Rule

```bash
DELETE /api/library-cleanup/rules/:id
```

### Reorder Rules

```bash
PUT /api/library-cleanup/rules/reorder
Content-Type: application/json

{
  "ruleIds": ["rule-id-1", "rule-id-2", "rule-id-3"]
}
```

### Run Preview

```bash
POST /api/library-cleanup/preview
```

Rate limited to 5 per minute. Returns matched items with rule explanations.

### Execute Cleanup

```bash
POST /api/library-cleanup/execute
```

Rate limited to 3 per minute. Runs a full evaluation and executes actions.

### Explain Item

```bash
POST /api/library-cleanup/explain
Content-Type: application/json

{
  "instanceId": "your-instance-id",
  "arrItemId": 123
}
```

Returns per-rule evaluation breakdown for a single item.

### Get Approval Queue

```bash
GET /api/library-cleanup/approval-queue?status=pending&page=1&pageSize=20
```

Status filter options: `pending`, `approved`, `rejected`, `expired`, `executing`, `executed`.

### Approve Item

```bash
POST /api/library-cleanup/approval-queue/:id/approve
```

Approves and immediately executes the item.

### Reject Item

```bash
POST /api/library-cleanup/approval-queue/:id/reject
```

### Bulk Approve/Reject

```bash
POST /api/library-cleanup/approval-queue/bulk
Content-Type: application/json

{
  "ids": ["approval-id-1", "approval-id-2"],
  "action": "approved"
}
```

Action values: `approved` (approves and executes) or `rejected`.

### Get Logs

```bash
GET /api/library-cleanup/logs?page=1&pageSize=20&status=completed&since=2025-01-01&until=2025-12-31
```

### Get Statistics

```bash
GET /api/library-cleanup/statistics?days=30
```

Period range: 1-365 days.
