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
  - **Tautulli** - Plex analytics (requires Plex)
  - **Jellyseerr/Overseerr** - Media request management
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

3. **Add your *arr instances**: Go to **Settings → Services**
   - Click **Add Service**
   - Enter a friendly name
   - Enter the URL (e.g., `http://sonarr:8989` or `http://192.168.1.100:8989`)
   - Enter the API key (found in your *arr app under Settings → General)
   - Select the service type (Sonarr, Radarr, Prowlarr, Lidarr, or Readarr)
   - Click **Test Connection**, then **Save**

4. **Add Plex** (optional): Go to **Settings → Services**
   - Add a Plex service with your Plex server URL and token
   - Optionally add Tautulli for enriched watch history and analytics

5. **Add Jellyseerr/Overseerr** (optional): Go to **Settings → Services**
   - Add a Seerr service with your Jellyseerr or Overseerr URL and API key
   - Manage media requests directly from the dashboard

6. **Optional: Add TMDB API key**: For the Discover page
   - Get a free API key from [TMDB](https://www.themoviedb.org/settings/api)
   - Go to **Settings → Account → TMDB API Key**

## Verify Installation

After setup, you should see:

- **Dashboard**: Queue items from all instances
- **Calendar**: Upcoming releases
- **Library**: Your movies and TV shows
- **Search**: Global indexer search (requires Prowlarr)
- **Discover**: Trending content (requires TMDB API key)
- **Requests**: Media requests (requires Jellyseerr/Overseerr)

## Next Steps

- [[Environment Variables]] - Customize your installation
- [[TRaSH Guides Integration]] - Apply quality profiles and naming schemes
- [[Hunting Auto-Search]] - Set up automated searching
- [[Notifications]] - Configure Discord, Slack, Telegram, Email, and other notification channels
- [[Library Cleanup]] - Set up rule-based library cleanup with approval workflow
- [[Queue Cleaner]] - Manage and resolve queue issues across instances
- [[Plex and Tautulli]] - Set up media server analytics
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
