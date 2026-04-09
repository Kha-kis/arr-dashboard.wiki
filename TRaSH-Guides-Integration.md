# TRaSH Guides Integration

Arr Dashboard integrates with [TRaSH Guides](https://trash-guides.info/) to help you apply recommended quality profiles and custom formats to your Sonarr, Radarr, and Lidarr instances.

## Overview

TRaSH Guides provides community-curated recommendations for:

- **Quality Profiles** - Optimal quality settings for different use cases
- **Custom Formats** - Rules to prefer or avoid specific release characteristics
- **Scores** - Recommended scoring for custom formats

Arr Dashboard lets you:
- Browse TRaSH recommendations
- Create templates based on TRaSH profiles
- Deploy configurations to your instances
- Keep profiles synced with TRaSH updates
- Rollback deployments if needed

---

## Getting Started

### Access TRaSH Guides

1. Log in to Arr Dashboard
2. Navigate to **TRaSH Guides** in the sidebar
3. You'll see the TRaSH Guides interface

### First-Time Setup

On first access, Arr Dashboard fetches the latest TRaSH data from GitHub. This may take a moment.

> **Tip:** Set `GITHUB_TOKEN` environment variable for higher API rate limits (5,000/hour vs 60/hour).

---

## Quality Profiles

### Browsing Profiles

The TRaSH Guides page shows available quality profiles organized by:

- **Radarr Profiles** - Movie quality profiles
- **Sonarr Profiles** - TV show quality profiles
- **Lidarr Profiles** - Music quality profiles

Each profile includes:
- Description and use case
- Quality rankings
- Recommended custom formats
- Suggested scores

### Creating Templates

Templates let you customize TRaSH profiles before deploying:

1. Browse to a quality profile
2. Click **Create Template**
3. Customize if needed:
   - Adjust quality rankings
   - Include/exclude custom formats
   - Modify scores
4. Save the template

### Template Types

| Type | Description |
|------|-------------|
| **Original** | Exact copy of TRaSH recommendation |
| **Cloned** | Customized version you can modify |
| **Synced** | Stays updated with TRaSH changes |

### Profile Cloning (v2.9.1+)

The **Clone from Instance** feature now links cloned profiles to their corresponding TRaSH Guides profiles, enabling ongoing score updates. When TRaSH updates recommended scores, your cloned profiles receive those updates automatically. Any user score overrides you've applied are preserved.

---

## Custom Formats

### Understanding Custom Formats

Custom formats are rules that identify specific characteristics of releases:

- **Preferred** - Releases you want (e.g., proper HDR, specific audio codecs)
- **Avoided** - Releases to deprioritize (e.g., low quality encodes, bad release groups)

### Standalone Deployment (v2.6.3+)

Deploy individual custom formats without a full profile:

1. Navigate to **Custom Formats** tab
2. Select custom formats to deploy
3. Choose target instance(s)
4. Set scores
5. Click **Deploy**

---

## Deployment

### Preview Before Deploy

Before applying changes, Arr Dashboard shows a preview:

- What will be created
- What will be modified
- What will be removed
- Potential conflicts (naming collisions and mutually exclusive custom formats)

### Deploying to Instances

1. Select a template
2. Click **Deploy**
3. Choose target instance(s)
4. Review the preview
5. Confirm deployment

### Conflict Resolution

If conflicts are detected (e.g., existing profile with same name):

- **Overwrite** - Replace existing configuration
- **Rename** - Create new profile with different name
- **Skip** - Don't deploy to this instance

### Custom Format Conflict Detection (v2.14.0+)

Arr Dashboard integrates the upstream TRaSH Guides [`conflicts.json`](https://github.com/TRaSH-Guides/Guides) registry to warn when **mutually exclusive custom formats** are about to be deployed together.

**How it works:**
- The deployment preview cross-references selected custom formats against the TRaSH conflict list
- If mutually exclusive pairs are detected, a warning appears in the preview: *"Mutually exclusive Custom Formats selected: [CF1] and [CF2]. These CFs conflict with each other — using both may cause unexpected scoring behavior."*
- Warnings are **advisory only** — they do not block deployment. You can acknowledge the conflict and proceed, which is useful if you've intentionally overridden the upstream guidance.
- Conflict data is fetched alongside other TRaSH Guides data and is kept in sync automatically.

**Gotcha:** Conflict detection requires the TRaSH cache to have `conflicts.json` loaded. If the cache is fresh and the feature is unavailable, trigger a manual **Check for Updates** to force a re-fetch.

### Automatic Backups

Before any deployment, Arr Dashboard automatically:
- Creates a backup of current instance configuration
- Stores it for potential rollback

---

## Syncing

### How Sync Works

Synced templates automatically update when TRaSH Guides changes:

1. Arr Dashboard checks for TRaSH updates periodically (default: 24 hours)
2. If updates are found, synced templates are flagged
3. You can review and apply updates

### Sync Strategies (v2.6.6+)

When mapping templates to quality profiles, you can choose a sync strategy:

| Strategy | Behavior |
|----------|----------|
| **Auto** | Automatically applies updates including score changes from `trash_scores`. User score overrides are preserved, and you'll be notified of any conflicts. |
| **Notify** | Shows available updates and suggested score changes in the diff view. You review and decide what to apply. |
| **Manual** | No automatic updates. Changes appear in diff when you manually check for updates. |

#### Score Handling by Strategy

- **Auto sync**: Scores from TRaSH `trash_scores` are automatically applied. If you've set a custom score override, your score is preserved and you receive a notification about the conflict.
- **Notify sync**: Suggested score changes appear in the diff view for your review.
- **Manual sync**: Score differences shown in diff when you check for updates.

### Sync Settings

Configure in **Settings → TRaSH Guides**:

| Setting | Description |
|---------|-------------|
| Update Check Interval | How often to check for updates |
| Auto-Sync | Automatically apply non-breaking updates |

### Manual Sync

Force a sync check:
1. Go to **TRaSH Guides**
2. Click **Check for Updates**

---

## Rollback

### When to Rollback

- Deployment caused issues
- Quality not as expected
- Made a mistake in configuration

### How to Rollback

1. Go to **TRaSH Guides → Deployment History**
2. Find the deployment to rollback
3. Click **Rollback**
4. Confirm the operation

### Rollback Limitations

- Only available for recent deployments
- Requires the backup snapshot to exist
- Some manual changes may not be captured

---

## Quality Size Presets

### Applying Quality Size Presets

TRaSH Guides publishes recommended quality size ranges (minimum, preferred, maximum) for each quality level. Arr Dashboard's **Quality Size Manager** lets you preview and apply these presets to your instances:

1. Navigate to **TRaSH Guides → Quality Sizes**
2. Select a preset (e.g., "Movies HD Bluray-1080p Remux")
3. Review the preview — the current instance values are shown alongside the preset values
4. Click **Apply** to push the preset to the selected instance(s)

### Upstream Update Warnings (v2.14.0+)

When you preview a preset you've previously applied, Arr Dashboard compares a SHA-256 hash of the current upstream data against the hash recorded at your last successful apply. If they differ, a banner is displayed:

> *This preset has been updated since you last applied it. Review the changes below and re-apply to update your instance.*

**How it works:**
- The preset's upstream data is hashed (content-addressed) and stored when you apply
- Future previews re-hash the upstream data and compare
- Advisory only — you decide whether and when to re-apply
- The banner disappears once you re-apply, and the new hash becomes the baseline

This lets you stay aligned with TRaSH updates without surprise — you see exactly when upstream guidance has changed.

---

## Naming Scheme Deployment

TRaSH Guides also provides recommended naming schemes for organizing your media files and folders. Arr Dashboard can deploy these naming conventions to your instances:

- **Radarr**: Movie file naming and folder naming
- **Sonarr**: Episode, season, and series folder naming

Naming scheme deployment is configured separately from quality profiles and can be managed per-instance.

See [Naming Scheme Deployment](Naming-Scheme-Deployment) for full details.

---

## Best Practices

### Start with Originals

1. Start with original TRaSH recommendations
2. Test on one instance first
3. Customize only after understanding the impact

### Use Synced Templates

Keep templates synced to benefit from TRaSH community updates and improvements.

### Test Before Widespread Deployment

1. Deploy to a test instance first
2. Monitor quality of grabs
3. Adjust scores if needed
4. Then deploy to other instances

### Backup Before Major Changes

While automatic backups are created, consider:
- Creating a full Arr Dashboard backup
- Noting your current working configuration

---

## Troubleshooting

### "Failed to fetch TRaSH data"

**Causes:**
- Network connectivity issues
- GitHub rate limiting
- TRaSH repository unavailable

**Solutions:**
1. Check network connectivity
2. Wait for rate limit to reset (1 hour)
3. Set `GITHUB_TOKEN` for higher limits

### "Deployment failed"

**Causes:**
- Instance connection issues
- API key invalid
- Instance version incompatible

**Solutions:**
1. Test instance connection in Settings → Services
2. Verify API key is correct
3. Update your *arr instance

### Custom Formats Not Applying

**Causes:**
- Score set to 0 (ignored)
- Profile not using custom formats
- Custom format conditions not matching

**Solutions:**
1. Check custom format scores
2. Verify profile is configured to use custom formats
3. Review custom format conditions in your *arr instance

### Sync Not Working

**Causes:**
- Template not marked as synced
- Network issues
- Scheduler disabled

**Solutions:**
1. Verify template is a "synced" type
2. Check network connectivity
3. Check `TRASH_UPDATE_SCHEDULER_ENABLED` is not `false`

---

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `GITHUB_TOKEN` | - | GitHub token for higher API rate limits |
| `TRASH_UPDATE_CHECK_INTERVAL_HOURS` | `24` | Update check frequency |
| `TRASH_UPDATE_SCHEDULER_ENABLED` | `true` | Enable/disable auto-updates |

---

## Resources

- [TRaSH Guides Website](https://trash-guides.info/)
- [TRaSH GitHub Repository](https://github.com/TRaSH-Guides/Guides)
- [Radarr Custom Formats](https://trash-guides.info/Radarr/Radarr-collection-of-custom-formats/)
- [Sonarr Custom Formats](https://trash-guides.info/Sonarr/sonarr-collection-of-custom-formats/)
- [Lidarr Quality Profiles](https://trash-guides.info/Lidarr/)
