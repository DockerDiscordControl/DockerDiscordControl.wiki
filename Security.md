# Security

DDC is designed with security in mind, controlling access to critical Docker infrastructure.

## Web Dashboard Security

### Authentication
*   **HTTP Basic Auth**: The Web UI is protected by Flask-HTTPAuth (`HTTPBasicAuth`). The browser presents a standard HTTP Basic Authentication dialog.
*   **Single Admin User**: DDC supports a single admin user. The username is configurable (default: `admin`), stored as `web_ui_user` in `config.json`.
*   **Password Hashing**: Passwords are hashed using Werkzeug's `generate_password_hash` with PBKDF2-SHA256 and **600,000 iterations** (`pbkdf2:sha256:600000`). Hashes are stored in `web_ui_password_hash` in `config.json`.
*   **First-Time Setup**: New installations allow temporary credentials (`admin`/`setup`) to access the setup page at `/setup`. These temporary credentials only work when no password hash has been configured yet. Once a password is set through the setup page, the temporary credentials are permanently disabled.
*   **Environment Variable**: The admin password can be pre-set via the `DDC_ADMIN_PASSWORD` environment variable, which is applied on first start.
*   **Session Management**:
    *   Sessions last **7 days** (`PERMANENT_SESSION_LIFETIME`)
    *   Sessions are marked permanent and refreshed on each request (`SESSION_REFRESH_EACH_REQUEST: True`)
    *   Session cookies are HttpOnly (`SESSION_COOKIE_HTTPONLY: True`)
    *   Session cookies default to non-secure (`SESSION_COOKIE_SECURE: False`), but are automatically upgraded to Secure when HTTPS is detected (`request.is_secure`)
    *   SameSite policy is set to `Lax` (`SESSION_COOKIE_SAMESITE: "Lax"`)
*   **Secret Key**: Flask's `SECRET_KEY` is resolved from the `FLASK_SECRET_KEY` environment variable. If not set, a random 64-character hex key is generated at startup via `secrets.token_hex(32)`.

### Rate Limiting
*   **Custom Rate Limiter**: A simple IP-based rate limiter (`SimpleRateLimiter` in `app/auth.py`) protects against brute-force attacks. This is a custom implementation, not flask-limiter.
*   **Limits**: **100 authentication requests per minute** per IP address
*   **Scope**: Only requests containing an `Authorization` header are rate-limited. The setup page (`/setup`) is excluded.
*   **Exclusions**: Static resources (`/static/`), health checks (`/health`), and donation status endpoints (`/api/donation/status`) are excluded from rate limiting.
*   **Response**: Returns HTTP 429 with `"Too many login attempts. Please try again later."`
*   **Implementation**: Thread-safe with automatic cleanup of old entries. Old timestamps are pruned on each check.

### Security Headers
DDC sets security headers on all responses via an `after_request` handler in `app/web/security.py`:
*   **Content-Security-Policy**:
    *   `default-src 'self'` - Only load resources from same origin
    *   `script-src 'self' 'unsafe-inline'` - Allow inline scripts (required for UI)
    *   `style-src 'self' 'unsafe-inline'` - Allow inline styles
    *   `font-src 'self'` - Only load fonts from same origin
    *   `img-src 'self' data: blob: https://cdn.buymeacoffee.com https://*.paypal.com` - Allow images from trusted sources
    *   `object-src 'none'` - Block plugins and embedded objects
    *   `base-uri 'self'` - Restrict base URL
    *   `form-action 'self'` - Forms can only submit to same origin
    *   `frame-ancestors 'none'` - Prevent clickjacking
*   **X-Content-Type-Options**: `nosniff`
*   **X-Frame-Options**: `SAMEORIGIN`
*   **Referrer-Policy**: `strict-origin-when-cross-origin`

### Reverse Proxy Support
DDC applies Werkzeug's `ProxyFix` middleware (`app/web/extensions.py`) with `x_for=1, x_proto=1, x_host=1, x_port=1`, allowing it to correctly detect client IPs and HTTPS when deployed behind a reverse proxy.

### Token Encryption
*   **Bot Token Protection**: The Discord bot token is encrypted at rest using Fernet symmetric encryption (from the `cryptography` library).
*   **Key Derivation**: Uses PBKDF2-HMAC-SHA256 with **600,000 iterations** to derive the encryption key from the admin password hash.
*   **Salt**: A fixed application-level salt (`ddc-salt-for-token-encryption-key-v1`) is used for key derivation.
*   **Storage**: The encrypted token is stored in `config.json`. Decrypted tokens are cached in memory to avoid repeated decryption.
*   **Automatic Detection**: The system auto-detects whether a stored token is encrypted or plaintext (Discord tokens have a recognizable format).

## Discord Security

### Bot Permissions
The bot requires specific Discord permissions to function:
*   **Read/Send Messages**: To post status updates and respond to commands
*   **Embed Links**: For rich status displays with embeds
*   **Use External Emojis**: For custom UI elements (optional)
*   **Manage Messages**: To clean up old status messages (optional but recommended)
*   **Use Slash Commands**: Required for slash command registration

### Gateway Intents
DDC uses `py-cord` and configures the following intents in `app/bot/factory.py`:
*   **Members Intent**: Enabled (`intents.members = True`) - required for member-related features
*   **Message Content Intent**: Enabled (`intents.message_content = True`)
*   **Presences Intent**: Disabled (`intents.presences = False`)
*   **Typing Intent**: Disabled (`intents.typing = False`)
*   All other default intents are enabled via `discord.Intents.default()`

Both **Members** and **Message Content** are privileged intents and must be enabled in the Discord Developer Portal.

### Discord Admin Users
*   **Admin System**: DDC has a Discord admin user system managed by `services/admin/admin_service.py`.
*   **Storage**: Admin user IDs (Discord user IDs) are stored in `config/admins.json` under the `discord_admin_users` key, along with optional `admin_notes`.
*   **Caching**: Admin user lists are cached in memory with automatic refresh.
*   **Management**: Admin users can be managed through the Web UI (`/api/admin-users` endpoint).

### Channel Permissions
*   **Channel-Based Permissions**: DDC implements a per-channel permission system stored in `channels_config.json` under `channel_permissions`.
*   **Permission Types**: `serverstatus`, `command`, `control`, `schedule`
*   **Default Permissions**: Configurable default permissions apply to channels without explicit configuration.

### Spam Protection (Discord)
DDC includes a per-user cooldown system for Discord interactions (`services/infrastructure/spam_protection_service.py`):
*   **Per-Command Cooldowns**: Each slash command has a configurable cooldown (e.g., `control`: 5s, `serverstatus`: 30s, `restart`: 15s)
*   **Per-Button Cooldowns**: UI button interactions have separate cooldowns (e.g., `start`: 10s, `stop`: 10s, `restart`: 20s)
*   **Global Rate Limits**: Configurable maximum commands per minute (default: 20) and buttons per minute (default: 35)
*   **Configuration**: Stored in `channels_config.json` under the `spam_protection` key; configurable via Web UI
*   **Auto-Cleanup**: Cooldown entries older than 5 minutes are automatically purged

## Docker Security

### Socket Access
DDC requires access to the Docker socket (`/var/run/docker.sock`) to control containers.

*   **Read-Only Mount**: The default `docker-compose.yml` mounts the socket as **read-only** (`:ro`). DDC uses the Docker Python SDK (`docker-py`) to communicate with the daemon, not the Docker CLI.
*   **No Privileged Mode**: The container does not require `--privileged`.
*   **`no-new-privileges`**: The default `docker-compose.yml` sets `security_opt: no-new-privileges:true` to prevent privilege escalation within the container.

**Security Implications:**
*   Even with a read-only bind mount, the Docker socket itself grants control over the Docker daemon (the `:ro` flag restricts the mount point, but the socket API still allows container operations).
*   A compromised DDC container could potentially control other containers.

**Mitigation Strategies:**
1.  **Socket Proxy**: Consider using a Docker socket proxy (like `tecnativa/docker-socket-proxy`) to restrict which API calls DDC can make.
2.  **Network Isolation**: Run DDC in an isolated Docker network.
3.  **Reverse Proxy with HTTPS**: Never expose port 9374 directly to the internet. Use a reverse proxy with TLS termination.
4.  **IP Whitelisting / VPN**: Restrict access to trusted networks.

### Non-Root Container
*   **Dedicated User**: The Dockerfile creates a `ddc` user (UID 1000, GID 1000) and a `docker` group. Application files are owned by `ddc:ddc`.
*   **Privilege Drop**: The container starts as root only to fix volume permissions (chown for NAS/Unraid compatibility). The entrypoint (`scripts/entrypoint.sh`) then drops privileges to the `ddc` user via `su-exec` before starting the application.
*   **Configurable UID/GID**: The `PUID` and `PGID` environment variables allow matching the container user to the host volume owner (defaults: 1000/1000). Common NAS values: Unraid 99:100, Synology 1026:100, TrueNAS 568:568.
*   **Validation**: The entrypoint validates PUID/PGID values (range 1-65534), warns if root (UID 0) is requested, and sanitizes inputs (whitespace, leading zeros).
*   **Login Shell**: The `ddc` user is created with `/sbin/nologin` as its shell.

### Resource Limits
The default `docker-compose.yml` configures resource constraints:
*   CPU: limited to 2 cores, with 0.25 core reserved
*   Memory: limited to 512 MB, with 128 MB reserved

### Configuration Security

**File Permissions:**
*   Config and log directories are set to 750 (`chmod -R 750 /app/config /app/logs /app/cached_displays`)
*   Application directories are set to 755

**Environment Variables:**
DDC uses these security-related environment variables:
*   `FLASK_SECRET_KEY` - Flask session secret key (strongly recommended to set explicitly)
*   `DDC_ADMIN_PASSWORD` - Set admin password on first start
*   `DOCKER_SOCKET` / `DOCKER_HOST` - Custom Docker socket path
*   `PUID` / `PGID` - Container user/group ID mapping

## Audit and Monitoring

### Action Logging
*   DDC logs user actions through the Web UI via `services/infrastructure/action_logger.py`
*   Actions are logged with: action type, target, user, source, and details
*   Accessible via the Web UI action log page (`/action-log`)
*   Action logs can be downloaded and cleared through the Web UI

### Security Monitoring
```bash
# Monitor authentication attempts
docker logs ddc | grep -i "login\|auth\|password"

# Check for rate limiting
docker logs ddc | grep "Rate limit"

# Review container actions
docker logs ddc | grep "CONTROL\|SAVE\|DELETE"

# Check for errors
docker logs ddc | grep -i "error\|exception\|failed"
```

## Best Practices

*   **Change Default Password**: Always set a secure password during first-time setup at `/setup`.
*   **Set FLASK_SECRET_KEY**: Always set the `FLASK_SECRET_KEY` environment variable to a strong, persistent value. Without it, a random key is generated on each restart, invalidating all existing sessions.
*   **Reverse Proxy**: Run DDC behind a reverse proxy (Nginx, Caddy, Traefik) with HTTPS, especially if exposing beyond localhost.
*   **Network Isolation**: Run DDC in an isolated Docker network.
*   **Regular Updates**: Keep DDC updated to receive security patches.
*   **Review Admin Users**: Periodically audit the Discord admin user list.
*   **No TLS Built-In**: DDC does not handle TLS/HTTPS itself. `SESSION_COOKIE_SECURE` defaults to `False` because no certificate is configured. Use a reverse proxy for HTTPS.

## Common Security Questions

**Q: Is it safe to expose DDC to the internet?**
A: Not directly. Always use a reverse proxy with HTTPS, and consider additional authentication like Authelia, Authentik, or VPN.

**Q: Can DDC access my host system?**
A: DDC can only access what the Docker daemon allows. It cannot directly access host files unless they are mounted as volumes.

**Q: What happens if DDC is compromised?**
A: An attacker could control any container accessible via the Docker socket. Use a socket proxy and network isolation to limit the blast radius.

**Q: How is the bot token protected?**
A: The token is encrypted using Fernet with PBKDF2-HMAC-SHA256 key derivation (600,000 iterations) before storage in `config.json`.

**Q: Should I run DDC as root?**
A: No. DDC drops privileges to the `ddc` user after initial permission setup. The entrypoint warns strongly if PUID=0 is used.

## Reporting Security Issues

If you discover a security vulnerability in DDC:
1. **Do NOT** open a public GitHub issue
2. Contact the maintainers privately via GitHub Security Advisories
3. Provide detailed information about the vulnerability
4. Allow reasonable time for a fix before public disclosure
