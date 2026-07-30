# Authentication Guide

Arr Dashboard supports three authentication methods:

| Method | Use Case | Requirements |
|--------|----------|--------------|
| **Password** | Simple setup, local network | None |
| **OIDC** | Enterprise SSO, Authelia/Authentik | OIDC provider |
| **Passkeys** | Passwordless, biometric | HTTPS + Password account |

## Password Authentication

Password authentication is the default method for new installations.

### Setup

1. Navigate to `http://your-server:3000/setup`
2. Select **Password** authentication
3. Create an admin account with username and password
4. Log in with your credentials

### Password Requirements

- Minimum 8 characters
- At least one uppercase letter
- At least one lowercase letter
- At least one number
- At least one special character

### Account Lockout

- After 5 failed login attempts, the account is locked for 15 minutes
- Successful login resets the failed attempt counter

---

## Passkey Authentication (WebAuthn)

Passkeys provide passwordless authentication using biometrics (Touch ID, Face ID, Windows Hello) or hardware security keys (YubiKey).

### Requirements

- Password account (passkeys are added to existing password accounts)
- HTTPS in production (localhost works over HTTP for development)
- Modern browser with WebAuthn support

### Adding a Passkey

1. Log in with your password
2. Go to **Settings → Account**
3. Scroll to **Passkeys** section
4. Click **Add Passkey**
5. Follow your device's prompts (fingerprint, face scan, or security key)
6. Give your passkey a name (e.g., "MacBook Touch ID", "YubiKey")

### Using Passkeys to Log In

1. On the login page, click **Sign in with passkey**
2. Select your passkey when prompted
3. Authenticate with your device

### Managing Passkeys

In **Settings → Account → Passkeys**, you can:

- View all registered passkeys
- See last used date
- Rename passkeys for identification
- Delete passkeys you no longer use

> **Note:** You cannot delete your last passkey if you don't have a password set.

### Environment Variables

For production deployment with passkeys:

```yaml
environment:
  - WEBAUTHN_RP_NAME=Arr Dashboard        # Display name shown to users
  - WEBAUTHN_RP_ID=arr.example.com        # Your domain (no protocol)
  - WEBAUTHN_ORIGIN=https://arr.example.com  # Full URL with protocol
```

| Variable | Default | Description |
|----------|---------|-------------|
| `WEBAUTHN_RP_NAME` | `Arr Dashboard` | Display name shown during registration |
| `WEBAUTHN_RP_ID` | `localhost` | Your domain without protocol |
| `WEBAUTHN_ORIGIN` | `http://localhost:3000` | Full origin URL with protocol |

**Important:**
- `WEBAUTHN_RP_ID` must match your domain exactly (no `https://`, no port)
- `WEBAUTHN_ORIGIN` must include the protocol and match where users access the dashboard

---

## OIDC Authentication

OIDC (OpenID Connect) allows users to authenticate using external identity providers like Authelia, Authentik, Keycloak, or Okta.

### How It Works

1. User clicks "Sign in with [Provider]" on login page
2. Dashboard redirects to OIDC provider for authentication
3. User authenticates with provider
4. Provider redirects back to dashboard
5. Dashboard signs in the explicitly linked account based on the provider's
   stable user ID

On a new installation configured with OIDC, the first successful OIDC login
creates the administrator. If a password administrator already exists, the
OIDC identity must be linked from that administrator's active session.
Matching usernames or email addresses are not used to link accounts.

### Configuring OIDC

OIDC is configured through the **web interface**, not environment variables.

#### During Initial Setup

1. Navigate to `/setup`
2. Select **OIDC** authentication
3. Fill in the configuration:
   - **Display Name**: How the provider appears on login page
   - **Client ID**: From your OIDC provider
   - **Client Secret**: From your OIDC provider
   - **Issuer URL**: Your provider's OIDC issuer URL
   - **Scopes**: Usually `openid,email,profile`

#### After Initial Setup

1. Log in with your existing account
2. Go to **Settings → Auth**
3. Select **Configure OIDC** and enter the provider details
4. Click **Create & Link Account**
5. Complete the provider login when redirected
6. Sign out and verify **Sign in with [Provider]** works before removing your
   password

If an existing provider shows **Not linked**, use **Link Account** to connect
it to the current administrator. **Test Account** verifies an identity that is
already linked; it does not create the link.

> **Note:** Only one OIDC provider can be configured at a time.

### Provider Examples

#### Authelia

Add Arr Dashboard as a client in your Authelia configuration:

```yaml
identity_providers:
  oidc:
    clients:
      - id: arr-dashboard
        description: Arr Dashboard
        secret: your-secure-client-secret
        public: false
        authorization_policy: two_factor
        redirect_uris:
          - https://arr-dashboard.example.com/auth/oidc/callback
        scopes:
          - openid
          - email
          - profile
        grant_types:
          - authorization_code
        response_types:
          - code
```

In Arr Dashboard:
- **Display Name**: Authelia
- **Client ID**: `arr-dashboard`
- **Client Secret**: `your-secure-client-secret`
- **Issuer URL**: `https://auth.example.com`

#### Authentik

1. Go to **Applications → Providers**
2. Create **OAuth2/OpenID Provider**:
   - **Name:** Arr Dashboard
   - **Client type:** Confidential
   - **Redirect URIs:** `https://arr-dashboard.example.com/auth/oidc/callback`
   - **Scopes:** openid, email, profile

3. Create Application linking to the provider

In Arr Dashboard:
- **Display Name**: Authentik
- **Client ID**: Your client ID
- **Client Secret**: Your client secret
- **Issuer URL**: `https://authentik.example.com/application/o/arr-dashboard/`

---

## Security Best Practices

### Use HTTPS in Production

Always use HTTPS for:
- OIDC callback URLs
- Passkey authentication (required by WebAuthn)
- Session cookie security

Use a reverse proxy (nginx, Caddy, Traefik) to handle TLS.

### Session Management

- Sessions are stored server-side with signed HTTP-only cookies
- Default session duration: 24 hours (30 days with "Remember me")
- All sessions invalidated when security-critical settings change

### Secrets Storage

- All secrets (API keys, OIDC client secrets) are encrypted at rest (AES-256-GCM)
- Encryption keys auto-generated on first run
- Stored in `/config/secrets.json`

### Incognito Mode

- Using incognito/private browsing mode can hide stored usernames from the login UI, which may be desirable on shared machines

---

## Troubleshooting

### Passkey Registration Fails

**Solutions:**
1. Ensure you're using HTTPS (or localhost for development)
2. Verify `WEBAUTHN_RP_ID` matches your domain exactly
3. Check browser console for WebAuthn errors
4. Try a different browser

### OIDC Login Redirects to Error

**Solutions:**
1. Verify callback URL matches exactly: `https://your-domain/auth/oidc/callback`
2. Check OIDC provider logs
3. Ensure scopes include `openid`, `email`, `profile`
4. Verify issuer URL supports OIDC discovery (`.well-known/openid-configuration`)

### "No OIDC providers configured"

**Solutions:**
1. Configure OIDC through Settings → Auth (not environment variables)
2. Restart the container after configuration
3. Check logs for configuration errors

### OIDC Provider Is Configured but Login Is Rejected

**Solutions:**
1. Sign in with the existing password administrator
2. Go to **Settings → Auth**
3. Under the OIDC provider, click **Link Account**
4. Complete the provider login, then sign out and test the OIDC login button

### Passkeys Not Available

**Cause:** Passkeys are only available for password-authenticated accounts.

If using OIDC, passkeys are managed by your identity provider.
