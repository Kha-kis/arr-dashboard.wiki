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
2. **Reset password:** Use the reset script:
   ```bash
   docker exec arr-dashboard pnpm run reset-admin-password
   ```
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

## Database Issues

### "Database Locked"

**Cause:** Multiple processes accessing SQLite

**Solutions:**
1. Ensure only one container instance
2. Stop any manual database tools
3. Restart the container

### "Database Migration Failed"

**Solutions:**
1. Pull latest image
2. Check disk space
3. Backup and restore if needed
4. Check logs for specific migration errors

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
   docker pull khak1s/arr-dashboard:2.6.4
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

- **Version:** (e.g., 2.6.5)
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
