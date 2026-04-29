# Statistics Guide

The Statistics page provides detailed analytics and aggregate metrics across all your connected *arr instances and media servers, giving you a comprehensive view of your media collection, service health, and viewing activity.

## Overview

The Statistics page is organized into tabs:

- **Overview** — Aggregate stats across all services
- **Sonarr** — Series and episode details
- **Radarr** — Movie collection details
- **Lidarr** — Music library details
- **Readarr** — Book library details
- **Prowlarr** — Indexer performance stats
- **Plex** — Plex media server analytics (visible when at least one Plex instance is configured)
- **Jellyfin** — Jellyfin / Emby media server analytics (visible when at least one Jellyfin or Emby instance is configured)

> **Tab gating note (v2.17.0):** The **Plex** tab now appears whenever a Plex instance is configured — Tautulli is no longer required. Configuring Tautulli adds richer codec, LAN/WAN bandwidth, and platform metadata as an optional enrichment, but the analytics surface itself runs entirely off Arr Dashboard's own session-snapshot capture.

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

- **Downloaded percentage** — Proportion of monitored content that has files on disk
- **Missing count** — Number of monitored items without files
- **Progress bar** — Visual indicator of collection completeness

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

### Tautulli Card (optional)

When a Tautulli instance is configured alongside Plex, the Overview tab also shows a Tautulli summary card with recent home-stat highlights pulled directly from Tautulli's API.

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

## Media Server Tabs (Plex / Jellyfin)

Both the **Plex** and **Jellyfin** tabs share the same shape — they render 14 cards driven by Arr Dashboard's own session-snapshot capture, taken every 5 minutes whenever streams are active. Both surfaces work without any companion analytics service like Tautulli. When Tautulli is configured (Plex only), it enriches the captured session data with richer codec, LAN/WAN bandwidth, and platform metadata, surfaced via a small "Tautulli enrichment active" badge in the source banner.

### Time-range selector

Each tab has a `7d` / `14d` / `30d` selector at the top. All charts and leaderboards re-aggregate against the selected window.

### The 14 cards (in render order)

| # | Card | What it shows |
|---|------|---------------|
| 1 | **Top Movies** | Movies with the highest play count (deduped per user × title) |
| 2 | **Top Shows** | TV series with the highest play count, grouped by show |
| 3 | **Top Music** | Albums or tracks with the highest play count |
| 4 | **Most Popular Movies** | Movies watched by the most distinct viewers |
| 5 | **Most Popular Shows** | Shows watched by the most distinct viewers |
| 6 | **Most Popular Music** | Music watched by the most distinct viewers |
| 7 | **Transcode Decisions** | Direct play vs. direct stream vs. transcode breakdown + daily stacked bars |
| 8 | **Bandwidth & Concurrency** | Peak concurrent streams, peak bandwidth, average bandwidth, daily sparkline. LAN/WAN split when Tautulli enrichment is active |
| 9 | **User Analytics** | Per-user session counts, estimated watch time, daily activity stacked sparkline |
| 10 | **Recent Watch History** | Per-event activity log with user attribution + transcode decision |
| 11 | **Codec & Resolution** | Video and audio codec donuts + resolution distribution bars |
| 12 | **Devices & Platforms** | Platform donut + top players bar chart |
| 13 | **Stream Quality Score** | 0–100 overall score + per-user scores + daily trend |
| 14 | **Bandwidth Forecast** | Linear-regression forward projection + peak-usage hours |

### Top vs. Most Popular

The two leaderboard families answer different questions:

| | Top | Most Popular |
|---|---|---|
| **Sorts by** | Total play count | Distinct watcher count |
| **Surfaces** | Heavily-rewatched titles | Broadly-loved titles |
| **Example bias** | One user watching the same movie 5 times | Five different users each watching once |

Both are useful — they're shown side by side so you can spot the difference between "this got played a lot" and "this got watched by a lot of people."

### Empty state

Leaderboards and analytics populate as new sessions are captured. After a fresh deployment expect a few hours' wait before meaningful numbers appear; after a full week the leaderboards stabilize. Empty cards display contextual hints rather than failure messages.

### Plex-only: Collections card

The Plex tab additionally renders a **Collection Stats** card showing per-collection item counts and watched percentages. This is fed by Plex's `/library/collections` API and has no equivalent on Jellyfin/Emby (which uses a structurally different collection model).

---

## Refresh Behavior

Statistics data refreshes every **120 seconds** via background polling. A manual refresh button is available for immediate updates. Each card has a **5-minute stale time** in React Query, so navigating away and back doesn't immediately re-fetch.

---

## API Reference

### Get Statistics (Overview data)

```bash
GET /api/dashboard/statistics
```

### Media-server analytics (per service)

```bash
# Plex
GET /api/plex/analytics/top-media?mediaType=movie&days=30
GET /api/plex/analytics/popular-media?mediaType=series&days=30
GET /api/plex/analytics/last-watched?mediaType=movie&days=7
GET /api/plex/analytics/most-concurrent?days=30
GET /api/plex/analytics/plays-by-date?days=30
GET /api/plex/analytics/transcode?days=30
GET /api/plex/analytics/bandwidth?days=30
# ...and so on for users, history, codec, devices, quality-score, forecast

# Jellyfin / Emby
GET /api/jellyfin/analytics/top-media?mediaType=movie&days=30
# ...same endpoint shape with /api/jellyfin/ prefix
```

All endpoints require authentication and are scoped to the requesting user's configured instances.
