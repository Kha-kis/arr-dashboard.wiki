# Unraid Deployment Guide

Complete guide for deploying Arr Dashboard on Unraid.

> [!IMPORTANT]
> Docker SQLite requires a persistent, writable directory on eligible local ext4, XFS, Btrfs, or ZFS storage. The Unraid FUSE user-share layer at `/mnt/user/...` is outside that contract even when its pool is local. For a fresh installation, verify a direct local pool directory or a Docker-managed named volume before first boot. `/mnt/cache/appdata/arr-dashboard` is an example when the pool is named `cache`.
>
> A reporter confirmed that the same v2.25.1 image refused the user share and started on the direct pool path in their environment. Preserve existing bound databases, containers, secrets, coordination files and backups. Changing the host source of a bound database requires a verified continuity or recovery procedure. [Reporter evidence](https://github.com/Kha-kis/arr-dashboard/issues/913#issuecomment-7165409411) · [SQLite storage and recovery guide](https://github.com/Kha-kis/arr-dashboard/blob/main/docs/SQLITE-STORAGE.md)

## Installation Methods

### Method 1: Community Applications (Recommended)

Arr Dashboard is available in Unraid Community Applications:

1. Open **Apps** tab in Unraid
2. Search for **"Arr Dashboard"**
3. Click **Install**
4. Confirm the template's `/config` source meets the SQLite storage requirements above. Set PUID/PGID to match the data directory owner.
5. Click **Apply**

### Method 2: Docker Run

1. Go to **Docker** tab in Unraid
2. Click **Add Container**
3. Fill in:
   - **Name:** `arr-dashboard`
   - **Repository:** `khak1s/arr-dashboard:latest`
   - **Network Type:** `Bridge`
   - **WebUI:** `http://[IP]:[PORT:3000]`
   - **Port:** `3000` → `3000` (TCP)
   - **Path:** `/config` → `/mnt/cache/appdata/arr-dashboard` (example for a fresh install on an eligible pool named `cache`)
   - **Variable:** `PUID` → `99`
   - **Variable:** `PGID` → `100`
4. Click **Apply**

### Method 3: Docker Compose Manager

1. Install "Docker Compose Manager" from Community Applications
2. Create a new compose stack:

```yaml
services:
  arr-dashboard:
    image: khak1s/arr-dashboard:latest
    container_name: arr-dashboard
    environment:
      - PUID=99
      - PGID=100
    ports:
      - "3000:3000"
    volumes:
      - /mnt/cache/appdata/arr-dashboard:/config # Fresh install example for a pool named cache
    restart: unless-stopped
```

3. Start the stack

---

## Post-Installation Setup

1. **Open the dashboard**: `http://your-unraid-ip:3000`

2. **Create admin account**: Choose Password, OIDC, or start with Password and add Passkeys later

3. **Add your instances**: Go to **Settings → Services**
   - Click **Add Service**
   - **URL**: `http://sonarr:8989` or `http://192.168.x.x:8989`
   - **API Key**: Found in your *arr app under Settings → General
   - Click **Test Connection**, then **Save**

4. **Optional - TMDB API key**: For the Discover page
   - Get a free key from [TMDB](https://www.themoviedb.org/settings/api)
   - Add in **Settings → Account → TMDB API Key**

---

## Environment Variables

Add these in the Unraid Docker template under "Add another Path, Port, Variable, Label or Device":

### Required

| Variable | Unraid Default | Description |
|----------|---------------|-------------|
| `PUID` | `99` | Unraid user ID |
| `PGID` | `100` | Unraid group ID |

### Recommended

| Variable | Default | Description |
|----------|---------|-------------|
| `DATABASE_URL` | `file:/config/prod.db` | Database path |
| `SESSION_TTL_HOURS` | `24` | Session duration |
| `BACKUP_PASSWORD` | Auto-generated | For encrypted backups |

### Optional

| Variable | Default | Description |
|----------|---------|-------------|
| `LOG_LEVEL` | `info` | Logging verbosity |
| `API_RATE_LIMIT_MAX` | `200` | Rate limit |

### WebAuthn/Passkeys

For passkey authentication (requires HTTPS):

| Variable | Description |
|----------|-------------|
| `WEBAUTHN_RP_ID` | Your domain (e.g., `arr.yourdomain.com`) |
| `WEBAUTHN_ORIGIN` | Full URL (e.g., `https://arr.yourdomain.com`) |

> **Note:** Passkeys require HTTPS. For local Unraid access over HTTP, passkeys only work on `localhost`.

---

## Using PostgreSQL

For larger deployments, use PostgreSQL instead of SQLite:

1. Install PostgreSQL from Community Applications
2. Create a database for Arr Dashboard
3. Add environment variable:
   - **Key:** `DATABASE_URL`
   - **Value:** `postgresql://user:password@postgres:5432/arr_dashboard`

The application automatically detects and configures for PostgreSQL.

---

## Connecting to *arr Instances

### Same Unraid Server

Use container names if on the same Docker network:
- `http://sonarr:8989`
- `http://radarr:7878`
- `http://prowlarr:9696`
- `http://lidarr:8686`
- `http://readarr:8787`
- `http://plex:32400`
- `http://tautulli:8181`
- `http://jellyseerr:5055` or `http://overseerr:5055`

Or use Unraid's IP with the mapped port:
- `http://192.168.x.x:8989`

### Different Server

Use the server's IP address:
- `http://192.168.x.y:8989`

### Through Reverse Proxy

If your *arr apps are behind a reverse proxy:
- `https://sonarr.yourdomain.com`

---

## Custom Port

If port 3000 is already in use:

1. Change the port mapping: `8080` → `3000`
2. Access via `http://your-unraid-ip:8080`

---

## Backup

### Built-in Backup (Recommended)

1. Optionally set `BACKUP_PASSWORD` environment variable
2. Go to **Settings → Backup**
3. Configure automated backups or create manual backups
4. Download and verify the encrypted backup. The in-container directory is `/config/backups/` on the verified persistent mount.

See [[Backup and Restore]] for details.

### Manual File Backup

1. Stop the container
2. Preserve the existing verified configuration directory and its sidecars as a filesystem backup. Keep the original mount and binding. Use a verified encrypted application backup and the supported Restore procedure for a separately enrolled destination.
3. Restart the container

---

## Updating

### Via Unraid UI

1. Go to **Docker** tab
2. Click the `arr-dashboard` container
3. Click **Check for Updates** or **Force Update**
4. Click **Apply**

### Before replacing the container

Verify the current persistent mount and an applicable encrypted backup. Preserve the original configuration and secrets. Keep container replacement paused if the source mount is unsupported or storage identity is uncertain. For a routine upgrade, stop the old writer and reuse the same verified permanent mount. Follow the [SQLite storage and recovery guide](https://github.com/Kha-kis/arr-dashboard/blob/main/docs/SQLITE-STORAGE.md) if the mount needs to change.

---

## Reverse Proxy Setup

### Nginx Proxy Manager

1. Add Proxy Host
2. **Domain:** `arr.yourdomain.com`
3. **Forward Hostname:** `arr-dashboard` (container name) or Unraid IP
4. **Forward Port:** `3000`
5. Enable SSL with Let's Encrypt

### Traefik

Add labels to your docker-compose:

```yaml
labels:
  - "traefik.enable=true"
  - "traefik.http.routers.arr-dashboard.rule=Host(`arr.yourdomain.com`)"
  - "traefik.http.routers.arr-dashboard.entrypoints=websecure"
  - "traefik.http.routers.arr-dashboard.tls.certresolver=letsencrypt"
  - "traefik.http.services.arr-dashboard.loadbalancer.server.port=3000"
```

---

## Performance Tips

- **Use SSD** for the appdata share (SQLite performs better on SSD)
- **PostgreSQL** for large libraries (10k+ items)
- **Memory**: Container uses ~300-500MB RAM under typical load (higher end when Plex/Tautulli caching is active)

---

## Troubleshooting

### Can't Connect to *arr Instances

1. Verify URLs are correct
2. Check if containers are on the same network
3. Try using IP address instead of container name
4. Verify API keys are correct

### Database Locked Error

Only one container can access SQLite at a time. Ensure you don't have multiple instances running.

### Container Won't Start

Check logs:
```bash
docker logs arr-dashboard
```

Common issues:
- Port 3000 already in use
- Volume permission issues
- Database migration errors
- `sqlite-mount-required` during `database-file` on an Unraid FUSE user share. See the storage guidance above.

### Permission Issues

Ensure PUID/PGID match the owner of your appdata directory:
- Unraid defaults: `PUID=99`, `PGID=100`

---

## Security Hardening

For additional security on a fresh install, adjust the example path to the verified local pool directory:

```bash
docker run -d \
  --name arr-dashboard \
  --security-opt=no-new-privileges:true \
  --cap-drop=ALL \
  -p 3000:3000 \
  -v /mnt/cache/appdata/arr-dashboard:/config \
  -e PUID=99 \
  -e PGID=100 \
  khak1s/arr-dashboard:latest
```

| Option | Description |
|--------|-------------|
| `--security-opt=no-new-privileges:true` | Prevents privilege escalation |
| `--cap-drop=ALL` | Drops all Linux capabilities |

---

## Support

- **GitHub Issues:** [Report bugs](https://github.com/Kha-kis/arr-dashboard/issues)
- **Community Applications:** Search "Arr Dashboard" in Apps tab
