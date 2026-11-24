# Library and Search Guide

The Library and Search pages let you browse, filter, and manage all content across your Sonarr, Radarr, Lidarr, and Readarr instances, and perform global indexer searches via Prowlarr.

## Overview

- **Library** -- Browse and manage movies, series, artists, and authors from all connected instances
- **Search** -- Query all Prowlarr indexers simultaneously and grab releases
- **Indexers** -- View indexer health, stats, and status

---

## Library Page

### Browsing Content

The Library page aggregates content from all connected *arr instances into a single browsable view. Content is displayed as a responsive grid of poster cards.

Each card shows:

- **Poster art** with fallback placeholder when unavailable
- **Title** and year
- **Service badge** (Sonarr, Radarr, Lidarr, Readarr) color-coded by service type
- **Instance name** for multi-instance setups
- **Quality profile** name
- **File status** indicator (on disk, missing, partially available)
- **Monitored status** icon

When Plex is connected, cards are enriched with **watch status** information showing whether the content has been watched, is in progress, or is unwatched.

### Filtering

| Filter | Description |
|--------|-------------|
| **Service** | Show only Sonarr, Radarr, Lidarr, or Readarr content |
| **Instance** | Filter to a specific instance |
| **Status** | All, Monitored, Unmonitored, Missing, On Disk, Continuing, Ended |
| **Files** | Has files, Missing files |
| **Watched By** | Filter by Plex watch status (when Plex connected) |

### Sorting

| Sort Option | Description |
|-------------|-------------|
| Title | Alphabetical by title |
| Date Added | When added to the *arr instance |
| Year | Release year |
| Size | Total file size on disk |
| Rating | Content rating score |

### Pagination

The library uses server-side pagination to handle large collections efficiently. Page size and current page controls appear at the bottom of the grid.

---

## Library Cards and Detail Modals

### Detail View

Clicking a library card opens an enriched detail modal showing:

- **Full poster and fanart** background
- **Title, year, and overview/synopsis**
- **Quality profile** and file quality information
- **Size on disk** with file count
- **Genres, network/studio, runtime**
- **Ratings** from available sources
- **Monitored toggle** to enable/disable monitoring directly
- **External links** (TMDB, IMDb, TVDB, Trakt)

### Series Breakdown

For Sonarr series, the detail modal includes a **season breakdown** showing:

- Season number and episode count
- Downloaded vs. total episodes per season
- Individual episode list with air dates, file status, and quality
- Per-episode monitoring toggle

### Album/Book Breakdown

For Lidarr artists and Readarr authors, the detail modal shows:

- Album or book listings with release dates
- Download status per album/book
- Track or chapter counts
- Quality and size information

---

## Global Search Page

The Search page queries all connected Prowlarr indexers simultaneously for content.

### Searching

1. Enter a search term in the search bar
2. Results appear from all active indexers grouped by release
3. Each result shows:
   - Release title and indexer source
   - Protocol badge (torrent or usenet)
   - Size, seeders/peers (for torrents), age
   - Quality indicators
   - Category tags

### Grab and Download Actions

For each search result:

| Action | Description |
|--------|-------------|
| **Grab** | Submit the selected result to its source Prowlarr instance for download |
| **Download** | Download the NZB or torrent file directly |

Prowlarr hands the release to a compatible download client configured in Prowlarr. An acknowledged Grab confirms that Prowlarr accepted the submission. Check your download client for progress.

Sonarr, Radarr, and Lidarr manage downloads and imports through their own workflows. A native handoff from Manual Search to one of those applications to manage the download, import, or rename would be a separate feature.

---

## Indexer Management Page

The Indexers page shows all indexers configured in your Prowlarr instances.

### Indexer Status

Each indexer displays:

- **Name** and indexer type
- **Protocol** (torrent/usenet) with color-coded badge
- **Status** (healthy, warning, error, disabled)
- **Last query time** and response time
- **Privacy** level (public, semi-private, private)

### Indexer Stats

Aggregate statistics per indexer:

- Total queries sent
- Successful grab count
- Failure rate
- Average response time

### Health Indicators

Indexers with issues show warning or error badges with details about the problem (authentication failure, rate limiting, connectivity issues, etc.).

---

## API Reference

### List Library

```bash
GET /api/library?service=sonarr&instanceId=xxx&page=1&pageSize=50
```

### Get Episodes

```bash
GET /api/library/episodes?instanceId=xxx&seriesId=123
```

### Toggle Monitoring

```bash
POST /api/library/monitor
Content-Type: application/json

{
  "instanceId": "your-instance-id",
  "id": 123,
  "monitored": true
}
```

### Search Library

```bash
GET /api/library/search?query=breaking+bad
```

### Search Indexers

```bash
GET /api/search?query=movie+name&instanceId=prowlarr-id
```
