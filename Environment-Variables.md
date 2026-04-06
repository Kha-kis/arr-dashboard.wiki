# Environment Variables Reference

Complete reference for all environment variables supported by Arr Dashboard.

## Core Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `PUID` | `911` | User ID for file permissions |
| `PGID` | `911` | Group ID for file permissions |
| `DATABASE_URL` | `file:/config/prod.db` | Database connection string |

### PUID/PGID

Set these to match the owner of your config directory. This follows the [LinuxServer.io convention](https://docs.linuxserver.io/general/understanding-puid-and-pgid).

```bash
# Find your user/group IDs
id -u  # PUID
id -g  # PGID
```

> **Two modes are supported:**
>
> **PUID/PGID (default):** Container starts as root, sets up permissions, then drops privileges. Follows the [LinuxServer.io convention](https://docs.linuxserver.io/general/understanding-puid-and-pgid).
>
> **Rootless (`--user`):** Run with `--user UID:GID` or Kubernetes `securityContext.runAsUser`. No root required — ideal for security-hardened deployments. Ensure `/config` is writable by the specified user. PUID/PGID env vars are ignored in this mode.

**Common values:**
- Linux: Usually `1000`/`1000`
- Unraid: `99`/`100`
- Synology: Check your user settings

### DATABASE_URL

Supports SQLite (default) or PostgreSQL:

```bash
# SQLite (default)
DATABASE_URL="file:/config/prod.db"

# PostgreSQL
DATABASE_URL="postgresql://user:password@hostname:5432/arr_dashboard"

# PostgreSQL with SSL
DATABASE_URL="postgresql://user:password@hostname:5432/arr_dashboard?sslmode=require"
```

---

## Session & Security

| Variable | Default | Description |
|----------|---------|-------------|
| `SESSION_TTL_HOURS` | `24` | Session expiration time in hours (max: 720) |
| `SESSION_COOKIE_NAME` | `arr_session` | Name of the session cookie |
| `ENCRYPTION_KEY` | Auto-generated | 32-byte hex key for AES-256-GCM encryption |
| `SESSION_COOKIE_SECRET` | Auto-generated | 32-byte hex key for cookie signing |
| `PASSWORD_POLICY` | `strict` | Password policy: `strict` (uppercase, lowercase, number, special char) or `relaxed` (minimum length only) |

> **Note:** `ENCRYPTION_KEY` and `SESSION_COOKIE_SECRET` are auto-generated on first run and stored in `/config/secrets.json`. You typically don't need to set these manually.

---

## Backup

| Variable | Default | Description |
|----------|---------|-------------|
| `BACKUP_PASSWORD` | Auto-generated | Password for encrypted backups |

### Backup Password Behavior

- If not set, a secure password is auto-generated and stored in `secrets.json`
- Setting `BACKUP_PASSWORD` is recommended for easier migration between servers
- You need this password to restore backups on a different server

See [[Backup and Restore]] for details.

---

## WebAuthn/Passkeys

| Variable | Default | Description |
|----------|---------|-------------|
| `WEBAUTHN_RP_NAME` | `Arr Dashboard` | Display name shown to users during passkey registration |
| `WEBAUTHN_RP_ID` | `localhost` | Your domain without protocol (e.g., `arr.example.com`) |
| `WEBAUTHN_ORIGIN` | `http://localhost:3000` | Full origin URL with protocol |

### Configuration Examples

**Local development:**
```yaml
WEBAUTHN_RP_ID: localhost
WEBAUTHN_ORIGIN: http://localhost:3000
```

**Production with custom domain:**
```yaml
WEBAUTHN_RP_ID: arr.example.com
WEBAUTHN_ORIGIN: https://arr.example.com
```

> **Important:** Passkeys require HTTPS in production. The `WEBAUTHN_RP_ID` must match your domain exactly (no protocol, no port).

See [[Authentication Guide]] for passkey setup.

---

## Rate Limiting

| Variable | Default | Description |
|----------|---------|-------------|
| `API_RATE_LIMIT_MAX` | `200` | Maximum requests per time window |
| `API_RATE_LIMIT_WINDOW` | `1 minute` | Time window for rate limiting |

---

## Network

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT` | `3000` | Web server port |
| `API_PORT` | `3001` | API server port (internal) |
| `HOST` | `0.0.0.0` | Listen address |
| `API_CORS_ORIGIN` | `localhost:3000,3001` | Allowed CORS origins (comma-separated) |

> **Note:** In Docker, you typically only expose port 3000. The API runs on 3001 internally and is proxied through the web server.

---

## Logging

| Variable | Default | Description |
|----------|---------|-------------|
| `LOG_LEVEL` | `info` (prod) / `debug` (dev) | Logging level |
| `NODE_ENV` | `production` | Environment mode |

**Log levels:** `debug`, `info`, `warn`, `error`

---

## TRaSH Guides

| Variable | Default | Description |
|----------|---------|-------------|
| `GITHUB_TOKEN` | - | Optional GitHub token for higher API rate limits |
| `TRASH_UPDATE_CHECK_INTERVAL_HOURS` | `24` | How often to check for TRaSH Guide updates |
| `TRASH_UPDATE_SCHEDULER_ENABLED` | `true` | Enable/disable automatic update checks |

> **Note:** TRaSH Guides fetches data from GitHub. Without a token, you're limited to 60 requests/hour. With a token, you get 5,000 requests/hour.

---

## Service Configuration Note

Plex, Tautulli, and Seerr connections are configured through the web UI under **Settings → Services**, not via environment variables. Add them just like *arr instances with their URL and API key/token.

---

## Complete Docker Compose Example

```yaml
services:
  arr-dashboard:
    image: khak1s/arr-dashboard:latest
    container_name: arr-dashboard
    environment:
      # Core
      - PUID=1000
      - PGID=1000

      # Session
      - SESSION_TTL_HOURS=24

      # Password policy (optional - defaults to strict)
      # - PASSWORD_POLICY=relaxed

      # Backup (recommended for migration)
      - BACKUP_PASSWORD=your-strong-password-here

      # WebAuthn (if using passkeys)
      - WEBAUTHN_RP_ID=arr.example.com
      - WEBAUTHN_ORIGIN=https://arr.example.com

      # Optional
      - LOG_LEVEL=info
      - GITHUB_TOKEN=ghp_your_token_here
    volumes:
      - ./config:/config
    ports:
      - 3000:3000
    restart: unless-stopped
```

---

## PostgreSQL Example

```yaml
services:
  arr-dashboard:
    image: khak1s/arr-dashboard:latest
    container_name: arr-dashboard
    environment:
      - PUID=1000
      - PGID=1000
      - DATABASE_URL=postgresql://arr:password@postgres:5432/arr_dashboard
    volumes:
      - ./config:/config
    ports:
      - 3000:3000
    depends_on:
      - postgres
    restart: unless-stopped

  postgres:
    image: postgres:16-alpine
    container_name: arr-postgres
    environment:
      - POSTGRES_USER=arr
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=arr_dashboard
    volumes:
      - ./postgres-data:/var/lib/postgresql/data
    restart: unless-stopped
```

---

## Zero Configuration

For basic operation, no environment variables are required. The application will:

- Use SQLite database at `/config/prod.db`
- Auto-generate encryption keys
- Auto-generate backup password
- Use default session settings
- Use strict password policy

Just mount the `/config` volume and you're ready to go!
