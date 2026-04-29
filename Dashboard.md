# Dashboard Guide

The Dashboard is the central hub of Arr Dashboard, providing a unified view of your media server activity, download queues, and service health across all connected instances.

## Overview

The Dashboard is organized into three main tabs:

- **Overview** -- Service statistics, media server widgets, and at-a-glance health
- **Active Queue** -- Real-time download queue across all Sonarr, Radarr, Lidarr, and Readarr instances
- **Activity** -- Now Playing streams and watch history from Plex / Jellyfin / Emby (Tautulli optional for Plex enrichment)

---

## Overview Tab

The Overview tab displays summary cards and widgets for all connected services.

### Service Stat Cards

Each connected *arr service gets a stat card showing key metrics:

| Service | Metrics Shown |
|---------|---------------|
| **Sonarr** | Total series, monitored count, episodes on disk, missing episodes |
| **Radarr** | Total movies, monitored count, movies on disk, missing movies |
| **Lidarr** | Total artists, monitored count, albums on disk, missing albums |
| **Readarr** | Total authors, monitored count, books on disk, missing books |
| **Prowlarr** | Total indexers, active indexers, query counts |

Health issues from each instance are surfaced directly on the stat cards, showing warning and error counts with expandable details.

A **Queue Total** indicator shows the combined number of items currently downloading across all instances.

### Seerr Requests Widget

When a Jellyseerr or Overseerr instance is connected, the dashboard shows a requests summary widget displaying:

- Pending request count with quick-approve actions
- Recently approved and declined requests
- Direct links to the full Requests page

### Plex Server Info

When Plex is connected, the dashboard shows server identity information including server name, platform, and version. Cache health status indicates how fresh the cached library data is.

### Continue Watching (On Deck)

Displays media currently in progress from Plex, showing:

- Poster art with progress bar overlay
- Title, episode info (for series), and resume position
- Direct link to resume in Plex

### Recently Added

Shows the latest media added to your Plex libraries:

- Movie and series posters with add dates
- Grouped by library section
- Scrollable horizontal layout

---

## Active Queue Tab

The Active Queue tab aggregates download queues from all Sonarr, Radarr, Lidarr, and Readarr instances into a single view.

### Queue Items

Each queue item displays:

- Title and episode/movie/album information
- Download client and progress bar
- Download speed and estimated time remaining
- Quality profile and size
- Current status (downloading, paused, queued, importing, failed)
- Status messages with warnings or errors

Items are grouped by instance, with the service badge (Sonarr, Radarr, etc.) color-coded for easy identification.

### Filters

| Filter | Options |
|--------|---------|
| **Instance** | Filter to a specific service instance |
| **Status** | All, Downloading, Paused, Queued, Completed, Failed, Warning |

### Manual Import

For items stuck in a warning or error state, the queue provides manual import actions directly from the dashboard without needing to open the individual *arr application.

### Refresh Behavior

The queue data refreshes automatically every **30 seconds** via background polling. A manual refresh button is also available.

---

## Activity Tab

The Activity tab provides real-time media server monitoring when Plex, Jellyfin, or Emby is connected. Tautulli is optional and enriches Plex session data when present.

### Now Playing Widget

Shows all active streams on your Plex server:

- **User** -- Who is watching, with user avatar
- **Media** -- Title, season/episode info, poster art
- **Stream Info** -- Direct play vs. transcode, video/audio codec details
- **Bandwidth** -- Current bandwidth usage per stream
- **Progress** -- Playback progress bar with time remaining
- **Transcode Details** -- When transcoding, shows source and target codecs, transcode speed, and throttled status

The Now Playing widget updates on the same polling interval as the dashboard.

### Watch History

Displays recent watch history captured every 5 minutes from active sessions (enriched by Tautulli when configured):

- Completed and in-progress watch sessions
- Watch date, duration, and completion percentage
- User information
- Grouped by day with timeline view

---

## Configured Instances

An expandable **Configured Instances** section at the bottom of the dashboard lists all connected service instances with:

- Instance name and base URL
- Service type badge (color-coded)
- Connection status (connected, error, unreachable)
- Last successful connection time
- Quick links to test connection or open settings

---

## Polling Intervals

| Data | Refresh Interval |
|------|------------------|
| Download queue | 30 seconds |
| Download history | 60 seconds |
| Calendar data | 60 seconds |
| Statistics | 120 seconds |

All polling uses React Query's `refetchInterval` and pauses when the browser tab is not focused to reduce unnecessary API calls.

---

## API Reference

### Get Queue

```bash
GET /api/dashboard/queue
```

### Get History

```bash
GET /api/dashboard/history
```

### Get Calendar

```bash
GET /api/dashboard/calendar
```

### Get Statistics

```bash
GET /api/dashboard/statistics
```
