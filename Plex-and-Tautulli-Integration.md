# Plex & Tautulli Integration Guide

The Plex integration brings media server analytics directly into Arr Dashboard, providing real-time stream monitoring, watch history, library statistics, and more. Tautulli is supported as an **optional enrichment source**.

> **What changed in v2.17.0:** the Plex Statistics tab no longer requires Tautulli. All analytics — leaderboards, transcode breakdown, bandwidth, user activity, codec distribution, quality score, forecasting — flow from Arr Dashboard's own session-snapshot capture, taken every 5 minutes whenever streams are active. Tautulli, when configured, enriches captured sessions with richer codec, LAN/WAN bandwidth, and platform metadata. See [Statistics](Statistics) for the full feature surface.

## Overview

With Plex connected, you get:

- **Now Playing** — Real-time view of active streams with transcode/direct play status and bandwidth
- **Continue Watching / On Deck** — Resume where you left off
- **Recently Added** — Latest media added to your Plex libraries
- **Watch History** — Per-event activity log derived from session snapshots, with user attribution and transcode decision
- **Statistics tab** — 14 cards: 6 leaderboards (Top + Most Popular × movies/shows/music), transcode/bandwidth/codec/device breakdowns, user analytics, watch history, quality score, bandwidth forecast, and a Plex-only Collection Stats card
- **Library Enrichment** — Watch status overlaid on library items throughout the dashboard

When Tautulli is **also** configured, the same surfaces gain:

- **Richer codec metadata** — More accurate stream-decision data on the codec/device cards
- **LAN/WAN split** — Separate bandwidth sparklines for local vs. remote streams
- **Platform fidelity** — More precise device/player labels in the device breakdown
- A **"Tautulli enrichment active"** badge in the source banner so you can confirm enrichment is flowing

Tautulli is **not** required for any of the headline features above. Configure it when you want richer enrichment, skip it when you don't.

---

## Prerequisites

Before setting up the integration:

1. A running **Plex Media Server** with a valid Plex token
2. Network connectivity between Arr Dashboard and the Plex server
3. (Optional) A running **Tautulli** instance connected to your Plex server, for enrichment

---

## Configuration

### Adding a Plex Instance

You can add a Plex instance in two ways: **OAuth-assisted setup** (recommended) or manual URL + token entry.

#### Option A: Connect with Plex (OAuth)

Introduced in v2.14.0, the Plex OAuth flow signs you in to plex.tv, auto-discovers your reachable Plex servers, and fills in the URL and token for you.

1. Go to **Settings → Services**
2. Click **Add Instance** and select **Plex** as the service type
3. Click the **Connect with Plex** button
4. A popup opens on plex.tv — sign in and approve the authorization
5. After approval, Arr Dashboard discovers servers linked to your Plex account and displays a list with:
   - Server name and version
   - Per-connection badges (**Local**, **Remote**, **Relay**) with reachability status
   - An SSL indicator
   - A **Recommended** label on the best reachable local connection
6. Select a server — the best reachable connection is pre-selected and the form fields (Name, Base URL, API Key) are auto-filled
7. Click **Save**

In **edit mode**, the button is labelled **Reconnect with Plex** and allows re-scanning without losing your existing instance.

#### Option B: Manual Entry

If you prefer to enter the details yourself (for example, to use a specific non-recommended connection):

1. Go to **Settings → Services**
2. Click **Add Instance**
3. Select **Plex** as the service type
4. Enter:
   - **Name** - A friendly label (e.g., "Main Plex Server")
   - **URL** - Your Plex server URL (e.g., `http://192.168.1.100:32400`)
   - **API Key** - Your Plex authentication token
5. Click **Test Connection** to verify
6. Click **Save**

> **Tip:** Manual entry remains available below the OAuth section as an "or enter manually" divider. Nothing is forced — the OAuth flow is a convenience, not a requirement.

### Adding a Tautulli Instance

1. Go to **Settings -> Services**
2. Click **Add Instance**
3. Select **Tautulli** as the service type
4. Enter:
   - **Name** - A friendly label (e.g., "Tautulli")
   - **URL** - Your Tautulli URL (e.g., `http://192.168.1.100:8181`)
   - **API Key** - Your Tautulli API key (found in Tautulli Settings -> Web Interface -> API Key)
5. Click **Test Connection** to verify
6. Click **Save**

### Finding Your Plex Token

If you prefer manual setup and do not already have your Plex token:

1. Sign in to Plex Web App
2. Navigate to any media item and click **Get Info** (or **...** -> **Get Info**)
3. Click **View XML** at the bottom
4. Look for `X-Plex-Token=` in the URL bar

> **Tip:** OAuth setup handles this automatically — you only need the manual token for edge cases (for example, using a non-discovered connection or a server-specific token).

### OAuth Setup Gotchas

The OAuth flow is designed to be low-friction, but a few situations can cause it to fail:

| Issue | Cause | Resolution |
|-------|-------|------------|
| **"Popup was blocked"** | Browser popup blocker | Allow popups for Arr Dashboard and retry |
| **Times out after 2 minutes** | Authorization not approved in time | Close the popup and click **Connect with Plex** again to restart the flow |
| **All connections unreachable** | Network isolation between Arr Dashboard and Plex | Fall back to manual entry using the address you know works from the Arr Dashboard host |
| **Relay-only servers** | Plex relay connections are excluded from discovery by design | Use a direct-IP or plex.direct connection, or manual entry |

---

## Features

### Now Playing Widget

The Now Playing widget on the Dashboard shows all active Plex streams in real time.

| Information | Description |
|-------------|-------------|
| **User** | Who is watching |
| **Title** | What they are watching (movie, episode, track) |
| **Progress** | Playback progress bar |
| **Stream Type** | Direct Play, Direct Stream, or Transcode |
| **Quality** | Resolution and bitrate |
| **Bandwidth** | Current bandwidth usage |
| **Player** | Device and platform information |

The widget auto-refreshes to keep stream data current.

### Continue Watching / On Deck

Shows media that is partially watched or queued as "on deck" by Plex, allowing you to quickly see what users are in the middle of watching.

- Displays partially-watched movies and in-progress series
- Shows episode-level progress for TV series
- Pulls data directly from Plex's on-deck API

### Recently Added

Displays the latest media added to your Plex libraries:

- Movies, TV shows, and episodes recently added
- Organized by library section
- Includes poster artwork and metadata

### Watch History

The Watch History section provides a detailed log of what has been watched, when, and by whom.

**Without Tautulli:**
- Basic watch status from Plex (watched/unwatched)
- Limited to Plex's built-in history

**With Tautulli (recommended):**
- Full play history with timestamps
- Duration watched vs. total duration
- User-level watch tracking
- Play count per item
- Platform and device information per play

### Plex Statistics & Analytics

The analytics suite provides deep insights into your media server usage.

#### User Analytics
- Per-user watch statistics
- Most active users
- Watch time trends

#### Device Analytics
- Breakdown of devices and platforms used for playback
- Device usage frequency charts

#### Transcode Analytics
- Direct Play vs. Direct Stream vs. Transcode ratios
- Transcode decision reasons
- Hardware acceleration usage

#### Codec Analytics
- Video and audio codec distribution across your library
- Codec usage in active streams

#### Quality Score
- Library quality scoring based on resolution, codec, and bitrate
- Identify low-quality items that may benefit from upgrades

#### Bandwidth Forecast
- Historical bandwidth usage patterns
- Forecasted bandwidth needs based on usage trends

#### Collection Statistics
- Per-collection completion stats
- Collection size and watch progress

#### Series Progress
- Episode completion tracking per series
- Per-user series progress

### Library Enrichment

When Plex is connected, watch status information is overlaid on library items throughout the dashboard:

- **Library page** - Items show watched/unwatched badges
- **Watch count** - How many times an item has been played
- **Last watched date** - When the item was most recently viewed
- **Watched by** - Which Plex users have watched the item

This enrichment data is also available to the Library Cleanup feature for making watch-aware cleanup decisions.

---

## Cache Management

Arr Dashboard caches Plex library metadata and Tautulli watch data to avoid excessive API calls.

### Cache Types

| Cache | Source | Purpose |
|-------|--------|---------|
| **PlexCache** | Plex | Library metadata (titles, ratings, file info) |
| **PlexEpisodeCache** | Plex | Episode-level data for series |
| **TautulliCache** | Tautulli | Watch history and activity data |

### Cache Refresh

- Caches refresh automatically on a schedule
- **Cache Health** status is tracked via `CacheRefreshStatus`
- You can trigger a manual cache refresh from the dashboard
- Stale caches trigger a `CACHE_REFRESH_STALE` notification event (if notifications are configured)

### Manual Refresh

1. Navigate to the Plex analytics or library section
2. Click the **Refresh** button to force a cache update
3. Wait for the refresh to complete (large libraries may take a moment)

---

## Best Practices

### Optimize Cache Performance

- Let caches refresh on their default schedule unless you need immediate data
- Large Plex libraries (10,000+ items) may take longer to cache initially
- Episode-level caching adds granularity but increases cache size

### Use Tautulli for Full Analytics

- Plex alone provides basic watch status; Tautulli unlocks the full analytics suite
- Ensure Tautulli is connected to the same Plex server for accurate data correlation
- Tautulli must be running and accessible for watch history enrichment

### Network Considerations

- Plex and Tautulli instances should be reachable from the Arr Dashboard host
- If running in Docker, ensure proper network configuration between containers
- Use internal/LAN addresses rather than remote access URLs when possible

---

## Troubleshooting

### "Cannot connect to Plex"

**Causes:**
- Incorrect Plex URL or token
- Plex server is not running
- Network/firewall blocking the connection

**Solutions:**
1. Verify the Plex URL is reachable from the Arr Dashboard host
2. Confirm the Plex token is valid and has not expired
3. Test the connection via **Settings -> Services -> Test Connection**
4. Check firewall rules allow traffic on port 32400 (default Plex port)

### "Cache is stale" / No data showing

**Causes:**
- Initial cache has not been built yet
- Cache refresh failed
- Plex/Tautulli connection dropped after initial setup

**Solutions:**
1. Trigger a manual cache refresh
2. Check the cache health status in the analytics section
3. Verify that the Plex/Tautulli instances are still reachable
4. Review the `CacheRefreshStatus` for error details

### "Tautulli data not appearing"

**Causes:**
- Tautulli instance not added or misconfigured
- Tautulli is not connected to the same Plex server
- Tautulli API key is incorrect

**Solutions:**
1. Verify Tautulli is added in **Settings -> Services**
2. Test the Tautulli connection
3. Confirm Tautulli is monitoring the correct Plex server
4. Check that the Tautulli API key matches (Settings -> Web Interface in Tautulli)

### "Now Playing shows no streams"

**Causes:**
- No one is currently watching anything
- Plex connection is stale
- Session snapshot not yet captured

**Solutions:**
1. Start playing something on Plex to verify
2. Check the Plex instance connection status
3. Wait a few seconds for the next refresh cycle

### "Analytics charts are empty"

**Causes:**
- Insufficient watch history data
- Tautulli not connected (required for most analytics)
- Cache not yet populated

**Solutions:**
1. Ensure Tautulli is configured and connected
2. Allow time for watch history to accumulate
3. Trigger a cache refresh to pull latest data

---

## API Reference

### Now Playing

```bash
GET /api/plex/now-playing/:instanceId
```

### On Deck

```bash
GET /api/plex/on-deck/:instanceId
```

### Recently Added

```bash
GET /api/plex/recently-added/:instanceId
```

### Watch History

```bash
GET /api/plex/analytics/history/:instanceId
```

### Watch Enrichment

```bash
GET /api/plex/watch-enrichment/:instanceId
```

### Cache Management

```bash
# Cache health status
GET /api/plex/cache/health

# Trigger cache refresh
POST /api/plex/cache/refresh/:instanceId
```

### Analytics Endpoints

```bash
# User analytics
GET /api/plex/analytics/users/:instanceId

# Device analytics
GET /api/plex/analytics/devices/:instanceId

# Transcode analytics
GET /api/plex/analytics/transcode/:instanceId

# Codec analytics
GET /api/plex/analytics/codec/:instanceId

# Bandwidth analytics
GET /api/plex/analytics/bandwidth/:instanceId

# Quality score
GET /api/plex/analytics/quality-score/:instanceId

# Bandwidth forecast
GET /api/plex/analytics/forecast/:instanceId

# Collection statistics
GET /api/plex/analytics/collections/:instanceId

# Episode completion
GET /api/plex/analytics/episode-completion/:instanceId

# Series progress
GET /api/plex/series-progress/:instanceId
```

### Server Identity

```bash
GET /api/plex/identity/:instanceId
```

### Tautulli

```bash
# Activity (current streams via Tautulli)
GET /api/tautulli/activity/:instanceId

# Watch history
GET /api/tautulli/history/:instanceId

# Server stats
GET /api/tautulli/stats/:instanceId

# Cache management
GET /api/tautulli/cache/health
POST /api/tautulli/cache/refresh/:instanceId
```
