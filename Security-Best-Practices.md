# Security Best Practices

Arr Dashboard is designed for self-hosted, single-admin deployments. This guide covers recommended security practices for protecting your instance and the services it connects to.

## Overview

Key security areas:

- Reverse proxy and HTTPS
- Docker hardening
- Network isolation
- Authentication configuration
- API key and secret protection
- Backup security
- Session management
- Rate limiting

---

## HTTPS with a Reverse Proxy

Arr Dashboard listens on HTTP by default. **Always use a reverse proxy with HTTPS** when exposing the dashboard beyond your local network.

### Nginx Example

```nginx
server {
    listen 443 ssl http2;
    server_name arr.example.com;

    ssl_certificate /etc/ssl/certs/arr.example.com.pem;
    ssl_certificate_key /etc/ssl/private/arr.example.com.key;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Caddy Example

```
arr.example.com {
    reverse_proxy localhost:3000
}
```

Caddy automatically provisions and renews TLS certificates via Let's Encrypt.

### Traefik Example (Docker Labels)

```yaml
labels:
  - "traefik.enable=true"
  - "traefik.http.routers.arr.rule=Host(`arr.example.com`)"
  - "traefik.http.routers.arr.tls.certresolver=letsencrypt"
  - "traefik.http.services.arr.loadbalancer.server.port=3000"
```

---

## Docker Security Hardening

### Drop Capabilities

Run with minimal Linux capabilities:

```yaml
services:
  arr-dashboard:
    image: khak1s/arr-dashboard:latest
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    cap_add:
      - CHOWN
      - SETUID
      - SETGID
```

### Read-Only Filesystem

Mount the root filesystem as read-only, allowing writes only to the config volume:

```yaml
services:
  arr-dashboard:
    read_only: true
    tmpfs:
      - /tmp
    volumes:
      - /path/to/config:/config
```

### Non-Root Application Process

Two modes are supported for running the application as a non-root user:

**PUID/PGID (default):** Container starts as root, sets up permissions, then drops privileges:
```yaml
environment:
  - PUID=1000
  - PGID=1000
```

**Rootless (`--user`):** Run the container directly as a non-root user — no root required:
```yaml
user: "1000:1000"
```
> Ensure `/config` is writable by the specified UID:GID. PUID/PGID env vars are ignored in rootless mode.

The rootless mode is recommended for Kubernetes (`securityContext.runAsUser`) and security-hardened deployments.

---

## Network Security

### Do Not Expose *arr Instances Directly

Your Sonarr, Radarr, Prowlarr, and other *arr instances should **not** be directly accessible from the internet. Arr Dashboard acts as the single access point.

### Use Internal Docker Networking

Place Arr Dashboard and your *arr instances on the same Docker network. Reference services by container name:

```yaml
services:
  arr-dashboard:
    networks:
      - arr-network
    environment:
      - # Base URLs use container names, not localhost

  sonarr:
    networks:
      - arr-network
    # No port mapping needed -- only arr-dashboard connects

networks:
  arr-network:
    driver: bridge
```

Configure service base URLs as `http://sonarr:8989` (container name) rather than `http://localhost:8989` or external IP addresses. This keeps *arr API traffic entirely within the Docker network.

---

## Authentication Best Practices

### Strong Passwords

Arr Dashboard enforces a strong password policy:

- Minimum 8 characters
- Must include uppercase, lowercase, number, and special character
- Maximum 128 characters
- Passwords hashed with Argon2id (memory-hard, GPU-resistant)

Account lockout activates after 5 failed login attempts with a 15-minute cooldown.

### Passkeys (WebAuthn)

For the strongest local authentication, register one or more passkeys:

- Hardware security keys (YubiKey, SoloKeys)
- Platform authenticators (Touch ID, Windows Hello, Android biometrics)
- Passkeys are phishing-resistant and do not transmit secrets

Register passkeys in **Settings > Auth** after setting up a password.

### OIDC Single Sign-On

For centralized authentication, configure OIDC with a provider like Authelia, Authentik, or Keycloak:

- Centralized user management and MFA policies
- Session lifecycle managed by the identity provider
- Client secret encrypted at rest in Arr Dashboard

When using passkeys, set `WEBAUTHN_RP_ID` and `WEBAUTHN_ORIGIN` environment variables to match your domain.

---

## API Key and Secret Protection

### Encrypted at Rest

All service API keys are encrypted using AES-256-GCM before being stored in the database. Encryption uses a randomly generated 256-bit key.

### secrets.json Preservation

The `secrets.json` file (stored in `/config/` in Docker) contains the encryption key and session cookie secret. **Protect this file carefully:**

- Back it up alongside your database
- Do not share it or commit it to version control
- If lost, all stored API keys become unrecoverable and must be re-entered

### Environment Variable Security

Avoid passing `ENCRYPTION_KEY` or `SESSION_COOKIE_SECRET` as plaintext environment variables in CI/CD logs or Docker Compose files committed to public repositories. Let Arr Dashboard auto-generate them on first run.

---

## Backup Security

### Encrypted Backups

Database backups contain encrypted API keys, but the encryption key itself is not included in the backup. Store backups and `secrets.json` separately for defense in depth.

### Off-Site Storage

Periodically download backups from **Settings > Backup** and store them in a separate location (cloud storage, different server, external drive) to protect against data loss.

### Backup Retention

Configure automatic backup retention in **Settings > Backup** to prevent unbounded disk usage. A retention count of 7 daily backups provides a week of recovery points.

---

## Session Management

### Session TTL

Configure the session lifetime with the `SESSION_TTL_HOURS` environment variable (default: 24 hours). Shorter values force more frequent re-authentication.

The "Remember Me" option on login extends sessions to 30 days for convenience on trusted devices.

### Revoking Sessions

Revoke sessions from **Settings > Auth > Active Sessions**:

- View all active sessions with creation time and last activity
- Revoke individual sessions to force re-login on specific devices
- Revoke all sessions (except current) after a security concern

Sessions are automatically invalidated when you change your password or modify authentication credentials.

---

## Incognito Mode

Incognito mode hides all sensitive data from the dashboard, making it safe for public demos, screenshots, or streaming:

- Service names, URLs, and API keys are masked
- Media titles and file paths are obscured
- Instance counts and statistics remain visible but anonymized
- Activates a "Linux ISO" theme for visual distinction

Toggle incognito mode from the user menu in the top navigation.

---

## Rate Limiting

Configure API rate limiting with the `API_RATE_LIMIT_MAX` environment variable to protect against brute-force attacks and excessive API usage.

```yaml
environment:
  - API_RATE_LIMIT_MAX=100  # Maximum requests per time window
```

The default rate limit is appropriate for normal single-user operation. Lower it if the instance is exposed to untrusted networks.

---

## Keeping Software Updated

### Update Process

```bash
# Docker Compose
docker-compose pull
docker-compose up -d

# Docker CLI
docker pull khak1s/arr-dashboard:latest
docker stop arr-dashboard
docker rm arr-dashboard
docker run -d --name arr-dashboard [your options] khak1s/arr-dashboard:latest
```

### Why Update

- Security patches for dependencies
- Bug fixes in authentication and encryption
- New features and performance improvements
- Database schema updates applied automatically on startup
