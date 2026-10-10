# Security

DDC controls Docker containers, and write access to the Docker API is equivalent to root on the host. This page says what DDC protects since v3.0 (current release v3.1.0), against whom, and what it does not. The authoritative model with the tests behind each claim is `docs/SECURITY.md` in the repository.

## Three doors

| Door | Who comes through it | What closes it |
|---|---|---|
| **A. The Docker API** | anything that can reach the Docker socket: DDC's own code, a dependency, an attacker with code execution in the container | the built-in allowlist proxy. DDC's code reaches only the endpoints listed below |
| **B. The web panel** | whoever has the panel password | the password, rate limits, optional two-factor authentication (HTTPS only) |
| **C. The Discord bot** | whoever has the bot token, or can write in a control channel | the channel permission model |

2FA does not protect the Discord bot, and the proxy does not protect the web panel. Each door has its own lock.

## Docker Security (door A)

### The allowlist proxy and the two users
DDC v3.0 runs in one container with two users:

*   **`ddcproxy`** (UID/GID 2375) is the only user that joins the Docker socket's group. It runs a small, stdlib-only allowlist proxy (`/opt/ddc-proxy/allowlist_proxy.py`, a root-owned copy, started with `python3 -I` and restarted automatically if it exits).
*   **`ddc`** runs the application (bot and web panel). It is **not** in the socket's group. It reaches Docker only through the proxy socket `/run/ddc-proxy/docker.sock` (`DOCKER_HOST=unix:///run/ddc-proxy/docker.sock`, set in the image and again by the entrypoint).

The proxy passes exactly these requests (method, path, allowed query parameters) and answers everything else with **403**:

```
GET   /_ping                     (and HEAD)
GET   /version
GET   /containers/json           all, limit, size, trunc_cmd, filters, since, before
GET   /containers/{id}/json      size
GET   /containers/{id}/logs      stdout, stderr, timestamps, follow, tail, since, until
GET   /containers/{id}/stats     stream, one-shot
POST  /containers/{id}/start     -
POST  /containers/{id}/stop      t
POST  /containers/{id}/restart   t
GET   /images/{name}/json        read-only (image-update notice)
```

It also refuses API versions below 1.24, any request body, `Transfer-Encoding` and `Upgrade` headers, encoded or ambiguous paths (`%`, `..`, `//`, `;`), bare CR/LF in the head and duplicate `Content-Length`. It accepts at most 64 concurrent connections, and a request head must arrive within 30 seconds. `containers/create`, `exec`, `kill`, archive access, `/info`, `/events` and every image, volume or network change are unreachable.

**What the allowed endpoints still expose.** The allowlist limits what can be *done*, not what can be *read*. `GET /containers/{id}/json` returns a container's configuration **including its environment variables**, and `/logs` returns its logs. This applies to **every container on the host**, because the proxy checks the endpoint and not which container it names. Anyone who gets through door B or C can also start, stop and restart any container.

### Read-only socket mount is not a boundary
The default `docker-compose.yml` mounts `/var/run/docker.sock:ro`. `:ro` only makes the socket *file* unmodifiable. It does not restrict the API behind it. The proxy is the boundary, not the mount.

### When the proxy does not bind DDC
*   The host socket is world-writable (mode 666), `PGID` equals the socket's group, or the socket's group is 2375 (the proxy user's own group). In each case `ddc` can open the raw socket directly. The entrypoint logs a `SECURITY:` warning and the panel shows a red notice for as long as this holds. DDC still starts.
*   The container is started with `--user`. There is no root phase, so no proxy runs, and DDC uses the raw socket with a warning. **Do not set `user:`**. Use `PUID`/`PGID` instead.
*   A socket owned by the root group (GID 0) is handled: only `ddcproxy` joins that group.
*   If the proxy was started but is missing later, DDC loses container control. It does **not** fall back to the raw socket.

### Root-owned code
The application code under `/app`, the entrypoint and the proxy copy belong to `root` and are read-only for everyone else. Only `config/`, `logs/`, `cached_displays/`, `cached_animations/` (and `assets/`, created at start) belong to `ddc`. This way code running as `ddc` cannot rewrite the entrypoint that root runs at the next start. The ownership repair at start skips symlinks and multiply-linked files. It changes entries through `O_NOFOLLOW` handles (`scripts/fix_ownership.py`). `scripts/check_image_boundary.sh` tries all of this as `ddc` in a running container.

### Non-root startup
*   The container starts as root only to set up users, fix ownership of the data directories, add `ddcproxy` to the socket group and start the proxy. The entrypoint (`scripts/entrypoint.sh`) then drops to `ddc` via `su-exec` and runs `python3 run.py`.
*   **Configurable UID/GID**: `PUID`/`PGID` (defaults 1000/1000). Common NAS values: Unraid 99:100, Synology 1026:100, TrueNAS 568:568.
*   **Validation**: numeric only, at most 5 digits, whitespace and leading zeros stripped. `PUID=0` / `PGID=0` are allowed but trigger a loud warning.
*   **No privileged mode**, and `security_opt: no-new-privileges:true` in the default compose file.

### Resource Limits
The default `docker-compose.yml`: up to 2 CPUs (0.25 reserved), 512 MB memory (128 MB reserved), 256 processes.

## Web Dashboard Security (door B)

### Authentication
*   **Login form**: the panel shows a login form at `/login`. A successful login stores a binding to the stored password hash in the session, so **changing the password ends every session**. HTTP Basic auth still works as a fallback for scripts and integrations (`curl -u admin:...`). Both go through the same password check and rate limit.
*   **Single admin user**: the username is `web_ui_user` in `config.json` (default `admin`).
*   **Password hashing**: PBKDF2-SHA256 with 600,000 iterations (`pbkdf2:sha256:600000`), stored as `web_ui_password_hash`. New passwords must have at least 12 characters.
*   **First-time setup**: while no password hash exists, `/setup` is open **without any login**. Whoever reaches it first sets the password, so set it right after installation, or pre-set it with `DDC_ADMIN_PASSWORD`. In the same state the first login with username `admin` and password `setup` is accepted. Both close once a password is set. If `config/` cannot be read, DDC treats this as an error, not as a fresh install: setup and that first login stay closed and the log says why.
*   **`DDC_ADMIN_PASSWORD`**: applied at start when no password is set (or the stored one is `admin`).

### Sessions
*   Cookie name `ddc_session`, HttpOnly, SameSite `Lax`.
*   Lifetime 7 days (`PERMANENT_SESSION_LIFETIME`), **not** refreshed on each request (`SESSION_REFRESH_EACH_REQUEST: False`).
*   **Idle timeout**: 30 minutes by default (`DDC_SESSION_IDLE_TIMEOUT`, minimum 60 s). After that, a form login has to log in again. A browser that logged in with HTTP Basic re-sends its stored credentials by itself.
*   **Secure flag**: off in `DDC_TLS_MODE=off`, on in `proxy` and `self-signed`, and on for every response while 2FA is enabled.
*   **Secret key**: `FLASK_SECRET_KEY` if set to a real value. Otherwise DDC generates a random key once and keeps it in `config/.flask_secret_key` (mode 0600), so sessions survive restarts.

### Rate Limiting
A custom per-address limiter (`SimpleRateLimiter` in `app/auth.py`, not flask-limiter):
*   **Login**: 100 requests per minute for every request that carries an `Authorization` header, and for form logins. Returns HTTP 429.
*   **`/setup`**: 5 requests per minute, with or without credentials.
*   **2FA codes**: 5 attempts per minute, shared by `/security/2fa/verify` and `/security/2fa/disable`.
*   **Backup/restore password re-entry**: 5 attempts per minute.
*   Excluded: `/static/`, `/api/donation/status`, and `/health` when it carries no credentials.

The client address is the direct peer unless the peer is a trusted proxy (see below).

### TLS (`DDC_TLS_MODE`)
*   **`off`** (default): plain HTTP. The session cookie is not Secure.
*   **`proxy`** (recommended): TLS ends at your reverse proxy. The cookie is Secure, and every request that did not arrive over HTTPS through a trusted proxy gets 403 (except `/health`). DDC refuses to start in this mode without `DDC_TRUSTED_PROXIES`.
*   **`self-signed`**: DDC serves HTTPS itself (TLS 1.2+, ECDSA P-256 certificate valid 825 days, stored in `config/tls/`, renewed 60 days before expiry). Compare the SHA-256 fingerprint in the log with the one your browser shows. Plain HTTP on the same port gets a redirect to HTTPS. Extra names can be listed in `DDC_TLS_HOSTNAMES`, and up to 16 addresses the panel is reached on are learned automatically.
*   An unknown value stops the start instead of falling back to plain HTTP.

### Trusted Proxies
`X-Forwarded-For` / `-Proto` / `-Host` / `-Port` are believed **only** from peers listed in `DDC_TRUSTED_PROXIES` (comma-separated addresses or CIDR ranges). With no list they are ignored, so a client cannot pick its own address to escape the rate limits.

### Two-Factor Authentication (2FA)
*   Offered and strongly recommended, never forced. It can only be set up over HTTPS.
*   TOTP (RFC 6238, 6 digits, 30-second steps, one step of clock drift). Each step can be used only once, for the whole panel.
*   Ten recovery codes, shown once and stored only as hashes. They can be downloaded as a text file from the screen that shows them.
*   While 2FA is on, the password alone does not open the panel, and **the panel answers only over HTTPS**. The exceptions are `/static/`, `/health` and the way out (`POST /security/2fa/disable`, which needs the password and a current code).
*   "Remember this device" skips the code (never the password) for 90 days. The device token is stored as a hash and bound to the current password. It can be switched off, which forgets all devices.
*   State: `config/two_factor.json` (mode 0600). If the file cannot be read, the panel stays closed (503) instead of treating 2FA as off.
*   **Lost phone and codes**: on the host run `docker exec -it -u ddc <container> python3 scripts/disable_2fa.py`. It moves the state file aside.

### CSRF Protection
Flask-WTF `CSRFProtect` checks every state-changing request. The only exempt route is `POST /security/2fa/disable`, which carries a current code as its own proof.

### Security Headers
Set on all responses by `app/web/security.py`:
*   **Content-Security-Policy**: `default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; font-src 'self'; img-src 'self' data: blob: https://cdn.buymeacoffee.com https://*.paypal.com; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'`
*   **X-Content-Type-Options**: `nosniff`
*   **X-Frame-Options**: `SAMEORIGIN`
*   **Referrer-Policy**: `strict-origin-when-cross-origin`

### Donation key
The key that switches the donation features off is checked only on the server: "Validate key" in the advanced settings asks `POST /api/donation-key/check` (login required), which uses the same list as the save. Since v3.1.1 no file the browser loads carries a key list, and nothing about a key is written to the browser console. The keys themselves are not a secret: they ship, lightly obfuscated, in the public source (`utils/key_crypto.py`). There is no licence server by design.

### Health endpoint
`/health` needs no login. It reports only status and whether Docker (and the proxy) is reachable, plus a setup hint while no password is set. Version and container count are shown only to a logged-in caller.

### Configuration Backup and Restore
*   The backup is a ZIP of the whole `config/` directory, hidden files included. It contains the password hash, the encrypted bot token, the 2FA secret, the Flask secret key and the TLS private key.
*   **The backup file is not encrypted.** Store it like a password. Anyone who has it can decrypt the bot token (see below) and bypass the 2FA of that installation.
*   Download, preview and restore each ask for the panel password again (5 attempts per minute).
*   A restore replaces the configuration. It does not merge. The previous configuration is kept in `config/backups/` (the last 5), and DDC restarts. Uploads are refused if they contain absolute paths, `..`, links, too many files or too much data.

## Bot Token
*   **Preferred**: pass the token as the `DISCORD_BOT_TOKEN` environment variable. It is then not stored in the configuration at all.
*   **Stored in the configuration**: the token is encrypted with Fernet. The key is derived with PBKDF2-HMAC-SHA256 (600,000 iterations, fixed salt `ddc-salt-for-token-encryption-key-v1`) **from the admin password hash**. A plaintext token found at start is encrypted automatically, and decrypted tokens are cached in memory.
*   **What this does not do**: the password hash is stored in the same `config.json`. Anyone who can read that file (or a backup) can derive the key and decrypt the token. The encryption keeps the token from being read in plain text. It does not protect it from someone who can read the configuration.

## Discord Security (door C)

### Channel Permissions
*   Authorization is **by Discord channel, by design**: a control channel may control the containers configured for it, and a status channel may only show them. Treat write access to a control channel like the panel password.
*   Configuration lives in `config/channels/*.json` (with a `channel_permissions` copy in `config.json`).
*   Command keys per channel: `serverstatus`, `ss`, `control`, `schedule`, `info`. Status channels get `serverstatus`/`ss` only, and control channels get all of them.
*   The bot never changes the proxy's permissions.

### Gateway Intents
DDC uses `py-cord` and configures intents in `app/bot/factory.py`:
*   **Members Intent**: enabled
*   **Message Content Intent**: enabled
*   **Presences Intent**: disabled
*   **Typing Intent**: disabled
*   Everything else from `discord.Intents.default()`

Members and Message Content are privileged intents and must be enabled in the Discord Developer Portal.

### Bot Permissions
The bot needs read/send messages, embed links and slash commands. Manage Messages (cleanup of old status messages) and external emojis are optional. *(This list is not checked by the code. Grant what your server setup needs.)*

### Discord Admin Users
*   Managed by `services/admin/admin_service.py`, stored in `config/admins.json` (`discord_admin_users`, optional `admin_notes`, and `admin_containers` for per-admin container assignment).
*   Cached in memory for 5 minutes. Managed in the Web UI (`/api/admin-users`).

### Spam Protection (Discord)
Per-user cooldowns (`services/infrastructure/spam_protection_service.py`):
*   **Per-command cooldowns**, e.g. `control` 5 s, `serverstatus` 30 s, `restart` 15 s
*   **Per-button cooldowns**, e.g. `start` 10 s, `stop` 10 s, `restart` 20 s, bulk "restart all"/"stop all" 30 s
*   **Global limits**: 20 commands and 30 button presses per minute (defaults)
*   Stored in `config/channels_config.json` under `spam_protection` and configurable in the Web UI. Entries older than 5 minutes are purged.

## What code running as `ddc` can still do
This is where the boundary ends, stated so nobody assumes more:
*   Read everything in `config/`: the bot token (via the hash-derived key), the 2FA secret, the TLS private key and the Flask secret key.
*   Read its own environment (`DISCORD_BOT_TOKEN`, `FLASK_SECRET_KEY` if set).
*   Switch 2FA off by moving `two_factor.json` aside. The break-glass script does exactly that.
*   Through the proxy: read the environment and logs of every container, and start, stop or restart any container.
*   It can **not** create containers, exec into them, pull images, change volumes or networks, or rewrite DDC's code or entrypoint. The last point does not apply in the cases listed under "When the proxy does not bind DDC".

Whoever has root on the host is outside this boundary by design.

## Audit and Monitoring

### Action Logging
*   User actions are logged via `services/infrastructure/action_logger.py` with action, target, user, source and details.
*   View them at `/action-log`, and download them at `/download-action-log`.

### How long logs are kept
Every log is bounded, so an audit trail is as long as these limits allow:
*   The container log (`docker logs`): 3 files of 10 MB with the default compose file and `scripts/rebuild.sh` (`--log-opt max-size=10m --log-opt max-file=3`). A container started without these options keeps its log forever, unless the Docker daemon (or Unraid's log rotation) limits it.
*   `logs/discord.log`: 6 files of 10 MB. `logs/bot_error.log`: 4 files of 5 MB.
*   `logs/user_actions.log` rotates at 5 MB; `logs/user_actions.json` keeps the last 10,000 actions.
*   Since v3.1.1 a status cycle in which nothing went wrong writes nothing at INFO, so these limits hold weeks of real events instead of days of routine lines.

### Security Monitoring
```bash
# Authentication attempts
docker logs ddc | grep -i "login\|auth\|password"

# Rate limiting
docker logs ddc | grep -i "rate limit"

# Proxy refusals and boundary warnings
docker logs ddc | grep "docker proxy: DENIED\|SECURITY"

# Errors
docker logs ddc | grep -i "error\|exception\|failed"
```

## Best Practices

*   **Set the password right after installation**. `/setup` is open to anyone until then. Or pre-set `DDC_ADMIN_PASSWORD`.
*   **Use HTTPS**: `DDC_TLS_MODE=proxy` with `DDC_TRUSTED_PROXIES` behind Nginx/Caddy/Traefik, or `self-signed` if you have no proxy.
*   **Turn on 2FA** once the panel is on HTTPS, and keep the recovery codes away from the phone.
*   **Pass the bot token as `DISCORD_BOT_TOKEN`**.
*   **Treat backups as secrets**. They are not encrypted.
*   **Check the socket**: mode 660 on the host, and a `PGID` different from the socket's group. Do not use `--user` or `user:`. Watch the log for `SECURITY:` lines.
*   **Network isolation / VPN**: do not expose port 9374 directly to the internet.
*   **Regular updates** and periodic review of the Discord admin list and control channels.

## Common Security Questions

**Q: Is it safe to expose DDC to the internet?**
A: Not directly. Put it behind a reverse proxy with HTTPS (`DDC_TLS_MODE=proxy`), turn on 2FA, and preferably add a VPN or an authenticating proxy (Authelia, Authentik).

**Q: Can DDC access my host system?**
A: DDC's code reaches Docker only through the allowlist proxy. It cannot create containers or mount host paths. It can read the configuration, environment variables and logs of every container, and start, stop and restart them.

**Q: What happens if DDC is compromised?**
A: An attacker with code execution as `ddc` gets what the proxy allows (see above) plus everything in `config/`. They do not get full Docker API access, unless the socket is reachable directly (mode 666, PGID equal to the socket group, or `--user`).

**Q: How is the bot token protected?**
A: Best is not to store it (`DISCORD_BOT_TOKEN`). A stored token is Fernet-encrypted with a key derived from the password hash in the same file. That keeps it from being read in plain text, but it does not stop someone who can read `config/`.

**Q: Should I run DDC as root?**
A: No. DDC drops to `ddc` after the root setup phase. `PUID=0` is allowed but triggers a strong warning.

## Reporting Security Issues

If you discover a security vulnerability in DDC:
1. **Do NOT** open a public GitHub issue
2. Contact the maintainers privately via GitHub Security Advisories
3. Provide detailed information about the vulnerability
4. Allow reasonable time for a fix before public disclosure
