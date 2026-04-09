# Calendar and History Guide

The Calendar and History pages provide forward-looking and backward-looking views of media activity across all your connected *arr instances.

## Overview

- **Calendar** -- Upcoming and recent releases across Sonarr, Radarr, Lidarr, and Readarr
- **History** -- Download and import activity log across all instances

---

## Calendar Page

The Calendar page shows upcoming releases aggregated from all connected instances, helping you see what is airing, releasing, or arriving soon.

### Views

The Calendar supports two display modes:

| View | Description |
|------|-------------|
| **Grid** | Card-based layout grouped by date, ideal for visual browsing |
| **List** | Compact table layout showing more items at once |

Toggle between views using the view switcher in the top-right corner.

### Event Cards

Each calendar entry displays:

- **Poster art** for the movie, series, album, or book
- **Title** and subtitle (episode title, album name, etc.)
- **Episode code** (e.g., S03E05) for series
- **Air/release date** with relative time indicator
- **Service badge** (Sonarr, Radarr, Lidarr, Readarr) color-coded by type
- **Instance name** for multi-instance setups
- **Quality profile** assigned to the content
- **Monitored status** indicator

### External Links

Calendar cards include direct links to external resources when available:

| Link | Destination |
|------|-------------|
| **Plex** | Open directly in your Plex server (when connected) |
| **TMDB** | The Movie Database page |
| **IMDb** | Internet Movie Database page |
| **TVDB** | TheTVDB page (for series) |

### Filters

| Filter | Description |
|--------|-------------|
| **Service** | Show only Sonarr, Radarr, Lidarr, or Readarr events |
| **Instance** | Filter to a specific instance |
| **Search** | Text search across event titles |
| **Include Unmonitored** | Toggle to show or hide unmonitored content |

### Date Range

The calendar displays a rolling window of dates centered on the current day, showing both recent past releases and upcoming future releases. Navigate forward and backward through dates using the date controls.

### Week Start Day (v2.14.0+)

The Grid view's first column can be set to either **Sunday** or **Monday**. Configure this in **Settings → Appearance → Week Starts On**. The preference is stored per-browser in local storage, so each device you use can have its own choice.

---

## History Page

The History page shows a complete log of download and import activity across all connected *arr instances.

### Views

The History page supports two display modes:

| View | Description |
|------|-------------|
| **Timeline** | Chronological feed grouped by date, showing events in a visual timeline |
| **Table** | Traditional table layout with sortable columns |

### History Entries

Each history entry shows:

- **Title** of the movie, episode, album, or book
- **Event type** (grabbed, downloaded, imported, failed, deleted, renamed)
- **Quality** of the downloaded file
- **Source** (indexer name, download client)
- **Date and time** of the event
- **Service badge** and instance name
- **Status indicator** (success, warning, failure)

### Filtering

| Filter | Description |
|--------|-------------|
| **Instance** | Filter to a specific service instance |
| **Status** | Filter by event type (grabbed, imported, failed, etc.) |
| **Date Range** | Narrow results to a specific time period |

### Pagination

History data is paginated server-side. Page controls at the bottom let you navigate through older entries.

---

## Refresh Behavior

| Data | Polling Interval |
|------|------------------|
| Calendar | 60 seconds |
| History | 60 seconds |

Both pages use background polling that pauses when the browser tab loses focus.

---

## API Reference

### Get Calendar

```bash
GET /api/dashboard/calendar
```

### Get History

```bash
GET /api/dashboard/history?page=1&pageSize=50&instanceId=xxx
```
