# Backup and Restore Guide

Arr Dashboard includes a built-in encrypted backup system for easy migration and disaster recovery.

## Features

- **AES-256-GCM Encryption** - Industry-standard encryption
- **PBKDF2 Key Derivation** - 600,000 iterations for brute-force protection
- **Complete Backup** - Database, encryption keys, and secrets
- **Automated Scheduling** - Hourly, daily, or weekly backups
- **Retention Policy** - Automatic cleanup of old backups
- **TRaSH Data Option** - Optionally include TRaSH Guides configurations

---

## What's Included in Backups

### Always Included

- User accounts (hashed passwords, TMDB API keys)
- Service instances (Sonarr/Radarr/Prowlarr/Lidarr/Readarr/Plex/Tautulli/Seerr configurations)
- Service tags
- OIDC provider configuration
- WebAuthn passkey credentials
- Hunting configurations and search history (`HuntConfig`, `HuntLog`, `HuntSearchHistory`)
- Library cleanup data (`LibraryCleanupConfig`, `LibraryCleanupRule`, `LibraryCleanupApproval`, `LibraryCleanupLog`)
- Notification settings (`NotificationChannel`, `NotificationSubscription`, `NotificationLog`, `NotificationRule`, `NotificationAggregationConfig`, `VapidKeys`)
- Naming scheme configurations (`NamingConfig`, `NamingDeployHistory`)
- Seerr action log (`SeerrActionLog`)
- Backup settings
- System settings
- Encryption keys and session secrets

### Optional (TRaSH Data)

Enable "Include TRaSH Data" in backup settings to include:

- TRaSH templates
- TRaSH sync history
- TRaSH pre-sync snapshots
- TRaSH cache

> **Note:** TRaSH data can be large. If excluded, TRaSH data will be re-synced from GitHub after restore.

### Cache Data (Not Included)

The following cache data is not included in backups as it is automatically rebuilt:

- Plex library and episode cache (`PlexCache`, `PlexEpisodeCache`)
- Tautulli watch history cache (`TautulliCache`)
- Cache refresh status (`CacheRefreshStatus`)
- Session snapshots for now-playing (`SessionSnapshot`)

These caches are automatically repopulated from your Plex and Tautulli instances after a restore.

---

## Backup Password

### How It Works

Starting with v2.6.3, the backup password is **optional**:

1. **Auto-generated** (default): A secure password is generated on first startup and stored in `/config/secrets.json`
2. **Environment variable**: Set `BACKUP_PASSWORD` for easier migration

### Recommended: Set BACKUP_PASSWORD

For easier migration between servers:

```yaml
environment:
  - BACKUP_PASSWORD=your-very-strong-password-here
```

This allows you to restore backups on any server without needing the original `secrets.json`.

### Password Requirements

- Use at least 16 characters
- Mix uppercase, lowercase, numbers, and symbols
- Store securely - you need this to restore backups on different servers

> **Warning:** If using auto-generated password and you lose `secrets.json`, you cannot restore those backups.

---

## Creating Backups

### Via Web UI

1. Go to **Settings → Backup**
2. Click **Create Backup**
3. Backup is created and stored on the server

### Via API

```bash
curl -X POST http://localhost:3000/api/backup/create \
  -H "Content-Type: application/json" \
  -H "Cookie: arr_session=your-session-cookie"
```

### Backup Storage

Backups are stored in `/config/backups/`:

```
/config/backups/
├── manual/       # Manually created backups
├── scheduled/    # Automated backups
└── update/       # Pre-update backups
```

**Filename format:** `arr-dashboard-backup-2025-12-18T12-30-00-000Z.json`

---

## Restoring from Backup

### Via Web UI

**From Server-Stored Backup:**
1. Go to **Settings → Backup**
2. Find the backup in the list
3. Click **Restore**
4. Confirm the operation

**From Uploaded File:**
1. Go to **Settings → Backup**
2. Click **Upload Backup**
3. Select your `.json` backup file
4. Confirm the operation

### After Restore

- **Docker:** Application automatically restarts
- **Development:** Manually restart the server
- Your session will be invalidated - log in with restored credentials
- Plex/Tautulli caches will rebuild automatically on next refresh

> **Warning:** Restore completely overwrites your current database. Create a backup first if needed.

---

## Automated Backups

### Configuration

Configure in **Settings → Backup**:

| Setting | Options | Description |
|---------|---------|-------------|
| **Enabled** | On/Off | Enable scheduled backups |
| **Interval Type** | Hourly, Daily, Weekly | Backup frequency |
| **Interval Value** | 1-N | Multiplier (e.g., every 2 days) |
| **Retention Count** | 1-N | Number of backups to keep |
| **Include TRaSH Data** | On/Off | Include TRaSH configurations |

### Recommended Settings

| Use Case | Interval | Retention |
|----------|----------|-----------|
| Home use | Daily | 7 |
| Active changes | Hourly, 6 hours | 10 |
| Critical data | Daily | 30 |
| Limited storage | Weekly | 3 |

---

## Migration Workflow

### Moving to a New Server

**On the old server:**
1. Create a manual backup in Settings → Backup
2. Download the backup file (click the download icon)
3. Note your `BACKUP_PASSWORD` (or copy `secrets.json`)

**On the new server:**
1. Deploy Arr Dashboard with the same `BACKUP_PASSWORD`
2. Complete initial setup (create temporary account)
3. Go to Settings → Backup → Upload Backup
4. Select and restore the backup file
5. Log in with your original credentials

**Verify:**
- Check service connections
- Verify TMDB API key
- Test authentication methods
- Check TRaSH templates (if included)
- Verify notification channels are working
- Confirm library cleanup rules restored correctly

---

## Encryption Details

### Algorithm

**Encryption:** AES-256-GCM
- 256-bit key
- Galois/Counter Mode for authenticated encryption
- 12-byte IV (NIST recommended)

**Key Derivation:** PBKDF2-SHA256
- 600,000 iterations (OWASP recommendation)
- 32-byte random salt per backup
- 32-byte derived key

### Backup File Format

```json
{
  "version": "1.0",
  "kdfParams": {
    "algorithm": "pbkdf2",
    "hash": "sha256",
    "iterations": 600000,
    "saltLength": 32
  },
  "salt": "base64-encoded-salt",
  "iv": "base64-encoded-iv",
  "tag": "base64-encoded-auth-tag",
  "cipherText": "base64-encoded-encrypted-data"
}
```

---

## Security Considerations

### What's Protected

- All database data (double-encrypted: once in DB, once in backup)
- Service API keys
- User passwords (hashed)
- OIDC client secrets
- Encryption keys
- Session secrets

### Best Practices

1. **Use a strong backup password** - At least 16 characters
2. **Store backups securely** - Treat them as sensitive data
3. **Test restores periodically** - Verify backups work
4. **Keep backup password safe** - You need it for restores
5. **Don't share backup files** - They contain sensitive data

---

## Troubleshooting

### "Failed to decrypt backup: invalid password"

**Causes:**
- Wrong `BACKUP_PASSWORD` configured
- Backup created with different password
- Corrupted backup file

**Solutions:**
- Ensure `BACKUP_PASSWORD` matches what was used during backup creation
- If using auto-generated password, you need the original `secrets.json`

### "Unsupported backup version"

**Cause:** Backup from incompatible version

**Solution:** Update Arr Dashboard to latest version

### "Failed to create backup"

**Causes:**
- Disk space full
- Permission errors
- Database connection issues

**Solutions:**
```bash
# Check disk space
df -h

# Check permissions
docker exec arr-dashboard ls -la /config/

# Check logs
docker logs arr-dashboard
```

### Application not restarting after restore

**Cause:** Container missing restart policy

**Solution:**
```yaml
services:
  arr-dashboard:
    restart: unless-stopped
```

---

## API Reference

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/backup` | GET | List all backups |
| `/api/backup/create` | POST | Create new backup |
| `/api/backup/restore` | POST | Restore from uploaded file |
| `/api/backup/restore-from-file` | POST | Restore from server file |
| `/api/backup/:id/download` | GET | Download backup file |
| `/api/backup/:id` | DELETE | Delete backup |
| `/api/backup/settings` | GET | Get backup settings |
| `/api/backup/settings` | PUT | Update backup settings |

### Rate Limits

- Create: 3 per 5 minutes
- Restore: 2 per 5 minutes
- Delete: 5 per 5 minutes
