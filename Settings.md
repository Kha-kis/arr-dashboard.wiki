# Settings Guide

The Settings page is where you configure all aspects of Arr Dashboard, from service connections and authentication to appearance and backups.

## Overview

Settings is organized into the following tabs:

- **Services** -- Manage *arr, Plex, Tautulli, Jellyfin, Emby, and Seerr connections
- **Tags** -- Organize instances with tags and storage groups
- **Account** -- Username and TMDB API key
- **Auth** -- Password, passkeys, OIDC, and session management
- **Appearance** -- Theme color, dark mode, and calendar week start
- **Backup** -- Database backup configuration and restore
- **Notifications** -- Notification channel setup (see [Notification System](Notification-System))
- **System** -- System info, ports, and restart

---

## Services Tab

The Services tab is where you add, edit, and manage connections to all supported services.

### Supported Services

| Service | Type | Purpose |
|---------|------|---------|
| **Sonarr** | *arr | TV series management |
| **Radarr** | *arr | Movie management |
| **Prowlarr** | *arr | Indexer management |
| **Lidarr** | *arr | Music management |
| **Readarr** | *arr | Book management |
| **Plex** | Media Server | Library and playback |
| **Tautulli** | Analytics | Plex watch history enrichment |
| **Jellyfin** | Media Server | Library, playback, and native analytics |
| **Emby** | Media Server | Library, playback, and native analytics (shares Jellyfin backend) |
| **Seerr** (Jellyseerr/Overseerr) | Requests | Media request management |

### Adding a Service Instance

1. Click **Add Instance** on the Services tab
2. Select the service type
3. Fill in the required fields:

| Field | Description | Required |
|-------|-------------|----------|
| **Name** | Display name for this instance | Yes |
| **Base URL** | Internal URL (e.g., `http://sonarr:8989`) | Yes |
| **API Key** | Service API key (encrypted at rest with AES-256-GCM) | Yes |
| **External URL** | Public-facing URL for browser links (optional) | No |

4. Click **Test Connection** to verify the configuration
5. Save the instance

### Managing Instances

For each configured instance:

| Action | Description |
|--------|-------------|
| **Edit** | Update URL, API key, name, or external URL |
| **Test** | Verify the connection is working |
| **Delete** | Remove the instance and all associated data |
| **Default** | Set as the default instance for its service type |
| **Enable/Disable** | Toggle whether the instance is included in dashboard queries |

### API Key Security

All API keys are encrypted at rest using AES-256-GCM encryption. The encryption key is auto-generated on first run and stored in `secrets.json`. Keys are never exposed in API responses -- only a masked version is shown in the UI.

---

## Tags Tab

Tags help organize instances, especially when running multiple instances of the same service.

### Instance Tags

- Create tags with custom names and colors
- Assign tags to any service instance
- Filter dashboard views by tag

### Storage Groups

Storage groups allow you to link instances that share physical disk storage, enabling accurate combined disk usage statistics that avoid double-counting shared root folders.

---

## Account Tab

### Username

Change your admin username. This is the username used for password-based login.

### TMDB API Key

Configure your TMDB (The Movie Database) API key to enable the Discover feature. The key is stored encrypted alongside other API keys.

To get a TMDB API key:
1. Create an account at [themoviedb.org](https://www.themoviedb.org/)
2. Go to Settings > API
3. Request an API key (free for non-commercial use)
4. Paste the key into the Account settings

---

## Auth Tab

The Auth tab manages all authentication methods and active sessions.

### Password Management

| Action | Description |
|--------|-------------|
| **Change Password** | Update your password (requires current password) |
| **Remove Password** | Remove password auth entirely (requires OIDC to be configured) |

Password requirements: minimum 8 characters, must include uppercase, lowercase, number, and special character.

### Passkey Management

When password authentication is active (and OIDC is not enabled), you can register passkeys (WebAuthn/FIDO2):

| Action | Description |
|--------|-------------|
| **Register Passkey** | Add a new hardware key, biometric, or platform authenticator |
| **Rename Passkey** | Change the display name of a registered passkey |
| **Delete Passkey** | Remove a passkey (cannot delete the last one without alternative auth) |

### OIDC Configuration

Configure OpenID Connect for single sign-on with providers like Authelia, Authentik, Keycloak, or others:

| Field | Description |
|-------|-------------|
| **Issuer URL** | OIDC provider's issuer URL (auto-discovers endpoints) |
| **Client ID** | OAuth2 client identifier |
| **Client Secret** | OAuth2 client secret (encrypted at rest) |

Enabling OIDC disables password and passkey authentication.

### Active Sessions

View and manage all active login sessions:

- Session creation time and last activity
- Browser/device information
- **Revoke** individual sessions or all sessions except the current one

---

## Appearance Tab

### Theme Color

Choose from 10 accent color themes that apply across the entire interface:

- Theme colors affect buttons, focus rings, selections, progress bars, and accent elements
- Changes apply instantly without page reload
- Theme preference is persisted per user

### Dark Mode

Toggle between dark and light mode, or set to follow system preference. Dark mode is the default and recommended setting.

### Week Starts On (v2.14.0+)

Choose whether the calendar week starts on **Sunday** or **Monday**. This controls the column layout of the [Calendar](Calendar-and-History) grid view.

| Setting | Default | Description |
|---------|---------|-------------|
| **Week Starts On** | Sunday | Toggle between Sunday and Monday as the first day of the calendar week |

The setting is stored in your browser's local storage (key: `arr-first-day-of-week`), so each browser / device has its own preference. It does not sync across devices.

---

## Navigation & Sidebar

### Collapsible Sidebar Groups (v2.14.0+)

The sidebar is organized into four collapsible groups for easier navigation in large feature sets:

| Group | Contents |
|-------|----------|
| **Overview** | Pulse, Dashboard, Calendar, Statistics |
| **Media** | Discover, Library, Search, Requests |
| **Maintenance** | Hunting, Queue Cleaner, Library Cleanup, History |
| **Configuration** | Indexers, TRaSH Guides, Settings |

**Behavior:**
- Click a group header to collapse or expand that group
- Collapse state is persisted across sessions (stored in local storage)
- The group containing the currently active page is **automatically expanded** on navigation, so you never lose your place
- Collapsed groups show an indicator dot in the header if the active page lives within them
- Groups are **accessible** — headers are buttons with `aria-expanded`, and items are keyboard-navigable

The grouping layout itself is fixed and not user-configurable.

---

## Backup Tab

### Backup Settings

| Setting | Description | Default |
|---------|-------------|---------|
| **Automated Backups** | Enable scheduled backups | Off |
| **Interval** | How often to create backups | Daily |
| **Retention Count** | Number of backups to keep (older ones auto-deleted) | 7 |

Available intervals: Hourly, Daily, Weekly.

### Manual Operations

| Action | Description |
|--------|-------------|
| **Create Backup** | Immediately create a database backup |
| **Restore Backup** | Restore from a previous backup file |
| **Download Backup** | Download a backup file for off-site storage |
| **Delete Backup** | Remove a specific backup |

Backups include the full database and are stored in the `/config/` volume (Docker) or the project root (development).

---

## Notifications Tab

The Notifications tab provides access to the full notification system configuration. See the dedicated [Notification System](Notification-System) wiki page for complete documentation covering:

- Channel setup (Discord, Slack, Telegram, Email, Gotify, Ntfy, Pushover, Webhooks)
- Event subscriptions
- Test sends
- Delivery logs

---

## System Tab

### System Info

Displays read-only information about the running instance:

| Field | Description |
|-------|-------------|
| **Version** | Current Arr Dashboard version |
| **Database** | Backend in use (SQLite, PostgreSQL) |
| **Runtime** | Node.js version and platform |
| **Uptime** | How long the application has been running |

### Port Configuration

| Setting | Default | Description |
|---------|---------|-------------|
| **Web Port** | 3000 | Port for the frontend |
| **API Port** | 3001 | Port for the backend API |
| **Listen Address** | 0.0.0.0 | Network interface to bind to |

Port changes require a restart to take effect.

### Restart

The **Restart** button triggers a full application restart. This is useful after configuration changes that require a restart, such as port changes.

---

## API Reference

### List Services

```bash
GET /api/services
```

### Add Service

```bash
POST /api/services
Content-Type: application/json

{
  "name": "My Sonarr",
  "service": "sonarr",
  "baseUrl": "http://sonarr:8989",
  "apiKey": "your-api-key"
}
```

### Test Connection

```bash
POST /api/services/test-connection
Content-Type: application/json

{
  "service": "sonarr",
  "baseUrl": "http://sonarr:8989",
  "apiKey": "your-api-key"
}
```

### Get System Info

```bash
GET /api/system/info
```

### Get System Settings

```bash
GET /api/system/settings
```

### Update System Settings

```bash
PUT /api/system/settings
Content-Type: application/json

{
  "apiPort": 3001,
  "webPort": 3000,
  "host": "0.0.0.0"
}
```

### Restart Application

```bash
POST /api/system/restart
```
