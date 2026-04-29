# Frequently Asked Questions

Common questions and answers about Arr Dashboard.

---

## General

### What services does Arr Dashboard support?

Arr Dashboard supports 8 services:

| Service | Purpose |
|---------|---------|
| **Sonarr** | TV series management |
| **Radarr** | Movie management |
| **Prowlarr** | Indexer management and global search |
| **Lidarr** | Music management |
| **Readarr** | Book management |
| **Plex** | Media server (now playing, library, watch status) |
| **Tautulli** | Optional enrichment for Plex (richer codec / LAN-WAN / platform metadata) — analytics work without it as of v2.17.0 |
| **Jellyseerr/Overseerr** | Media request management |

You can connect multiple instances of any service.

### Does it replace Sonarr/Radarr?

No. Arr Dashboard is a **management layer** that sits on top of your existing *arr applications. It aggregates data from multiple instances into a single unified view and adds features like TRaSH Guides sync, library cleanup, and hunting. Your Sonarr, Radarr, and other *arr apps continue to run independently and handle all downloads, imports, and media management.

### Can I use it without Prowlarr?

Yes. Any combination of supported services works. You can connect just Sonarr and Radarr, or just Plex, or all 8 services. Features that depend on a specific service (like global search requiring Prowlarr, or Discover requiring a TMDB API key) simply won't appear if that service is not configured.

---

## Security and Data

### Is my data safe?

Yes. Arr Dashboard takes several measures to protect your data:

- **API keys** are encrypted at rest using AES-256-GCM (256-bit encryption)
- **Passwords** are hashed with Argon2id (memory-hard, GPU-resistant)
- **Sessions** use cryptographically random tokens stored as SHA-256 hashes
- **Secrets** are auto-generated on first run and persisted to `secrets.json`
- **OIDC client secrets** are encrypted at rest alongside API keys
- **Account lockout** activates after 5 failed login attempts

See the [Security Best Practices](Security-Best-Practices) page for hardening recommendations.

### What happens if I lose secrets.json?

The `secrets.json` file contains the encryption key used to encrypt all stored API keys and the session cookie secret. If this file is lost:

- All encrypted API keys become **unrecoverable** -- you will need to re-enter them for every connected service instance
- All active sessions are invalidated -- users must log in again
- A new encryption key and cookie secret are auto-generated on next startup

**Recommendation:** Back up `secrets.json` alongside your database backups. In Docker, it lives in the `/config/` volume.

---

## Multi-User

### Can multiple users use it?

Arr Dashboard is a **single-admin** application by design. There is one admin account that manages all connected services.

However, if you connect a Jellyseerr or Overseerr instance, the Requests page provides multi-user media request management. Users submit requests through Jellyseerr/Overseerr, and the admin can approve or deny them directly from the Arr Dashboard.

---

## Installation and Updates

### How do I update?

**Docker Compose:**
```bash
docker-compose pull
docker-compose up -d
```

**Docker CLI:**
```bash
docker pull khak1s/arr-dashboard:latest
docker stop arr-dashboard && docker rm arr-dashboard
docker run -d --name arr-dashboard [your options] khak1s/arr-dashboard:latest
```

Database schema updates are applied automatically on startup. No manual migration steps are needed.

### Does it work on ARM/Raspberry Pi?

Yes. The Docker image supports the `arm64` architecture and runs on Raspberry Pi 4/5 and other ARM-based devices. Use the same image tag (`khak1s/arr-dashboard:latest`) -- Docker automatically pulls the correct architecture.

### How much RAM does it need?

Typical memory usage is **300-500 MB** depending on:

- Number of connected service instances
- Size of your media libraries
- Whether Plex/Tautulli caching is active
- Database size

A Raspberry Pi 4 with 4 GB RAM can comfortably run Arr Dashboard alongside other services.

---

## Database

### Can I switch from SQLite to PostgreSQL?

Yes. Arr Dashboard supports SQLite (default), PostgreSQL, and MySQL.

1. Create a backup of your current database from **Settings > Backup**
2. Set the `DATABASE_URL` environment variable to your PostgreSQL connection string:
   ```
   DATABASE_URL=postgresql://user:password@host:5432/arr_dashboard
   ```
3. Restart the container -- the schema is applied automatically
4. Re-add your service instances (API keys need to be re-entered since they are tied to the encryption key)

**Important:** Back up your `secrets.json` before making database changes.

---

## Features

### What's incognito mode?

Incognito mode hides all sensitive information from the dashboard interface. When activated:

- Service names, URLs, and API keys are masked
- Media titles and file paths are obscured
- A "Linux ISO" theme is applied for visual distinction
- Statistics and counts remain visible but anonymized

This is useful for public demos, screenshots, or streaming where you do not want to expose your library or configuration details. Toggle it from the user menu in the navigation bar.

### How does TRaSH Guides sync work?

TRaSH Guides sync brings community-recommended quality profiles, custom formats, and naming schemes to your *arr instances:

1. **Fetch**: Arr Dashboard pulls the latest TRaSH Guides JSON data from GitHub and caches it locally
2. **Templates**: You create templates based on TRaSH recommendations, selecting which custom formats and score sets to include
3. **Preview**: Before deploying, you can preview exactly what changes will be made to each instance
4. **Deploy**: Templates are deployed to selected Sonarr/Radarr instances, with a backup created automatically before any changes

Sync can be triggered manually from the TRaSH Guides page. Templates can be updated independently as TRaSH publishes new recommendations.

### Can I use it behind a VPN?

Yes. Arr Dashboard works behind VPNs with no special configuration for most features. The one exception is **passkeys (WebAuthn)**, which require the browser's origin to match the configured `WEBAUTHN_ORIGIN` environment variable.

If using passkeys behind a VPN or with a custom domain:

```yaml
environment:
  - WEBAUTHN_RP_ID=arr.example.com
  - WEBAUTHN_ORIGIN=https://arr.example.com
```

Set `WEBAUTHN_RP_ID` to your domain (without protocol or port) and `WEBAUTHN_ORIGIN` to the full URL the browser uses to access the dashboard.

---

## Troubleshooting

### The dashboard shows no data

**Causes:**
- No service instances configured
- Service instances are unreachable
- API keys are incorrect

**Solutions:**
1. Go to **Settings > Services** and verify at least one instance is configured
2. Click **Test** on each instance to check connectivity
3. Verify the base URL and API key are correct
4. Ensure the *arr services are running and accessible from the Arr Dashboard container

### I get "Authentication required" errors

**Causes:**
- Session expired
- Database was reset or container recreated with a new volume
- `secrets.json` was regenerated

**Solutions:**
1. Log out and log back in
2. If the database was reset, run through the setup wizard again
3. Clear browser cookies for the dashboard URL if stale cookies persist
