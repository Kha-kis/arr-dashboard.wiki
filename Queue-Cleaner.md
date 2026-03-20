# Queue Cleaner Guide

The Queue Cleaner automatically manages problematic downloads in your Sonarr, Radarr, Lidarr, and Readarr queues, removing stalled, slow, and failed items so new searches can take their place.

## Overview

Queue Cleaner automates what you'd normally do manually in each *arr app's queue:

- **Remove stalled downloads** that have stopped progressing
- **Remove slow downloads** below a speed threshold
- **Remove failed imports** that will never complete
- **Handle import-pending items** stuck waiting for manual intervention
- **Enforce seeding timeouts** for torrents that have finished but are still seeding
- **Auto-import stuck items** before resorting to removal

Each instance can be configured independently with its own rules, schedule, and safety limits.

---

## Getting Started

### Access Queue Cleaner

1. Log in to Arr Dashboard
2. Click **Queue Cleaner** in the sidebar
3. The Overview tab shows all configured instances and today's statistics
4. Use the **Config** tab to configure per-instance rules

---

## How It Works

### Scheduled Runs

Queue Cleaner runs on a configurable interval per instance (default: 30 minutes). Each run:

1. Fetches the current download queue from the instance
2. Filters out items younger than the minimum queue age
3. Applies whitelist rules to protect specific items
4. Evaluates each item against enabled rules (stalled, slow, failed, etc.)
5. Issues strikes or removes items depending on strike system settings
6. Logs all actions for review

### Strike System

Rather than immediately removing problematic downloads, the strike system gives items multiple chances:

| Setting | Description |
|---------|-------------|
| **Enable Strike System** | Turn the warn-before-remove behavior on/off |
| **Max Strikes** | Number of warnings before removal (default: 3) |
| **Strike Decay Hours** | Hours after which old strikes expire (default: 24) |

**Flow:**
1. Item triggers a rule (e.g., stalled for 30 minutes)
2. First offense: item receives a strike and is logged as "warned"
3. Subsequent runs: if the item still triggers a rule, additional strikes are added
4. Once strikes reach the max, the item is removed
5. Old strikes decay over time, giving items a fresh start if they recover

You can view and clear active strikes from the Activity tab.

### Dry Run Mode

Enable **Dry Run Mode** to preview what Queue Cleaner would do without actually removing anything:

- All rules are evaluated normally
- Items that would be removed are logged as "would remove"
- No downloads are actually deleted from the queue
- The dry run preview shows exactly which items would be affected and why

This is the recommended way to test your configuration before going live.

---

## Configuration Per Instance

### General Settings

| Setting | Description | Default |
|---------|-------------|---------|
| **Enabled** | Master toggle for this instance | Off |
| **Interval (minutes)** | How often to check the queue | 30 |
| **Dry Run Mode** | Preview without acting | On |
| **Max Removals Per Run** | Safety cap on items removed per run | 10 |
| **Min Queue Age (minutes)** | Ignore items added less than X minutes ago | 5 |

### Removal Options

| Setting | Description | Default |
|---------|-------------|---------|
| **Remove From Client** | Also delete from download client (not just queue) | Yes |
| **Add To Blocklist** | Blocklist the release to prevent re-grabbing | Yes |
| **Search After Removal** | Trigger a new search for the removed item | Yes |
| **Change Category** | Move torrent to a different category instead of deleting (torrent-only) | Off |

---

## Rule Types

### Stalled Downloads

Detects downloads that have stopped progressing entirely.

| Setting | Description |
|---------|-------------|
| **Stalled Threshold (minutes)** | How long with no progress before flagging |

### Slow Downloads

Detects downloads moving too slowly to be worth keeping.

| Setting | Description |
|---------|-------------|
| **Speed Threshold (KB/s)** | Minimum acceptable download speed |
| **Grace Period (minutes)** | Time to wait before evaluating speed |

### Failed Imports

Detects downloads that have failed to import into the *arr app. No additional configuration needed beyond enabling the rule.

### Import Pending Timeout

Detects items stuck in "import pending" or "import blocked" status beyond a threshold.

| Setting | Description |
|---------|-------------|
| **Threshold (minutes)** | How long to wait before flagging |
| **Cleanup Level** | How aggressively to handle blocked imports: `safe`, `moderate`, or `aggressive` |
| **Pattern Mode** | How to match import block patterns: `defaults`, `include` (add custom), or `exclude` (remove defaults) |

### Seeding Timeout

Detects torrents that have finished downloading but are still seeding beyond the allowed time.

| Setting | Description |
|---------|-------------|
| **Timeout (hours)** | Maximum seeding time before removal |

### Estimated Completion

Flags items whose estimated completion time exceeds a multiplier of the total download time.

| Setting | Description |
|---------|-------------|
| **Completion Multiplier** | Factor applied to estimated time (e.g., 3.0x means flag if ETA is 3x longer than expected) |

### Error Patterns

Match specific error messages in queue item status text. Provide a JSON array of pattern strings to match against.

### Whitelist

Protect specific items from being cleaned based on:

| Type | Description |
|------|-------------|
| **Tracker/Indexer** | Protect items from specific trackers |
| **Tag** | Protect items with specific tags |
| **Category** | Protect items in specific download categories |
| **Title** | Protect items matching a title pattern |

---

## Auto-Import Feature

Before removing an item stuck in "import pending" status, Queue Cleaner can attempt to auto-import it. This is useful for items that are correctly downloaded but waiting for manual confirmation.

| Setting | Description | Default |
|---------|-------------|---------|
| **Enable Auto-Import** | Try importing before removing | Off |
| **Max Attempts** | Maximum import attempts per item | 3 |
| **Cooldown (minutes)** | Wait time between import attempts | 15 |
| **Safe Only** | Only auto-import items matching known safe patterns | Yes |

**Safe patterns** include items matched by grab history, items identified by ID, and items explicitly waiting for import. **Never-import patterns** include items with no video files, password-protected archives, quality rejections, and duplicates.

You can add custom safe patterns and custom never-import patterns to extend the default lists.

---

## Activity Log

### Viewing Activity

1. Go to **Queue Cleaner** in the sidebar
2. Click the **Activity** tab
3. View the log showing:
   - When each run occurred and its duration
   - Items cleaned, warned, and skipped
   - Which rule triggered each action
   - Whether the run was a dry run
   - Any errors encountered

### Log Entry Statuses

| Status | Description |
|--------|-------------|
| **completed** | Run finished successfully |
| **partial** | Run completed but some items failed |
| **skipped** | Run was skipped (e.g., instance offline) |
| **error** | Run failed with an error |
| **running** | Run currently in progress |

---

## Statistics Tab

The Statistics tab provides aggregate data about Queue Cleaner performance:

- **Totals**: Items cleaned, skipped, warned, total runs, success rate, average duration
- **Daily/Weekly Trends**: Charted over time with period breakdowns
- **Rule Breakdown**: Which rules are triggering most often (stalled, slow, failed, etc.)
- **Instance Breakdown**: Per-instance cleaning counts and last run times
- **Recent Activity**: Quick view of the most recent runs

---

## Best Practices

### Start with Dry Run

1. Enable Queue Cleaner with **Dry Run Mode on**
2. Use the Overview tab's dry run preview to see what would happen
3. Monitor for a few days to verify the rules match your expectations
4. Disable dry run when satisfied

### Use the Strike System

- Enable the strike system to avoid removing items that are temporarily slow
- Start with 3 max strikes and 24-hour decay
- Downloads that recover between runs will have their strikes decay naturally

### Set Sensible Thresholds

- **Stalled threshold**: 30-60 minutes is reasonable for most setups
- **Slow speed**: 50-100 KB/s minimum; lower for limited connections
- **Min queue age**: Keep at 5+ minutes to avoid removing items that just started
- **Max removals per run**: Start at 5-10 to prevent mass deletions

### Use Whitelists

- Protect items from specific private trackers that may have slow initial seeding
- Whitelist categories for long-running downloads you want to keep

### Enable Auto-Import

- Turn on auto-import with **Safe Only** enabled to recover stuck items
- Monitor the activity log to ensure imports are succeeding
- Add custom safe patterns for known-good import scenarios specific to your setup

---

## Troubleshooting

### "Queue cleaner feature is unavailable"

**Causes:**
- Initialization error during server startup
- Database schema out of date

**Solutions:**
1. Check API server logs for initialization errors
2. Run `pnpm run db:push` to sync the database schema
3. Restart the application

### "No instances available"

**Causes:**
- No Sonarr/Radarr/Lidarr/Readarr instances configured
- Instance connection issues

**Solutions:**
1. Add instances in **Settings > Services**
2. Test instance connections

### "Items not being cleaned despite rules matching"

**Causes:**
- Dry run mode is enabled
- Strike system has not reached max strikes yet
- Items are whitelisted
- Min queue age has not been reached
- Max removals per run already hit

**Solutions:**
1. Check if dry run mode is on (items will show as "would remove")
2. Wait for strikes to accumulate or reduce max strikes
3. Review whitelist patterns
4. Check min queue age setting

### "Too many items being removed"

**Causes:**
- Thresholds too aggressive
- Strike system disabled
- Max removals per run set too high

**Solutions:**
1. Increase stalled/slow thresholds
2. Enable the strike system with 3+ max strikes
3. Lower max removals per run
4. Enable dry run mode to review before committing

### "Auto-import keeps failing"

**Causes:**
- Items are not actually importable (quality mismatch, missing files)
- Max attempts reached
- Cooldown not elapsed

**Solutions:**
1. Check the item's status in the *arr app directly
2. Review auto-import safe/never patterns
3. Increase max attempts or reduce cooldown
4. Disable "Safe Only" if the item should be importable

---

## API Reference

### Get Status

```bash
GET /api/queue-cleaner/status
```

### Get Config (All Instances)

```bash
GET /api/queue-cleaner/configs
```

### Create Config

```bash
POST /api/queue-cleaner/configs
Content-Type: application/json

{
  "instanceId": "your-instance-id"
}
```

### Update Config

```bash
PUT /api/queue-cleaner/configs/:instanceId
Content-Type: application/json

{
  "enabled": true,
  "intervalMins": 30,
  "stalledEnabled": true,
  "stalledThresholdMins": 30,
  "dryRunMode": false,
  "strikeSystemEnabled": true,
  "maxStrikes": 3
}
```

### Trigger Dry Run Preview

```bash
POST /api/queue-cleaner/preview/:instanceId
```

### Trigger Manual Clean

```bash
POST /api/queue-cleaner/clean/:instanceId
```

### Get Activity Logs

```bash
GET /api/queue-cleaner/logs?instanceId=xxx&limit=20&offset=0
```

### Get Statistics

```bash
GET /api/queue-cleaner/statistics
```

### Get Strikes

```bash
GET /api/queue-cleaner/strikes/:instanceId
```

### Clear Strikes

```bash
DELETE /api/queue-cleaner/strikes/:instanceId
```
