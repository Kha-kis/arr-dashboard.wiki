# Troubleshooting Guide

Common issues and solutions for Arr Dashboard.

## Quick Diagnostics

### Check Container Logs

```bash
docker logs arr-dashboard
```

### Check Container Status

```bash
docker ps -a | grep arr-dashboard
```

### Check Health

```bash
docker inspect arr-dashboard | grep -A 5 Health
```

### Access Container Shell

```bash
docker exec -it arr-dashboard sh
```

---

## Installation Issues

### Container Won't Start

**Symptoms:** Container exits immediately or keeps restarting

**Check logs:**
```bash
docker logs arr-dashboard
```

**Common causes:**

| Cause | Solution |
|-------|----------|
| Port 3000 in use | Change port mapping: `-p 8080:3000` |
| Volume permissions | Check PUID/PGID match directory owner |
| Database locked | Ensure only one instance is running |
| Missing volume | Verify `/config` mount path exists |

### Database Migration Errors

**Symptoms:** Errors mentioning Prisma, migrations, or schema

**Solutions:**
1. Ensure you're using the latest image: `docker pull khak1s/arr-dashboard:latest`
2. Check volume permissions
3. If upgrading from v2.4.x, see migration notes in [[Quick Start]]

### Permission Denied Errors

**Symptoms:** `EACCES: permission denied` in logs

**Solutions:**
1. Verify PUID/PGID:
   ```bash
   # Find your user/group IDs
   id -u  # PUID
   id -g  # PGID
   ```
2. Ensure config directory is writable
3. For Unraid: Use `PUID=99`, `PGID=100`
4. If using `--user` (rootless mode): Ensure `/config` is owned by the specified UID:GID (e.g., `chown 1000:1000 /path/to/config`)

---

## Connection Issues

### Can't Connect to Sonarr/Radarr/Prowlarr

**Symptoms:** "Connection refused" or "Failed to connect"

**Troubleshooting steps:**

1. **Verify URL format:**
   - Correct: `http://192.168.1.100:8989`
   - Correct: `http://sonarr:8989` (if same Docker network)
   - Wrong: `https://` (unless you have SSL configured)
   - Wrong: Missing port number

2. **Test from container:**
   ```bash
   docker exec arr-dashboard wget -qO- http://sonarr:8989/api/v3/system/status
   ```

3. **Check network:**
   - Same Docker network? Use container names
   - Different network/server? Use IP addresses
   - Behind reverse proxy? Use proxy URL

4. **Verify API key:**
   - Found in *arr app: Settings → General → API Key
   - Must be exact match (no extra spaces)

### "401 Unauthorized" from *arr Instance

**Causes:**
- Invalid API key
- API key has been regenerated
- Reverse proxy stripping authentication

**Solutions:**
1. Regenerate and re-enter API key
2. Check reverse proxy configuration
3. Verify no authentication middleware is blocking

### "Connection Timeout"

**Causes:**
- Wrong IP/hostname
- Firewall blocking connection
- Instance not running

**Solutions:**
1. Verify instance is accessible from host machine first
2. Check firewall rules
3. Try using IP address instead of hostname

---

## Authentication Issues

### Can't Log In

**Symptoms:** Login fails with correct credentials

**Solutions:**
1. **Account locked?** Wait 15 minutes after 5 failed attempts
2. **Reset password:** Follow the [offline password recovery guide](https://github.com/Kha-kis/arr-dashboard#offline-password-recovery). Stop every API/container using the database, then run the installed `reset-admin-password` command from the same image and service configuration in an interactive one-off container. Do not run recovery through `docker exec` against the live API. After confirmed success, restart the normal service and sign in. If the outcome is unconfirmed, check normal sign-in before deciding whether to retry.
3. **Check logs** for specific error messages

### Session Keeps Expiring

**Causes:**
- `SESSION_TTL_HOURS` set too low
- Cookie issues
- Multiple instances with different secrets

**Solutions:**
1. Increase `SESSION_TTL_HOURS` (default: 24)
2. Ensure only one instance is running
3. Check for cookie-clearing browser extensions

### Passkeys Not Working

**Symptoms:** "Registration failed" or passkey not recognized

**Solutions:**
1. **HTTPS required** in production
2. **Check WEBAUTHN variables:**
   - `WEBAUTHN_RP_ID` must match your domain exactly
   - `WEBAUTHN_ORIGIN` must include protocol
3. **Try different browser** - all modern browsers support WebAuthn
4. **Check browser console** for specific errors

### OIDC Login Fails

**Symptoms:** Redirects to error or "Invalid state"

**Solutions:**
1. **Verify callback URL:** Must be exactly `https://your-domain/auth/oidc/callback`
2. **Check provider logs** for authentication errors
3. **Verify scopes:** Must include `openid`, `email`, `profile`
4. **Test OIDC discovery:** `https://provider/.well-known/openid-configuration`

---

## Feature Issues

### Dashboard Shows No Data

**Causes:**
- No services configured
- Services not connected
- Instances have no data

**Solutions:**
1. Go to Settings → Services and verify connections
2. Test each service connection
3. Ensure *arr instances have queue items/history

### Discover Page Not Working

**Symptoms:** Empty or shows error

**Cause:** TMDB API key not configured

**Solution:**
1. Get free API key from [TMDB](https://www.themoviedb.org/settings/api)
2. Add in Settings → Account → TMDB API Key

### TRaSH Guides Not Loading

**Symptoms:** "Failed to fetch" or empty data

**Causes:**
- GitHub rate limiting
- Network issues

**Solutions:**
1. Wait for rate limit reset (1 hour)
2. Set `GITHUB_TOKEN` for higher limits
3. Check network connectivity

### Hunting Not Running

**Symptoms:** No hunt activity in logs

**Solutions:**
1. Verify hunting is enabled for the instance
2. Check schedule is not disabled
3. Verify instance connection is working
4. Check for filter settings excluding all content

---

## Plex/Tautulli Issues

### Plex Not Showing Data

**Symptoms:** Now Playing, On Deck, or Recently Added widgets are empty or show errors

**Causes:**
- Plex service not added or connection failed
- Plex token is invalid or expired
- Plex server is unreachable from the container
- Cache has not been populated yet

**Solutions:**
1. Go to **Settings → Services** and verify your Plex instance shows "Connected"
2. Test the connection using the test button
3. Verify the Plex URL is reachable from within the container:
   ```bash
   docker exec arr-dashboard wget -qO- http://plex:32400/identity
   ```
4. Check that your Plex token is valid (regenerate if needed)
5. Wait a few minutes for the initial cache to populate after adding Plex

### Tautulli Watch History Missing

**Symptoms:** Watch history tab is empty or shows incomplete data

**Causes:**
- Tautulli service not configured
- Tautulli API key is incorrect
- Tautulli is not connected to Plex
- Cache refresh has not completed

**Solutions:**
1. Verify Tautulli is added under **Settings → Services** and connection is healthy
2. Confirm Tautulli itself is connected to your Plex server (check Tautulli settings)
3. Check the Tautulli API key matches what's shown in Tautulli → Settings → Web Interface
4. Check container logs for Tautulli-related errors:
   ```bash
   docker logs arr-dashboard 2>&1 | grep -i tautulli
   ```

### Now Playing Not Updating

**Symptoms:** Now Playing widget shows stale sessions or doesn't refresh

**Causes:**
- Plex session data is cached
- Network latency to Plex server

**Solutions:**
1. Refresh the page manually
2. Verify Plex is responding to session queries
3. Check container logs for connection errors

---

## Notification Issues

### Notifications Not Sending

**Symptoms:** Events occur but no notifications are received

**Causes:**
- Notification channel not configured or disabled
- No event subscriptions set up
- Channel credentials are incorrect
- External service is unreachable

**Solutions:**
1. Go to **Settings → Notifications** and verify your channel is enabled
2. Check that you have **subscriptions** linking events to channels
3. Use the **Test** button on the channel to verify delivery
4. Check container logs for delivery errors:
   ```bash
   docker logs arr-dashboard 2>&1 | grep -i notification
   ```

### Discord/Slack Webhook Failing

**Symptoms:** Test sends fail or return errors

**Causes:**
- Webhook URL is invalid or deleted
- Webhook channel was removed in Discord/Slack
- Rate limiting by the external service

**Solutions:**
1. Verify the webhook URL is still valid in Discord/Slack settings
2. Create a new webhook if the old one was deleted
3. Check for rate limit messages in logs

### Email Notifications Not Arriving

**Symptoms:** Test email fails or emails go to spam

**Causes:**
- SMTP settings are incorrect (host, port, credentials)
- TLS/SSL configuration mismatch
- Email going to spam folder

**Solutions:**
1. Verify SMTP host, port, username, and password
2. Try port 587 with STARTTLS or port 465 with SSL
3. Check spam/junk folder
4. Verify the "from" address is valid for your SMTP provider

---

## Library Cleanup Issues

### Library Cleanup Not Running

**Symptoms:** Cleanup evaluation produces no results or doesn't start

**Causes:**
- No cleanup rules configured for the instance
- Rules are too restrictive (no items match)
- Instance connection is down

**Solutions:**
1. Go to **Library Cleanup** and verify rules are configured for your instance
2. Try broadening rule criteria to confirm the system is working
3. Verify the instance connection is healthy under **Settings → Services**
4. Check container logs for cleanup-related errors

### Cleanup Approvals Not Appearing

**Symptoms:** Evaluation runs but nothing appears in the approval queue

**Causes:**
- No items matched the configured rules
- Rules have conflicting criteria

**Solutions:**
1. Review your rule definitions — ensure size/quality/age thresholds are reasonable
2. Run an evaluation and check the log for how many items were scanned vs. matched
3. Try creating a simple rule with broad criteria to test

---

## Queue Cleaner Issues

### Queue Cleaner Shows No Items

**Symptoms:** Queue Cleaner page is empty even though downloads are stuck

**Causes:**
- No Sonarr/Radarr instances configured
- Queue items don't have issues (only problem items are shown)
- Instance connection is down

**Solutions:**
1. Verify *arr instances are connected under **Settings → Services**
2. Check your *arr instance queue directly — Queue Cleaner only shows items with warnings or errors
3. Refresh the page or check container logs for fetch errors

---

## Seerr Issues

### Requests Not Showing

**Symptoms:** Requests page is empty or shows connection error

**Causes:**
- Seerr service not added
- API key is incorrect
- Service is unreachable from the container

**Solutions:**
1. Go to **Settings → Services** and add a Seerr service if not already configured
2. Verify the URL and API key are correct
3. Test the connection from the container:
   ```bash
   docker exec arr-dashboard wget -qO- http://jellyseerr:5055/api/v1/status
   ```
4. Check container logs for Seerr-related errors

### Request Actions Not Working

**Symptoms:** Approve/deny buttons fail or show errors

**Causes:**
- API key lacks admin permissions
- Seerr has been restarted with different settings
- Network timeout

**Solutions:**
1. Ensure you're using an admin-level API key from Seerr
2. Test the connection and re-enter the API key if needed
3. Check container logs for specific error messages

---

## Database Issues

### Docker SQLite startup after a restart or upgrade

v2.25.0 can refuse startup after a writable-layer remount or interrupted initial enrollment. v2.25.1 and later require an explicit persistent directory mount. Pause automatic updates and pin the current image if you follow a floating tag such as `latest`, `2`, or `2.25`.

Keep the original container, database, configuration, secrets, and coordination files. A verified encrypted backup can be restored into a separately initialized persistent installation. If the original cannot start and you have no applicable backup, preserve it for recovery review. Avoid deleting coordination files or copying a bound database to a new mount as a repair. The Unraid FUSE user-share layer is outside the supported Docker SQLite storage set. On v2.25.1, a reported `database-file` failure with `sqlite-mount-required` disappeared using the same image on the reporter's direct pool path. Other NAS startup reports remain separate. [Unraid storage guidance](Unraid-Deployment) · [Reporter evidence](https://github.com/Kha-kis/arr-dashboard/issues/913#issuecomment-7165409411)

[Read the startup advisory](https://github.com/Kha-kis/arr-dashboard/releases/tag/v2.25.0#sqlite-startup-advisory) · [Docker SQLite storage and migration guide](https://github.com/Kha-kis/arr-dashboard/blob/main/docs/SQLITE-STORAGE.md)

### Native inventory staging growth

v2.25.2 retires conclusively abandoned staging in bounded batches and backs off repeated inventory changes. Removed staging pages become reusable inside SQLite. The database file may stay the same size. If you are still affected on v2.25.1, disabling the affected Plex connection pauses new inventory work and other features that use that connection.

### Storage and startup in v2.25.4

v2.25.4 preserves SQLite storage bindings across qualifying ZFS remounts and corrects PostgreSQL 18 and 19 startup validation. On SQLite, continue to use the existing verified persistent directory and keep the pre-upgrade backup. If an installation already refuses to start, keep the original container and data available and follow the storage recovery guidance above.

### Diagnostics in v2.25.3

v2.25.3 adds safe classifications for SQLite admission and storage-binding errors and Jellyfin guarded finalizer refusals. A storage mismatch classification does not establish continuity. Preserve the existing mount and backups. For Plex, a fresh partial cache can display positive observations while cleanup still requires complete watch coverage.

### Docker listens on a different port

v2.25.2 makes explicit `PORT`, `API_PORT`, and `HOST` take precedence over saved listener settings. If no override is set, saved settings still apply. Check the Web, API, and listener source in the startup log after a full container restart.

### "Database Locked"

**Cause:** Multiple processes accessing SQLite

**Solutions:**
1. Ensure only one container instance
2. Stop any manual database tools
3. Restart the container

### "Database Migration Failed"

1. Preserve the original container and appdata. Verify your backup before changing images.
2. Check disk space and, for Docker SQLite, verify the database's persistent directory mount.
3. Save the first named startup phase and safe error code from the logs.
4. If rollback is necessary, use the previous image with a compatible pre-upgrade backup.

### Switching to PostgreSQL

**Symptoms:** Errors when changing DATABASE_URL

**Solutions:**
1. Create backup first
2. Stop container
3. Update DATABASE_URL to PostgreSQL connection string
4. Start container (migrations run automatically)
5. Restore from backup if needed

---

## Backup Issues

### "Backup Password Required"

**Note:** As of v2.6.3, password is auto-generated if not set.

If you see this error on older versions:
- Set `BACKUP_PASSWORD` environment variable

### "Failed to Decrypt Backup"

**Cause:** Wrong password or corrupted file

**Solutions:**
1. Verify `BACKUP_PASSWORD` matches backup creation
2. If using auto-generated password, need original `secrets.json`
3. Re-download backup file if corrupted

### Restore Fails

**Solutions:**
1. Verify backup file is complete
2. Check `BACKUP_PASSWORD` is correct
3. Ensure sufficient disk space
4. Check logs for specific errors

---

## Performance Issues

### Slow Response Times

**Solutions:**
1. **Use SSD** for config/database storage
2. **Consider PostgreSQL** for large libraries (10k+ items)
3. **Reduce concurrent requests** if many services
4. **Check *arr instance performance** - dashboard speed depends on them

### High Memory Usage

**Normal:** 200-300MB RAM

**If higher:**
1. Check for memory leaks in logs
2. Restart container
3. Report issue if persistent

### Container Restarts Frequently

**Check logs:**
```bash
docker logs --tail 100 arr-dashboard
```

**Common causes:**
- Out of memory
- Database corruption
- Network timeouts

---

## Update Issues

### Upgrade Broke Something

**Solutions:**
1. Check release notes for breaking changes
2. Pull specific working version:
   ```bash
   docker pull khak1s/arr-dashboard:2.9.3
   ```
3. Restore from backup if needed

### v2.4.x to v2.5.0+ Migration

**Breaking change:** Volume path changed from `/app/data` to `/config`

**Migration:**
1. Stop container
2. Update volume mount: `./config:/config` (not `/app/data`)
3. Rename data directory if needed: `mv ./data ./config`
4. Start container

---

## Getting Help

### Before Reporting an Issue

1. Check this troubleshooting guide
2. Search [existing issues](https://github.com/Kha-kis/arr-dashboard/issues)
3. Gather information:
   - Container logs
   - Version number
   - Steps to reproduce
   - Error messages

### Reporting an Issue

Open an issue on GitHub with:

- **Version:** (e.g., 2.25.4)
- **Deployment:** Docker/Unraid/etc.
- **Description:** What happened
- **Expected:** What should happen
- **Steps:** How to reproduce
- **Logs:** Relevant error messages

```bash
# Get version
docker exec arr-dashboard cat /app/api/version.json

# Get logs
docker logs arr-dashboard 2>&1 | tail -100
```

### Security Issues

For security vulnerabilities, please email directly rather than opening a public issue.
