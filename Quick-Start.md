# Quick Start Guide

Get Arr Dashboard running in 5 minutes.

## Prerequisites

- Docker installed on your system
- One or more of the following services running (all optional):
  - **Sonarr** - TV show management
  - **Radarr** - Movie management
  - **Prowlarr** - Indexer management
  - **Lidarr** - Music management
  - **Readarr** - Book management
  - **Plex** - Media server
  - **Tautulli** - Optional Plex enrichment (richer codec/LAN-WAN/platform metadata; analytics work without it as of v2.17.0)
  - **Jellyfin** - Media server with full Statistics-tab parity to Plex
  - **Emby** - Media server (shares Jellyfin backend)
  - **Seerr** (Jellyseerr or Overseerr) - Media request management
- API keys from the services you want to connect

## Installation

### Docker Run (Simplest)

```bash
docker run -d \
  --name arr-dashboard \
  -p 3000:3000 \
  -v /path/to/config:/config \
  -e PUID=1000 \
  -e PGID=1000 \
  --restart unless-stopped \
  khak1s/arr-dashboard:latest
```

### Docker Compose (Recommended)

Create a `docker-compose.yml` file:

```yaml
services:
  arr-dashboard:
    image: khak1s/arr-dashboard:latest
    container_name: arr-dashboard
    environment:
      - PUID=1000  # Run `id -u` on host
      - PGID=1000  # Run `id -g` on host
    volumes:
      - ./config:/config
    ports:
      - 3000:3000
    restart: unless-stopped
```

Start the container:

```bash
docker-compose up -d
```

### Unraid

See [[Unraid Deployment]] for detailed Unraid instructions, or search "Arr Dashboard" in Community Applications.

## Initial Setup

1. **Open the dashboard**: Navigate to `http://your-server-ip:3000`

2. **Create admin account**: On first run, you'll be prompted to create an admin account
   - Choose **Password** for simple setup
   - Choose **OIDC** if you use Authelia/Authentik
   - See [[Authentication Guide]] for details

3. **Follow the Getting Started banner** (v2.14.0+): When you have fewer than three services configured, Arr Dashboard shows a **Getting Started** banner on the Services page that walks you through setup. It lists recommended services (Plex, Sonarr, Radarr, Seerr, Tautulli, Jellyfin, Emby, Prowlarr) with a description for each and marks Plex and Seerr with an **Auto-setup** badge if you want to use their OAuth flows. Click any service in the banner to jump straight into the add-instance form with that service type pre-selected.

4. **Add your *arr instances**: Go to **Settings → Services**
   - Click **Add Service**
   - Enter a friendly name
   - Enter the URL (e.g., `http://sonarr:8989` or `http://192.168.1.100:8989`)
   - Enter the API key (found in your *arr app under Settings → General)
   - Select the service type (Sonarr, Radarr, Prowlarr, Lidarr, or Readarr)
   - Click **Test Connection**, then **Save**

   > **Tip:** After you've added your first service, the form will offer **URL suggestions** for companion services. For example, if you added Plex at `192.168.1.100:32400`, the form will suggest `192.168.1.100:5055` for Seerr and `192.168.1.100:8181` for Tautulli. Click a suggestion to auto-fill the URL.

5. **Add Plex** (optional): Go to **Settings → Services**
   - Use the **Connect with Plex** button for OAuth-assisted setup (v2.14.0+), which signs you in via plex.tv and auto-fills the URL and token — or enter them manually
   - Optionally add Tautulli for richer codec / LAN-WAN / platform enrichment on captured Plex sessions (analytics themselves work without it as of v2.17.0)
   - See [[Plex and Tautulli Integration]] for the full OAuth walkthrough

6. **Add Jellyfin or Emby** (optional): Go to **Settings → Services**
   - Select **Jellyfin** or **Emby**, enter the URL and API key
   - Jellyfin/Emby include full analytics natively — no separate Tautulli-equivalent is required
   - See [[Jellyfin and Emby Integration]] for details

7. **Add Seerr** (optional): Go to **Settings → Services**
   - Enter the Seerr Base URL and use **Sign in to Seerr with Plex** (v2.14.0+) to pull the API key automatically via your Plex account — or enter the key manually
   - Manage media requests directly from the dashboard
   - See [[Seerr Integration]] for the full setup walkthrough

8. **Optional: Add TMDB API key**: For the Discover page
   - Get a free API key from [TMDB](https://www.themoviedb.org/settings/api)
   - Go to **Settings → Account → TMDB API Key**

### Connection Test Feedback (v2.14.0+)

When you click **Test Connection**, Arr Dashboard shows detailed results:

- **Success**: displays the service version (e.g., `v2.17.0`) so you can confirm you're on a supported release
- **Failure**: shows a specific error message with troubleshooting hints — common causes include an authentication proxy intercepting requests, incorrect API key, or an unreachable URL

## Verify Installation

After setup, you should see:

- **Dashboard**: Queue items from all instances
- **Calendar**: Upcoming releases
- **Library**: Your movies and TV shows
- **Search**: Global indexer search (requires Prowlarr)
- **Discover**: Trending content (requires TMDB API key)
- **Requests**: Media requests (requires Seerr)

## Next Steps

- [[Environment Variables]] - Customize your installation
- [[TRaSH Guides Integration]] - Apply quality profiles and naming schemes
- [[Hunting Auto-Search]] - Set up automated searching
- [[Notifications]] - Configure Discord, Slack, Telegram, Email, and other notification channels
- [[Library Cleanup]] - Set up rule-based library cleanup with approval workflow
- [[Queue Cleaner]] - Manage and resolve queue issues across instances
- [[Plex and Tautulli Integration]] - Set up Plex media server analytics
- [[Jellyfin and Emby Integration]] - Set up Jellyfin/Emby media server analytics
- [[Backup and Restore]] - Configure backups
- [[Authentication Guide]] - Set up OIDC or Passkeys

## Updating

### Docker Compose

```bash
docker-compose pull
docker-compose up -d
```

### Docker Run

```bash
docker pull khak1s/arr-dashboard:latest
docker stop arr-dashboard
docker rm arr-dashboard
# Re-run the docker run command from installation
```

## Troubleshooting

If you encounter issues:

1. Check container logs: `docker logs arr-dashboard`
2. Verify your services are accessible from the container
3. See [[Troubleshooting]] for common issues
