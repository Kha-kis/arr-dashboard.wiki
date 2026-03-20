# Hunting / Auto-Search Guide

The Hunting feature automatically searches for missing content and quality upgrades across your Sonarr, Radarr, Lidarr, and Readarr instances.

## Overview

Hunting automates what you'd normally do manually:

- **Missing Content Search** - Find movies and episodes that haven't been downloaded yet
- **Quality Upgrades** - Find better quality versions of content you already have

Each Sonarr, Radarr, Lidarr, and Readarr instance can be configured independently with its own schedule, filters, and rate limits.

### v2.9 Improvements

- **Complete wanted list pagination** - Hunting now paginates through the entire wanted list, correctly handling large libraries that exceed a single API page
- **Search history tracking** - Previously searched items are tracked to avoid redundant searches; includes a reset option to re-search everything

---

## Getting Started

### Access Hunting Settings

1. Log in to Arr Dashboard
2. Go to **Settings → Services**
3. Click on an instance
4. Find the **Hunting** section

Or access the dedicated Hunting page via the sidebar for an overview of all instances.

---

## Configuration

### Per-Instance Settings

Each Sonarr/Radarr/Lidarr/Readarr instance has its own hunting configuration:

| Setting | Description |
|---------|-------------|
| **Enable Hunting** | Turn hunting on/off for this instance |
| **Hunt Missing** | Search for missing content |
| **Hunt Upgrades** | Search for quality upgrades |
| **Schedule** | When to run hunts |
| **Batch Size** | Items to search per run |
| **Hourly API Cap** | Maximum API calls per hour |

### Schedule Options

| Option | Description |
|--------|-------------|
| **Disabled** | No automatic hunting |
| **Every 15 minutes** | Frequent checks |
| **Every 30 minutes** | Regular checks |
| **Hourly** | Standard interval |
| **Every 6 hours** | Light usage |
| **Daily** | Once per day |
| **Weekly** | Once per week |

### Filters

Narrow down what gets hunted:

| Filter | Description |
|--------|-------------|
| **Monitored Only** | Only hunt monitored items |
| **Quality Profiles** | Limit to specific quality profiles |
| **Tags** | Limit to items with specific tags |
| **Age Threshold** | Only hunt content older than X days |
| **Minimum Age** | Skip very new content |

---

## How Hunting Works

### Missing Content Flow

1. Arr Dashboard queries the instance for missing items
2. Filters are applied (monitored, tags, age, etc.)
3. Items are batched according to batch size
4. Search commands are sent to the instance
5. Results are logged

### Upgrade Flow

1. Arr Dashboard queries for items below cutoff quality
2. Filters are applied
3. Upgrade searches are triggered
4. Better quality releases are grabbed if found
5. Results are logged

### Rate Limiting

To prevent overloading your indexers and instances:

- **Batch Size** - Controls how many items are searched per run
- **Hourly API Cap** - Maximum API calls to the instance per hour
- **Indexer Limits** - Respects your indexer's rate limits through the *arr apps

---

## Sonarr-Specific Settings

### Episode vs Series Search

| Mode | Description |
|------|-------------|
| **Episode Search** | Search for individual missing episodes |
| **Series Search** | Search for entire series at once |

### Season Pack Preference

Configure whether to prefer season packs or individual episodes.

---

## Radarr-Specific Settings

### Movie Filters

| Filter | Description |
|--------|-------------|
| **Year Range** | Only hunt movies from specific years |
| **Minimum Rating** | Skip low-rated movies |
| **Collection** | Limit to specific collections |

---

## Activity Logging

### Viewing Hunt History

1. Go to **Hunting** in the sidebar
2. View the activity log showing:
   - When hunts ran
   - What was searched
   - Results (found/grabbed/failed)
   - Any errors

### Log Retention

Hunt logs are retained for 30 days by default.

---

## Best Practices

### Start Conservative

1. Begin with a small batch size (5-10)
2. Use longer intervals (6 hours or daily)
3. Monitor results before increasing

### Use Filters Wisely

- Enable **Monitored Only** to avoid searching unmonitored content
- Use **Age Threshold** to skip content that might still be seeding
- Apply **Tags** to limit hunting to specific categories

### Respect Indexers

- Don't set batch sizes too high
- Use appropriate intervals for your indexer limits
- Monitor for indexer warnings/bans

### Coordinate Multiple Instances

If you have multiple Sonarr/Radarr/Lidarr/Readarr instances:
- Stagger their schedules to avoid simultaneous searches
- Consider different instances for different purposes (4K vs 1080p)

---

## Troubleshooting

### "Hunt not running"

**Causes:**
- Hunting disabled for instance
- Schedule set to disabled
- Instance connection issues

**Solutions:**
1. Check hunting is enabled in instance settings
2. Verify schedule is not disabled
3. Test instance connection in Settings → Services

### "No items found to hunt"

**Causes:**
- All content already downloaded
- Filters too restrictive
- Nothing matches criteria

**Solutions:**
1. Check your filters aren't excluding everything
2. Verify monitored status of content
3. Review quality profile cutoffs

### "Rate limit exceeded"

**Causes:**
- Batch size too large
- Interval too short
- Hourly cap reached

**Solutions:**
1. Reduce batch size
2. Increase interval between hunts
3. Raise hourly API cap if your indexers allow

### "Search failed"

**Causes:**
- Instance API errors
- Indexer unavailable
- Network issues

**Solutions:**
1. Check instance logs in your *arr app
2. Verify indexers are working
3. Check network connectivity

---

## Example Configurations

### Light Home Server

```
Schedule: Daily
Batch Size: 10
Hourly API Cap: 50
Hunt Missing: Yes
Hunt Upgrades: No
Monitored Only: Yes
```

### Active Library Building

```
Schedule: Hourly
Batch Size: 25
Hourly API Cap: 200
Hunt Missing: Yes
Hunt Upgrades: Yes
Monitored Only: Yes
Age Threshold: 7 days
```

### 4K Upgrade Hunting

```
Schedule: Every 6 hours
Batch Size: 5
Hourly API Cap: 30
Hunt Missing: No
Hunt Upgrades: Yes
Quality Profile: 4K
Monitored Only: Yes
```

---

## API Reference

### Get Hunt Config

```bash
GET /api/hunting/config/:instanceId
```

### Update Hunt Config

```bash
PUT /api/hunting/config/:instanceId
Content-Type: application/json

{
  "enabled": true,
  "huntMissing": true,
  "huntUpgrades": false,
  "schedule": "HOURLY",
  "batchSize": 10,
  "hourlyApiCap": 100,
  "monitoredOnly": true
}
```

### Get Hunt Logs

```bash
GET /api/hunting/logs/:instanceId
```

### Trigger Manual Hunt

```bash
POST /api/hunting/trigger/:instanceId
```

---

## Tips

### Optimize for Your Setup

- **Fast internet + good indexers**: Higher batch sizes, shorter intervals
- **Limited indexers**: Conservative settings to avoid bans
- **Large library**: Focus on monitored content only

### Use Tags Strategically

Create tags in your *arr apps to organize content:
- "hunt-priority" for content you want found ASAP
- "no-hunt" for content to exclude from hunting
- "upgrade-wanted" for quality upgrade candidates

### Monitor Indexer Health

Regularly check your indexer status in Prowlarr to ensure hunting isn't causing issues.
