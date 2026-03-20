# Naming Scheme Deployment Guide

The Naming Scheme Deployment feature applies TRaSH Guides recommended naming conventions to your Sonarr and Radarr instances, ensuring consistent and Plex/Emby/Jellyfin-friendly file and folder naming across your library.

## Overview

Naming schemes control how your *arr apps name downloaded files and organize folders. Proper naming ensures:

- **Media server compatibility** - Plex, Emby, and Jellyfin correctly identify and display your content
- **Consistent organization** - Uniform folder structures across your library
- **Metadata accuracy** - Edition, quality, and release information preserved in filenames
- **Future-proofing** - Standardized naming survives media server migrations

TRaSH Guides maintains community-vetted naming presets for both Sonarr and Radarr, and Arr Dashboard can deploy these presets directly to your instances.

---

## TRaSH Guides Naming Conventions

The naming presets are sourced from the TRaSH Guides GitHub repository and cached locally. They follow widely-adopted conventions that include:

- Media title, year, and edition information
- Quality profile details (resolution, source, codec)
- Release group attribution
- Proper separators and special character handling
- IMDB/TMDB/TVDB ID preservation for reliable matching

---

## Supported Naming Types

### Radarr

| Category | Description | Example |
|----------|-------------|---------|
| **Movie File Naming** | How movie files are named | `Movie Title (2024) {edition-Ultimate} [Bluray-2160p][DV HDR10][DTS-HD MA 5.1][x265]-GROUP.mkv` |
| **Movie Folder Format** | How movie folders are organized | `Movie Title (2024) {imdb-tt1234567}` |

### Sonarr

| Category | Description | Example |
|----------|-------------|---------|
| **Standard Episode** | Regular TV episode naming | `Series Title (2024) - S01E02 - Episode Title [Bluray-1080p][DTS-HD MA 5.1][x264]-GROUP.mkv` |
| **Daily Episode** | Date-based episode naming | `Series Title (2024) - 2024-01-15 - Episode Title [HDTV-720p].mkv` |
| **Anime Episode** | Anime-specific naming with absolute numbering | `Series Title (2024) - S01E02 - 003 - Episode Title [Bluray-1080p][FLAC 2.0][x265]-GROUP.mkv` |
| **Series Folder** | How series root folders are named | `Series Title (2024) {tvdb-123456}` |
| **Season Folder** | How season subfolders are named | `Season 01` |

---

## Getting Started

### Access Naming Deployment

1. Log in to Arr Dashboard
2. Go to **TRaSH Guides** in the sidebar
3. Click the **Naming** tab

### Prerequisites

- At least one Sonarr or Radarr instance configured in Settings
- Working connection to the instance (test in Settings > Services)

---

## Deploying Naming Schemes

### Step 1: Select an Instance

Choose the Sonarr or Radarr instance you want to configure. The interface automatically loads the correct preset categories for the service type.

### Step 2: Choose Presets

For each naming category, select a preset from the dropdown. Each preset shows its naming pattern so you can see exactly what format will be applied.

- **Radarr**: Select file naming and folder format presets
- **Sonarr**: Select standard episode, daily episode, anime episode, series folder, and season folder presets

You can choose presets for some categories and leave others unchanged.

### Step 3: Enable Rename

Optionally toggle **Enable Rename** to tell the instance to rename existing files to match the new naming scheme. Without this, only newly downloaded files will use the new naming format.

### Step 4: Preview Changes

Click **Preview** to see a side-by-side diff of current vs. proposed naming configuration. The preview shows:

- Which fields will change
- Current values vs. new values
- Whether rename will be enabled/disabled

Review the preview carefully before applying.

### Step 5: Apply

Click **Apply** to deploy the naming scheme to the instance. The dashboard sends the naming configuration directly to the instance's API.

---

## Per-Instance Configuration (NamingConfig)

Each instance can store a saved naming configuration that tracks:

| Field | Description |
|-------|-------------|
| **Selected Presets** | The preset choices for each naming category |
| **Sync Strategy** | How updates to presets are handled: `auto`, `manual`, or `notify` |
| **Last Applied Hash** | Hash of the last deployed configuration for drift detection |

### Sync Strategies

| Strategy | Description |
|----------|-------------|
| **Manual** | You must manually preview and apply changes |
| **Auto** | Changes are automatically deployed when presets update |
| **Notify** | You receive a notification when presets have changed |

---

## Deployment History and Audit Log

Every naming deployment is recorded in the **NamingDeployHistory** model:

| Field | Description |
|-------|-------------|
| **Instance** | Which instance was updated |
| **Presets Applied** | The preset selections that were deployed |
| **Previous Config** | Snapshot of the configuration before the change |
| **Config Hash** | Hash of the deployed configuration |
| **Status** | Success or failure |
| **Timestamp** | When the deployment occurred |

### Viewing History

1. Go to **TRaSH Guides > Naming**
2. Select an instance
3. Click **History** to see past deployments
4. Each entry shows what was changed and when

### Rollback

You can roll back to a previous deployment from the history view. This restores the instance's naming configuration to the state recorded in the selected history entry.

---

## Best Practices

### Start with Preview

Always use the preview feature before applying changes. Verify the diff matches your expectations.

### Apply to One Instance First

If you have multiple instances of the same type (e.g., two Radarr instances), apply to one first and verify the results before deploying to the rest.

### Consider Rename Carefully

Enabling rename will cause the *arr app to rename existing files on disk. This is generally safe but:

- Can take time on large libraries
- May temporarily cause media server to re-scan
- Should be done during low-usage periods

### Use Saved Configurations

Save your preset selections as a NamingConfig so you can quickly re-apply or track drift. The manual sync strategy is recommended unless you fully trust automatic updates.

### Keep Presets Updated

TRaSH Guides presets are updated periodically. The cache refreshes automatically, but you should periodically check for new presets and evaluate whether to update your instances.

---

## Troubleshooting

### "No naming data available for this service type"

**Causes:**
- TRaSH Guides cache is empty or expired
- Network issues preventing GitHub fetch

**Solutions:**
1. Wait a moment and retry; the cache auto-refreshes on access
2. Check network connectivity to GitHub
3. Clear the TRaSH cache from Settings and let it re-fetch

### "Invalid naming config response from instance"

**Causes:**
- Instance is running an incompatible version of Sonarr/Radarr
- Instance URL is misconfigured or behind a broken reverse proxy

**Solutions:**
1. Verify the instance is running a supported version
2. Test the instance connection in Settings > Services
3. Check reverse proxy configuration if applicable

### "Preview shows no changes"

**Causes:**
- The instance already has the selected naming scheme applied
- No presets were selected

**Solutions:**
1. Verify you've selected presets in the dropdowns
2. The instance may already be using TRaSH-recommended naming

### "Rollback failed"

**Causes:**
- Instance is unreachable
- The previous configuration is no longer compatible

**Solutions:**
1. Test instance connection
2. Manually apply the desired naming scheme instead of rolling back

---

## API Reference

### Get Naming Presets

```bash
GET /api/trash-guides/naming/presets?serviceType=RADARR
GET /api/trash-guides/naming/presets?serviceType=SONARR
```

### Preview Naming Changes

```bash
POST /api/trash-guides/naming/preview
Content-Type: application/json

{
  "instanceId": "your-instance-id",
  "selectedPresets": {
    "serviceType": "RADARR",
    "filePreset": "default",
    "folderPreset": "default"
  },
  "enableRename": true
}
```

### Apply Naming Scheme

```bash
POST /api/trash-guides/naming/apply
Content-Type: application/json

{
  "instanceId": "your-instance-id",
  "selectedPresets": {
    "serviceType": "SONARR",
    "standardEpisodePreset": "default",
    "dailyEpisodePreset": "default",
    "animeEpisodePreset": "default",
    "seriesFolderPreset": "default",
    "seasonFolderPreset": "default"
  },
  "enableRename": false
}
```

### Get Naming Config

```bash
GET /api/trash-guides/naming/config?instanceId=your-instance-id
```

### Save Naming Config

```bash
POST /api/trash-guides/naming/config
Content-Type: application/json

{
  "instanceId": "your-instance-id",
  "selectedPresets": { ... },
  "syncStrategy": "manual"
}
```

### Get Deployment History

```bash
GET /api/trash-guides/naming/history?instanceId=your-instance-id&limit=20&offset=0
```

### Rollback Deployment

```bash
POST /api/trash-guides/naming/rollback
Content-Type: application/json

{
  "historyId": "history-entry-id"
}
```
