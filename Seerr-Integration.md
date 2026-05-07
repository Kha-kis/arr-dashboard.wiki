# Seerr Integration Guide

The Seerr integration brings media request management directly into Arr Dashboard, allowing you to view, approve, decline, and manage requests without leaving the dashboard.

## Overview

With a Seerr instance connected, you get:

- **Approval Queue** - Pending requests requiring your attention
- **All Requests** - Full request list with filtering and sorting
- **User Management** - View users, quotas, and request activity
- **Issues** - Track reported media issues
- **Notification Agents** - View Seerr notification configuration
- **Audit History** - Complete action log of all request decisions
- **Library Enrichment** - Request status badges on library and discover pages

Both **Jellyseerr** and **Overseerr** are supported through the same integration. The dashboard auto-detects which variant you are running and labels it "Seerr" throughout the UI.

---

## Prerequisites

Before setting up the integration:

1. A running **Jellyseerr** or **Overseerr** instance
2. An API key from your Seerr instance (Settings → General → API Key) — or an admin Plex account to use auto-setup
3. Network connectivity between Arr Dashboard and the Seerr instance

---

## Configuration

### Adding a Seerr Instance

You can add a Seerr instance in two ways: **auto-setup via Plex sign-in** (recommended if you use Plex with Seerr) or manual URL + API key entry.

#### Option A: Sign in to Seerr with Plex (Auto-Setup)

Introduced in v2.14.0, this flow reuses your Plex account to authenticate to Seerr and pulls the API key automatically, so you never have to touch Seerr's settings page.

1. Go to **Settings → Services**
2. Click **Add Instance** and select **Seerr** as the service type
3. Enter a **Name** and the **Base URL** of your Seerr instance (e.g., `http://192.168.1.100:5055`)
4. Click **Sign in to Seerr with Plex**
   - If you haven't connected Plex yet, the button triggers the Plex OAuth popup first (see [Plex OAuth](Plex-and-Tautulli-Integration#adding-a-plex-instance))
5. Once Plex authorizes, Arr Dashboard:
   - Authenticates to Seerr using your Plex token
   - Fetches the Seerr API key from the admin settings endpoint
   - Auto-fills the **API Key** field
6. Click **Save**

> **Tip:** The **Base URL** must be filled in before the **Sign in to Seerr with Plex** button becomes available. In edit mode, the button is labelled **Re-authenticate Seerr with Plex**.

**Requirements for auto-setup:**

- Your Plex account must have **admin access** on the Seerr instance (regular users cannot read the settings endpoint)
- The Seerr instance must have **Plex login enabled** (Settings → Users → Enable Plex Login)
- The Base URL must be reachable from the Arr Dashboard host

If auto-setup fails, you'll see a specific error message explaining the cause (admin access missing, Plex sign-in disabled, URL unreachable, etc.). You can always fall back to manual entry below.

#### Option B: Manual Entry

1. Go to **Settings → Services**
2. Click **Add Instance**
3. Select **Seerr** as the service type
4. Enter:
   - **Name** - A friendly label (e.g., "Seerr")
   - **URL** - Your Seerr URL (e.g., `http://192.168.1.100:5055`)
   - **API Key** - Your Seerr API key
5. Click **Test Connection** to verify
6. Click **Save**

### Finding Your Seerr API Key

If you need to find the key manually (or if auto-setup isn't an option):

1. Log in to your Seerr instance as an admin
2. Navigate to **Settings → General**
3. Copy the **API Key** value

---

## Features

### Approval Queue Tab

The Approval Queue is the primary workspace for managing incoming requests.

| Information | Description |
|-------------|-------------|
| **Title** | Requested movie or TV show |
| **Type** | Movie or TV series |
| **Requested By** | User who made the request |
| **Request Date** | When the request was submitted |
| **Status** | Pending, Approved, Declined, Available |
| **Media Status** | Processing, Partially Available, Available |

**Actions available:**
- **Approve** - Approve the request and send it to Sonarr/Radarr with the request's default profile
- **Options** - Open a profile-picker dialog to override the quality profile, root folder, or server before approving (see [Approving with a Custom Quality Profile](#approving-with-a-custom-quality-profile) below)
- **Decline** - Decline the request with an optional reason
- **Delete** - Remove the request entirely

Pending request counts are displayed as badges on the tab for quick reference.

#### Approving with a Custom Quality Profile

Added in **v2.18.4**. Click the **Options** button next to a pending request to open a dialog where you can override the request's:

- **Quality profile** (e.g. route a particular requester's content to a different profile)
- **Root folder** (e.g. send anime to `/data/media/anime` instead of `/data/media/tv`)
- **Server** (when multiple Radarr/Sonarr servers are configured in Seerr)

The dropdowns are populated from the live Radarr/Sonarr configuration registered in your Seerr/Jellyseerr instance — the same source the original Seerr request UI uses. The current request's selection (or the server's default if the request doesn't have one yet) is pre-selected.

The one-click **Approve** button beside Options is unchanged — overrides are entirely opt-in. When you approve via the Options dialog, the override values are recorded in the audit log alongside the approval.

> **Note:** if Seerr/Jellyseerr has no Radarr/Sonarr servers configured for the request's media type, the dialog shows a "No servers configured" message and the Approve button is disabled. Add a server in Seerr settings to use overrides.

### All Requests Tab

View the complete list of all requests across all statuses:

- Filter by status (Pending, Approved, Declined, Available)
- Filter by media type (Movies, TV Shows)
- Sort by date, title, or status
- Click any request to view full details in the request detail modal

### Request Detail Modal

Clicking a request opens a detail modal with:

- Full media metadata (title, year, overview, poster)
- Request history and status timeline
- Available actions (approve, decline, delete, retry)
- Requesting user information

### Users Tab

Manage Seerr users from within the dashboard:

| Information | Description |
|-------------|-------------|
| **Username** | Seerr display name |
| **Email** | User email address |
| **Request Count** | Total requests made |
| **Quota** | Current quota usage and limits |
| **Permissions** | User permission level |

You can view user settings and quota details through the user settings dialog.

### Issues Tab

Track and manage media issues reported by users:

| Issue Type | Description |
|------------|-------------|
| **Video** | Video playback or quality issues |
| **Audio** | Audio sync, missing tracks, quality |
| **Subtitle** | Missing or incorrect subtitles |
| **Other** | General media issues |

Issues display their current status (Open or Resolved) and can be filtered accordingly.

### Notifications Tab

View the notification agents configured in your Seerr instance:

- See which notification services are enabled (Discord, Slack, Email, etc.)
- View agent configuration status
- Notification agents are managed in the Seerr instance itself; this tab provides a read-only overview

### History Tab

The audit log tracks all actions taken on requests through Arr Dashboard:

| Field | Description |
|-------|-------------|
| **Action** | Approve, Decline, Delete, Retry |
| **Request** | The affected request title |
| **Performed By** | Who took the action |
| **Timestamp** | When the action occurred |
| **Details** | Additional context (decline reason, etc.) |

Actions are logged in the `SeerrActionLog` database table for accountability.

---

## Library Enrichment

When a Seerr instance is connected, request status information appears throughout the dashboard:

### Library Page

- Items show badges indicating whether they were requested through Seerr
- Request status (Pending, Approved, Available) is displayed on library items
- Helps identify which library content originated from user requests

### Discover Page

- TMDB discover results show availability status from Seerr
- See at a glance whether a title has already been requested
- Identify titles that are available, pending, or not yet requested

---

## Best Practices

### Manage Requests Promptly

- Check the Approval Queue regularly for pending requests
- Use the pending count badge to stay on top of new requests
- Approve or decline requests in a timely manner to keep users informed

### Use Multiple Instances

If you run separate Seerr instances (e.g., one for movies, one for TV), you can add both. Use the instance selector at the top of the Requests page to switch between them.

### Leverage Audit History

- Review the History tab periodically to track request management patterns
- Use it to verify who approved specific requests
- Helpful for understanding request volume over time

### Circuit Breaker Protection

Arr Dashboard includes a circuit breaker for Seerr API calls. If the Seerr instance becomes unreachable, the dashboard will gracefully degrade rather than continuously retry failed connections. Once the instance recovers, normal operation resumes automatically.

---

## Troubleshooting

### "Cannot connect to Seerr"

**Causes:**
- Incorrect Seerr URL or API key
- Seerr instance is not running
- Network/firewall blocking the connection

**Solutions:**
1. Verify the Seerr URL is reachable from the Arr Dashboard host
2. Confirm the API key is correct (Settings -> General in Seerr)
3. Test the connection via **Settings -> Services -> Test Connection**
4. Check firewall rules allow traffic on port 5055 (default Seerr port)

### "Approval actions fail"

**Causes:**
- Seerr API key lacks admin permissions
- Seerr's Sonarr/Radarr connections are broken
- The request is in a state that does not allow the action

**Solutions:**
1. Ensure your API key is from an admin account
2. Verify Sonarr/Radarr connections are working in the Seerr settings
3. Check the request status in the Seerr web UI directly

### "No requests showing"

**Causes:**
- No requests have been made yet
- Instance selector pointing to wrong instance
- Cache needs refreshing

**Solutions:**
1. Verify requests exist in the Seerr web UI
2. Check the instance selector at the top of the page
3. Click the refresh button to clear the cache and reload

### "Library enrichment not showing request badges"

**Causes:**
- Seerr instance not configured
- Library items do not have matching TMDB IDs
- Enrichment data not yet fetched

**Solutions:**
1. Ensure a Seerr instance is added in Settings
2. Verify the library items have proper metadata (TMDB IDs)
3. Allow time for enrichment data to load on page navigation

### "Circuit breaker tripped"

**Causes:**
- Seerr instance is down or unreachable
- Repeated connection failures triggered the circuit breaker

**Solutions:**
1. Check that the Seerr instance is running and accessible
2. The circuit breaker resets automatically after a cooldown period
3. Once Seerr is back online, the dashboard will reconnect

---

## API Reference

### Requests

```bash
# List requests (with pagination and filters)
GET /api/seerr/requests/:instanceId

# Get request counts by status
GET /api/seerr/requests/:instanceId/count

# Approve a request
POST /api/seerr/requests/:instanceId/:requestId/approve

# Decline a request
POST /api/seerr/requests/:instanceId/:requestId/decline

# Delete a request
DELETE /api/seerr/requests/:instanceId/:requestId

# Retry a request
POST /api/seerr/requests/:instanceId/:requestId/retry
```

### Users

```bash
# List Seerr users
GET /api/seerr/users/:instanceId
```

### Issues

```bash
# List issues
GET /api/seerr/issues/:instanceId
```

### Notifications

```bash
# List notification agents
GET /api/seerr/notifications/:instanceId
```

### Status

```bash
# Get Seerr instance status
GET /api/seerr/status/:instanceId

# Clear Seerr cache
POST /api/seerr/status/:instanceId/clear-cache
```

### Library Enrichment

```bash
# Get Seerr request status for library items
GET /api/seerr/library-enrichment/:instanceId
```

### Discover Integration

```bash
# Get Seerr availability data for TMDB discover results
GET /api/seerr/discover/:instanceId
```
