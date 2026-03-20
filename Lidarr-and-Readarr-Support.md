# Lidarr and Readarr Support Guide

Arr Dashboard supports Lidarr (music management) and Readarr (book management) alongside Sonarr and Radarr, providing a unified view of all your *arr instances in a single dashboard.

## Overview

- **Lidarr** manages your music library: artists, albums, and tracks
- **Readarr** manages your book library: authors, books, and editions

Both services integrate into Arr Dashboard using the same patterns as Sonarr and Radarr. You get aggregated queues, calendars, history, library management, statistics, and hunting across all your *arr instances.

---

## Adding Instances

### In Settings

1. Log in to Arr Dashboard
2. Go to **Settings > Services**
3. Click **Add Instance**
4. Select **Lidarr** or **Readarr** as the service type
5. Enter the instance URL and API key
6. Click **Test Connection** to verify
7. Save the instance

You can add multiple instances of each type (e.g., a Lidarr instance for FLAC and another for MP3).

### Connection Details

| Field | Description |
|-------|-------------|
| **Name** | Display name for the instance |
| **URL** | Full URL including port (e.g., `http://localhost:8686` for Lidarr, `http://localhost:8787` for Readarr) |
| **API Key** | Found in the *arr app under Settings > General |
| **Tags** | Optional tags for organization |

API keys are encrypted at rest using AES-256-GCM, the same as Sonarr and Radarr instances.

---

## Dashboard Integration

### Queue

The Dashboard queue view aggregates downloads across all instances, including Lidarr and Readarr. Each queue item shows:

- The instance it belongs to (with a service badge)
- Download progress and estimated time
- Download client and status
- Quality profile information

Queue items from Lidarr show artist/album information. Readarr items show author/book information.

### Calendar

The Calendar page displays upcoming releases from all services:

- **Lidarr**: Upcoming album releases with artist name and release date
- **Readarr**: Upcoming book releases with author name and publication date

These appear alongside Sonarr episode air dates and Radarr movie releases.

### History

Download history is aggregated across all instances. Filter by service type to view only Lidarr or Readarr history entries.

---

## Library Management

### Lidarr Library

The Library page shows your Lidarr content organized by:

- **Artists** - Browse all monitored and unmonitored artists
- **Albums** - View albums with status (downloaded, missing, partial)
- **Search** - Search for specific artists or albums

You can toggle monitoring status and trigger searches for missing albums directly from the dashboard.

### Readarr Library

The Library page shows your Readarr content organized by:

- **Authors** - Browse all monitored and unmonitored authors
- **Books** - View books with status (downloaded, missing)
- **Search** - Search for specific authors or books

You can toggle monitoring status and trigger searches for missing books directly from the dashboard.

---

## Statistics

The Statistics page includes dedicated tabs for Lidarr and Readarr alongside the existing Sonarr, Radarr, and Prowlarr tabs.

### Lidarr Statistics

- Total artists and albums
- Downloaded vs. missing albums
- Quality profile distribution
- Download history trends
- Disk space usage

### Readarr Statistics

- Total authors and books
- Downloaded vs. missing books
- Quality profile distribution
- Download history trends
- Disk space usage

---

## Hunting Support

The Hunting feature works with Lidarr and Readarr instances, using the same configuration model as Sonarr and Radarr.

### Lidarr Hunting

- **Missing Albums**: Search for albums that have not been downloaded
- **Quality Upgrades**: Search for better quality versions of existing albums

### Readarr Hunting

- **Missing Books**: Search for books that have not been downloaded
- **Quality Upgrades**: Search for better quality versions of existing books

Configure hunting per instance with the same settings (schedule, batch size, hourly API cap, filters) documented in the [Hunting / Auto-Search Guide](Hunting-Auto-Search.md).

---

## Queue Cleaner Support

Queue Cleaner fully supports Lidarr and Readarr instances. All rule types (stalled, slow, failed, import pending, seeding timeout) work the same as with Sonarr and Radarr. Auto-import safe patterns include Lidarr-specific matches like "matched to artist by id" and "matched to album by id", as well as Readarr's "matched to book by id".

---

## TRaSH Guides Support

TRaSH Guides quality profile integration is available for Lidarr. You can:

- Browse TRaSH-recommended quality profiles for music
- Create templates from TRaSH recommendations
- Deploy quality profiles to Lidarr instances

Readarr does not currently have TRaSH Guides quality profile recommendations.

Naming scheme deployment is currently supported for Sonarr and Radarr only.

---

## Known Differences from Sonarr/Radarr

### Terminology

| Sonarr/Radarr | Lidarr Equivalent | Readarr Equivalent |
|---------------|--------------------|--------------------|
| Series / Movie | Artist | Author |
| Episode / Movie File | Track / Album | Book / Edition |
| Season | Album | - |
| Episode Search | Album Search | Book Search |
| Series Search | Artist Search | Author Search |

### API Differences

Lidarr and Readarr use the same base API structure (v1) but with different entity types. Arr Dashboard abstracts these differences through the ARR Instance Fetcher, so the user experience is consistent across all services.

### Service Colors

Each service has a distinct color in the dashboard UI:

| Service | Color |
|---------|-------|
| Sonarr | Cyan |
| Radarr | Orange |
| Lidarr | Green |
| Readarr | Purple |
| Prowlarr | Purple |

### Feature Availability

| Feature | Sonarr | Radarr | Lidarr | Readarr |
|---------|--------|--------|--------|---------|
| Queue | Yes | Yes | Yes | Yes |
| Calendar | Yes | Yes | Yes | Yes |
| History | Yes | Yes | Yes | Yes |
| Library | Yes | Yes | Yes | Yes |
| Statistics | Yes | Yes | Yes | Yes |
| Hunting | Yes | Yes | Yes | Yes |
| Queue Cleaner | Yes | Yes | Yes | Yes |
| TRaSH Quality Profiles | Yes | Yes | Yes | No |
| TRaSH Naming Schemes | Yes | Yes | No | No |
| Library Cleanup | Yes | Yes | Yes | Yes |

---

## Troubleshooting

### "Connection failed" when adding Lidarr/Readarr

**Causes:**
- Wrong URL or port (Lidarr default: 8686, Readarr default: 8787)
- Incorrect API key
- Instance not running or not reachable

**Solutions:**
1. Verify the URL and port in your Lidarr/Readarr Settings > General
2. Copy the API key directly from the *arr app's Settings > General page
3. Ensure the instance is running and accessible from the Arr Dashboard host

### "No content showing in Library"

**Causes:**
- Instance has no monitored artists/authors
- API connection intermittent

**Solutions:**
1. Verify content exists in the *arr app directly
2. Test the instance connection in Settings > Services
3. Check that the API key has the correct permissions

### "Hunting not finding results for music/books"

**Causes:**
- Indexers not configured for the content type
- Prowlarr not syncing to Lidarr/Readarr
- Batch size or interval too conservative

**Solutions:**
1. Ensure Prowlarr has indexers that support music (for Lidarr) or books (for Readarr)
2. Verify Prowlarr sync settings include Lidarr/Readarr
3. Check hunting configuration (schedule, batch size, filters)

### "Calendar not showing Lidarr/Readarr releases"

**Causes:**
- No upcoming releases for monitored content
- Instance not connected

**Solutions:**
1. Check the *arr app directly for upcoming releases
2. Ensure the instance shows as connected in Settings > Services
3. Verify monitored status of artists/authors
