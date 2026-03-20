# Statistics Guide

The Statistics page provides detailed analytics and aggregate metrics across all your connected *arr instances, giving you a comprehensive view of your media collection and service health.

## Overview

The Statistics page is organized into tabs:

- **Overview** -- Aggregate stats across all services
- **Sonarr** -- Series and episode details
- **Radarr** -- Movie collection details
- **Lidarr** -- Music library details
- **Readarr** -- Book library details
- **Prowlarr** -- Indexer performance stats
- **Plex** -- Media server analytics (see [Plex and Tautulli Integration](Plex-and-Tautulli-Integration) for full details)

---

## Overview Tab

The Overview tab shows a high-level summary of your entire media ecosystem.

### Aggregate Counts

| Metric | Description |
|--------|-------------|
| **Total Series** | Combined series count across all Sonarr instances |
| **Total Movies** | Combined movie count across all Radarr instances |
| **Total Artists** | Combined artist count across all Lidarr instances |
| **Total Authors** | Combined author count across all Readarr instances |

### Download Progress

For each service type, the overview shows:

- **Downloaded percentage** -- Proportion of monitored content that has files on disk
- **Missing count** -- Number of monitored items without files
- **Progress bar** -- Visual indicator of collection completeness

### Storage Summary

| Metric | Description |
|--------|-------------|
| **Disk Usage** | Total storage consumed per service type |
| **Storage Total** | Combined disk usage across all services and instances |
| **Free Space** | Available space on configured root folders |

### Health Issues

Any active health warnings or errors from connected instances are displayed prominently, grouped by severity:

| Severity | Description |
|----------|-------------|
| **Error** | Critical issues requiring attention (disk full, connection lost) |
| **Warning** | Non-critical issues (outdated version, missing root folder) |

---

## Per-Service Tabs

### Sonarr Tab

Detailed statistics for all Sonarr instances:

- Total series and episode counts
- Episodes on disk vs. missing
- Series by status (continuing, ended, upcoming)
- Quality breakdown of downloaded episodes
- Storage usage per instance and per root folder
- Instance-level stat cards when multiple instances are connected

### Radarr Tab

Detailed statistics for all Radarr instances:

- Total movie count
- Movies on disk vs. missing
- Movies by status (released, in cinemas, announced)
- Quality breakdown of downloaded movies
- Storage usage per instance and per root folder
- Instance-level stat cards when multiple instances are connected

### Lidarr Tab

Detailed statistics for all Lidarr instances:

- Total artist and album counts
- Albums on disk vs. missing
- Track-level download stats
- Quality breakdown
- Storage usage per instance

### Readarr Tab

Detailed statistics for all Readarr instances:

- Total author and book counts
- Books on disk vs. missing
- Quality breakdown
- Storage usage per instance

---

## Prowlarr Tab

The Prowlarr tab shows indexer performance metrics:

| Metric | Description |
|--------|-------------|
| **Total Indexers** | Number of configured indexers |
| **Active Indexers** | Indexers currently enabled and responding |
| **Query Counts** | Total search queries sent, broken down by indexer |
| **Grab Rates** | Successful grabs per indexer |
| **Failure Rate** | Query failures per indexer |
| **Average Response Time** | How quickly each indexer responds |

Indexer stats are presented per-indexer with sortable columns, making it easy to identify underperforming or unreliable indexers.

---

## Plex Tab

The Plex tab links to the full **Plex and Tautulli Integration** for detailed media server analytics including now playing, watch history, library stats, and Tautulli enrichment.

See: [Plex and Tautulli Integration](Plex-and-Tautulli-Integration)

---

## Refresh Behavior

Statistics data refreshes every **120 seconds** via background polling. A manual refresh button is available for immediate updates.

---

## API Reference

### Get Statistics

```bash
GET /api/dashboard/statistics
```
