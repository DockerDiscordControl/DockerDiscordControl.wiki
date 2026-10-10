# Installation Guide

This guide covers installing DockerDiscordControl (DDC) v3.1 on various platforms. The steps are the same since v3.0.

> **Upgrading from v2.x?** Read [Upgrading](#upgrading) first. Going back to v2.4.1 after
> the update is not supported - keep a copy of your `config/` folder before you update.

## Prerequisites

### Discord Bot Setup
Before installing DDC, you need a Discord bot. Follow the [Discord Bot Setup Guide](Discord-Bot-Setup) to:
- Create Discord application and bot
- Get bot token and guild ID
- Configure permissions and intents

### System Requirements
- **Docker** with access to the Docker socket (`/var/run/docker.sock`). DDC negotiates the
  Docker API version with the daemon, so it does not require one fixed API version.
- **Docker Compose** v2 (recommended)
- **Memory**: the shipped `docker-compose.yml` limits DDC to 512 MB and reserves 128 MB
- **CPU**: the shipped `docker-compose.yml` allows up to 2 cores and reserves 0.25

## How DDC talks to Docker (new in v3.0)

DDC needs the Docker socket, and write access to the Docker API is effectively root on the
host. Since v3.0 DDC's own code never opens the socket:

- At start the entrypoint runs as root, starts a small **allowlist proxy** as its own user
  `ddcproxy`, and only `ddcproxy` joins the socket's group.
- DDC itself runs as user `ddc` and reaches Docker only through the proxy socket
  `/run/ddc-proxy/docker.sock` (the image sets `DOCKER_HOST` to it).
- The proxy passes only what DDC needs: ping, version, the container list, a container's
  details, logs and stats, start, stop, restart, and a read-only image inspect. Everything
  else - creating containers, `exec`, pulling images - is answered with 403 before it
  reaches Docker.
- DDC's code, the entrypoint and the proxy are owned by root and read-only for `ddc`; only
  the data directories belong to `ddc`.

Three things break this boundary, and DDC warns about each of them in the log (and in the
Web UI for a logged-in user):

1. **Starting the container with `--user`** (or `user:` in compose). There is no root phase
   then, so no proxy can run; DDC falls back to the raw socket. Use `PUID`/`PGID` instead.
2. **A `PGID` equal to the Docker socket's group ID.** Check with `ls -ln /var/run/docker.sock`
   on the host and pick a different `PGID`.
3. **A socket that is writable for everyone** (mode 666 on the host). It should be 660.

Mounting the socket with `:ro` protects the socket *file*, not the API behind it - the proxy
is what limits what DDC can ask for. See the [Security Guide](Security).

## Method 1: Docker Compose (Recommended)

### Standard Installation

1. **Clone Repository**
   ```bash
   git clone https://github.com/DockerDiscordControl/DockerDiscordControl.git
   cd DockerDiscordControl
   ```

2. **Create Required Directories**
   ```bash
   mkdir config logs
   ```

3. **Create Environment File (optional)**
   ```bash
   # Optional: a fixed secret key for the Web UI sessions
   echo "FLASK_SECRET_KEY=$(openssl rand -hex 32)" > .env

   # Optional: Discord bot token (can also be configured via Web UI)
   echo "DISCORD_BOT_TOKEN=your_bot_token_here" >> .env
   ```

   > **Note:** If `FLASK_SECRET_KEY` is not set (or is a known placeholder value), DDC creates
   > a random key once and keeps it in `config/.flask_secret_key`, so sessions survive
   > restarts. Only if that file cannot be written does DDC fall back to a key for the current
   > run.

4. **Review Docker Compose Configuration**
   The `docker-compose.yml` included in the repository (comments shortened):
   ```yaml
   services:
     ddc:
       container_name: ddc
       image: dockerdiscordcontrol
       build: .
       restart: unless-stopped
       ports:
         - "9374:9374"
       volumes:
         - /var/run/docker.sock:/var/run/docker.sock:ro
         - ./config:/app/config:cached
         - ./logs:/app/logs:cached
       # Do NOT set "user:" here - use PUID/PGID instead.
       environment:
         # PUID: "99"
         # PGID: "100"
         FLASK_SECRET_KEY: ${FLASK_SECRET_KEY}
         # No DOCKER_HOST here: the image points it at the allowlist proxy.
         DISCORD_BOT_TOKEN: ${DISCORD_BOT_TOKEN:-}
         # DDC_ADMIN_PASSWORD: ${DDC_ADMIN_PASSWORD}
       security_opt:
         - no-new-privileges:true
       # healthcheck: provided by the image - don't override it here
       logging:
         driver: json-file
         options:
           max-size: "10m"
           max-file: "3"
       deploy:
         resources:
           limits:
             cpus: '2.0'
             memory: 512M
             pids: 256
           reservations:
             cpus: '0.25'
             memory: 128M
   ```

   Key points:
   - **Do not set `DOCKER_HOST`** to `unix:///var/run/docker.sock`. The image points it at the
     allowlist proxy; a raw-socket value sends every `docker exec` session (password reset,
     2FA break-glass) around the proxy.
   - **Do not set `user:`** - see [How DDC talks to Docker](#how-ddc-talks-to-docker-new-in-v30).
   - The health check comes from the image: it calls `/health` on `127.0.0.1`, follows
     `DDC_WEB_PORT`, and uses HTTPS when `DDC_TLS_MODE=self-signed`. An own `healthcheck:` with
     a fixed `http://localhost:9374` URL would report "unhealthy" in those setups.
   - `security_opt: no-new-privileges` is enabled; logs are rotated at 10 MB x 3.

5. **Build and Start Container**
   ```bash
   docker compose up --build -d
   ```

6. **Verify Installation**
   ```bash
   # Check container status
   docker compose ps

   # View logs - look for "Docker allowlist proxy listening" and
   # "Docker access: through the allowlist proxy"
   docker compose logs -f

   # Health, including whether Docker is reachable (-k for the self-signed
   # certificate, -L because an HTTPS setup redirects plain HTTP)
   curl -skL http://localhost:9374/health
   ```

### Custom Configuration

**Different Docker Socket Location** (the path inside the container must stay `/var/run/docker.sock`):
```yaml
volumes:
  - /path/to/your/docker.sock:/var/run/docker.sock:ro
```

**Custom Host Paths:**
```yaml
volumes:
  - /your/custom/config:/app/config
  - /your/custom/logs:/app/logs
```

**Different Port:**
```yaml
ports:
  - "9000:9374"  # Access via port 9000
```
With host networking there is no port mapping; set `DDC_WEB_PORT` to change the port DDC
listens on inside the container.

**Resource Limits:**
```yaml
deploy:
  resources:
    limits:
      cpus: '4.0'      # Allow 4 CPU cores
      memory: 1G       # Increase to 1GB RAM
```

## Method 2: Standard Docker

If you prefer using Docker directly without Compose:

```bash
# Build image
docker build -t dockerdiscordcontrol .

# Run container (no --user: use PUID/PGID)
docker run -d \
  --name ddc \
  -p 9374:9374 \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -v $(pwd)/config:/app/config \
  -v $(pwd)/logs:/app/logs \
  --log-opt max-size=10m --log-opt max-file=3 \
  --restart unless-stopped \
  dockerdiscordcontrol
```

The two `--log-opt` flags keep the container log at most 3 x 10 MB, as the compose file does. Without them Docker keeps it forever.

Add `-e FLASK_SECRET_KEY=...` only with a fixed value - a new random value on every
`docker run` would log everybody out at each recreation. Without it, DDC keeps its own key in
`config/.flask_secret_key`.

## Method 3: Unraid

### Installation via Community Applications

1. **Install Community Applications**
   - In Unraid WebUI, go to "Plugins"
   - Install "Community Applications" if not already installed

2. **Search for DDC**
   - Go to "Apps" tab
   - Search for "DockerDiscordControl"
   - Click "Install"

3. **Configure Template**

   **Basic Settings:**
   - **Name**: `dockerdiscordcontrol` (template default; the commands below use this name)
   - **Repository**: `dockerdiscordcontrol/dockerdiscordcontrol:latest`
   - **Network Type**: `bridge`

   **Port Configuration:**
   - **Web UI Port**: `9374` (change the host side if the port is in use)

   **Volume Mappings:**
   ```
   Container Path: /app/config
   Host Path: /mnt/user/appdata/dockerdiscordcontrol/config
   Access Mode: Read/Write

   Container Path: /app/logs
   Host Path: /mnt/user/appdata/dockerdiscordcontrol/logs
   Access Mode: Read/Write

   Container Path: /var/run/docker.sock
   Host Path: /var/run/docker.sock
   Access Mode: Read/Write
   ```

   **Variables in the template:**
   ```
   PUID: 99                      (Unraid's nobody)
   PGID: 100                     (Unraid's users) - must not be the socket's group
   Admin Password (DDC_ADMIN_PASSWORD): optional; without it the first login is username admin, password setup
   Flask Secret Key (FLASK_SECRET_KEY): optional; otherwise kept in config/.flask_secret_key
   Discord Bot Token (DISCORD_BOT_TOKEN): optional; can be set in the Web UI
   Advanced view:
   HTTPS Mode (DDC_TLS_MODE): off | proxy | self-signed
   Trusted Reverse Proxies (DDC_TRUSTED_PROXIES): e.g. 172.18.0.0/16
   Web UI Internal Port (DDC_WEB_PORT): only for host networking
   ```

   The three advanced variables are in the template kept in DDC's repository
   (`templates/DockerDiscordControl.xml`). The template Community Apps installs may not offer
   them yet; then add each one yourself with **Add another Path, Port, Variable, Label or
   Device** (type *Variable*, key `DDC_TLS_MODE` and so on).

   Do not add `--user` to "Extra Parameters". Unraid limits the container log with its own
   Docker log rotation (Settings, Docker), which is on by default.

4. **Apply Configuration**
   - Click "Apply" to create and start container
   - Monitor logs during first startup

### Manual Unraid Installation

1. **Access Unraid Terminal**
   ```bash
   # Create app directory
   mkdir -p /mnt/user/appdata/dockerdiscordcontrol/{config,logs}
   ```
   Ownership does not have to be set by hand: at every start the entrypoint hands entries the
   `PUID`/`PGID` user cannot use to that user.

2. **Create Docker Command**
   ```bash
   docker run -d \
     --name='dockerdiscordcontrol' \
     --net='bridge' \
     -e PUID=99 \
     -e PGID=100 \
     -p '9374:9374' \
     -v '/mnt/user/appdata/dockerdiscordcontrol/config':'/app/config':'rw' \
     -v '/mnt/user/appdata/dockerdiscordcontrol/logs':'/app/logs':'rw' \
     -v '/var/run/docker.sock':'/var/run/docker.sock':'rw' \
     --log-opt max-size=10m --log-opt max-file=3 \
     --restart unless-stopped \
     'dockerdiscordcontrol/dockerdiscordcontrol:latest'
   ```

## Method 4: Synology NAS

### Via Container Manager

1. **Download Image**
   - Open Container Manager
   - Go to "Registry"
   - Search for `dockerdiscordcontrol`
   - Download latest version

2. **Create Container**
   - Go to "Container"
   - Click "Create"
   - Select downloaded image

3. **Configure Container**

   **Port Settings:**
   - Local Port: `9374`
   - Container Port: `9374`

   **Volume Settings:**
   ```
   /docker/dockerdiscordcontrol/config -> /app/config
   /docker/dockerdiscordcontrol/logs -> /app/logs
   /var/run/docker.sock -> /var/run/docker.sock
   ```

   **Environment Variables:**
   ```
   PUID=1026
   PGID=100
   ```
   (Common Synology values; check the owner of your folders with `ls -ln`.)

4. **Start Container**
   - Apply settings and start container
   - Access via `http://synology-ip:9374`

## How PUID/PGID Works

DDC's entrypoint starts as root, prepares the container, then drops privileges to a
non-root `ddc` user via `su-exec`:

- The entrypoint creates (or reconfigures) the `ddc` user with the given `PUID`/`PGID`
- It gives the proxy user `ddcproxy` (not `ddc`) access to the Docker socket's group
- It checks the data directories (`/app/config`, `/app/logs`, `/app/cached_displays`,
  `/app/cached_animations`, `/app/assets`) and hands only the entries `ddc` cannot use to
  `PUID:PGID`. Symlinks and hard-linked files are never changed.
- It verifies that `ddc` can write to `/app/config` and stops with a diagnostic if not
- It starts the allowlist proxy, then drops from root to `ddc` using `su-exec`
- If `PUID`/`PGID` are not set, they default to `1000:1000`
- Valid range: `PUID` 1-65534 (0 is allowed with a security warning), `PGID` 0-65534
  (0 with a warning)

Caveats:
- `PGID` must not be the Docker socket's group ID - the log warns
  "PGID equals the Docker socket's GID".
- With `--user` the entrypoint never runs as root: `PUID`/`PGID` are ignored and no proxy
  runs.

## Environment Variables

### Core Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `FLASK_SECRET_KEY` | Generated once | Session signing key. If unset or a known placeholder, DDC generates a random key once and keeps it in `config/.flask_secret_key`. Generate your own with `openssl rand -hex 32` |
| `DISCORD_BOT_TOKEN` | None | Discord bot token. Can also be configured via the Web UI |
| `DDC_ADMIN_PASSWORD` | None | Web UI admin password. Applied at the first start, and again whenever you give it a **new** value - that is how a forgotten password is reset. The same value never overrides a password changed in the panel (DDC keeps a salted hash of the last value it applied). Shorter than 12 characters is accepted with a warning. If not set, the first login is username `admin`, password `setup` |

### Web UI / HTTPS

| Variable | Default | Description |
|----------|---------|-------------|
| `DDC_TLS_MODE` | `off` | `off`: plain HTTP. `proxy`: TLS ends at your reverse proxy; the session cookie is Secure and requests that did not come over HTTPS through a trusted proxy are refused (except `/health`). Requires `DDC_TRUSTED_PROXIES`. `self-signed`: DDC serves HTTPS itself with a certificate in `config/tls/` (created on first start, renewed at start when less than 60 days are left); compare the SHA-256 fingerprint logged at start. Any other value stops the start |
| `DDC_TRUSTED_PROXIES` | empty | Addresses or CIDR ranges of your reverse proxy, comma-separated. Only these may set `X-Forwarded-For`/`-Proto`; with none, forwarded headers are trusted from nobody |
| `DDC_TLS_HOSTNAMES` | empty | Extra host names (comma-separated) for the self-signed certificate |
| `DDC_WEB_PORT` | `9374` | Port the Web UI listens on inside the container. Invalid values fall back to 9374 |
| `DDC_WAITRESS_THREADS` | CPU count, clamped 4-8 | Waitress thread pool (limited to 2-16) |

### NAS / Permission Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `PUID` | `1000` | User ID DDC runs as. Common values: Unraid `99`, Synology `1026`, TrueNAS `568`, QNAP `1000` |
| `PGID` | `1000` | Group ID DDC runs as. Common values: Unraid `100`, Synology `100`, TrueNAS `568`, QNAP `1000`. Must not be the Docker socket's group |
| `TZ` | `Europe/Berlin` | Container timezone |

### Docker Access

| Variable | Default | Description |
|----------|---------|-------------|
| `DOCKER_HOST` | `unix:///run/ddc-proxy/docker.sock` | Set by the image to the allowlist proxy. Do not override it |

`DOCKER_SOCKET`, `ENV_DOCKER_SOCKET` and `ENV_FLASK_SECRET_KEY` from older guides are not
used; the `docker_socket_path` config value is retired as well (a non-default value is
reported once in the log).

### Discord Bot Tuning

| Variable | Default | Description |
|----------|---------|-------------|
| `DDC_TOKEN_RETRY_INTERVAL` | `60` | Seconds between bot token validation retries |
| `DDC_TOKEN_MAX_RETRIES` | `0` | Maximum token validation retries (0 = infinite) |

### Advanced Settings (Live Logs, Docker Cache)

These can be set in the Web UI's Advanced Settings; a value there wins over the environment
variable, the environment wins over the default.

| Variable | Default | Description |
|----------|---------|-------------|
| `DDC_LIVE_LOGS_ENABLED` | `true` | The 📋 logs button in a container's info panel (control channels) |
| `DDC_LIVE_LOGS_TAIL_LINES` | `50` | Log lines the panel fetches (10-200) |
| `DDC_LIVE_LOGS_TIMEOUT` | `120` | Seconds the panel stays after its last use (30-600); then it is deleted. Takes effect from v3.1.1; before, the panel ignored it |
| `DDC_LIVE_LOGS_REFRESH_INTERVAL` | `5` | Seconds between live updates (1-30) |
| `DDC_LIVE_LOGS_MAX_REFRESHES` | `12` | Live updates per ▶️ press (1-100); from v3.1.1 they also end in time for the panel to be deleted |
| `DDC_LIVE_LOGS_AUTO_START` | `false` | Start live updates as soon as the panel opens |
| `DDC_DOCKER_CACHE_DURATION` | `30` | Status loop interval in seconds, the beat everything that asks Docker runs on (a channel with a shorter auto-refresh makes it faster) |
| `DDC_DOCKER_QUERY_COOLDOWN` | `2` | Minimum seconds between Docker API queries |
| `DDC_DOCKER_MAX_CACHE_AGE` | `300` | Maximum age (seconds) before cached Docker data is considered stale |

### Other

| Variable | Default | Description |
|----------|---------|-------------|
| `DDC_DISABLE_GC_FREEZE` | `false` | Set to `true` to disable Python GC freeze optimization |

## Volumes

| Container Path | Purpose | Required |
|----------------|---------|----------|
| `/app/config` | Configuration files (bot config, tasks, channels, secret key, 2FA state, TLS certificate) | Yes |
| `/app/logs` | Application log files | Recommended |
| `/app/cached_displays` | Cached display images (built into the image, can be mounted for persistence) | Optional |
| `/var/run/docker.sock` | Docker daemon socket - opened only by the allowlist proxy | Yes |

The entrypoint creates the config subdirectories `info/`, `tasks/`, `channels/`.

## Post-Installation Setup

1. **Access Web UI**
   - Open browser to `http://your-server-ip:9374`
     (`https://...` with `DDC_TLS_MODE=self-signed`, your proxy's URL with `proxy`)
   - **First-time login credentials** (only while no password is set):
     - Username: `admin`
     - Password: `setup`
   - You are redirected to `/setup` to set a permanent password (at least 12 characters)

2. **Initial Configuration** (via Web UI)
   - Enter your Discord bot token (from [Discord Bot Setup](Discord-Bot-Setup))
   - Enter your Discord Guild ID (server ID)
   - Configure language and timezone
   - Select containers to manage
   - Set up channel permissions

3. **Two-factor authentication (recommended)**
   - Offered in the Web UI, never forced: TOTP with ten recovery codes
   - Setting it up requires HTTPS (`DDC_TLS_MODE=proxy` or `self-signed`); while it is on, the
     Web UI answers only over HTTPS

4. **Test Installation**
   - Save configuration in the Web UI
   - The bot will automatically connect to Discord
   - Test Discord bot functionality by typing `/serverstatus` in your Discord server
   - Verify container controls work using Discord buttons

**Security Note:** `DDC_ADMIN_PASSWORD` is applied at the first start and again whenever its value
changes. A password changed in the panel stays until you give the variable a new value.

## Password Reset and 2FA Break-Glass

Always run these as the `ddc` user (`-u ddc`), so no root-owned files end up in `config/`.
Use your container's name (`ddc` with the compose file, `dockerdiscordcontrol` on Unraid).

```bash
# Reset the Web UI password (interactive, at least 12 characters)
docker exec -it -u ddc ddc python3 scripts/reset_password.py

# Or pass the password via environment variable
docker exec -u ddc -e DDC_ADMIN_PASSWORD=your_new_password ddc python3 scripts/reset_password.py

# Lost phone AND recovery codes: switch 2FA off (the state file is moved aside, not deleted)
docker exec -it -u ddc ddc python3 scripts/disable_2fa.py
```

## Upgrading

**From v3.0 to v3.1** is a plain image update.

**Before upgrading from v2.x to v3.0:** keep a copy of your `config/` folder. Going back to
v2.4.1 is not supported. If you run behind a reverse proxy, set `DDC_TRUSTED_PROXIES`. If
you started DDC with `--user`, switch to `PUID`/`PGID`. Remove `DOCKER_HOST`,
`DOCKER_SOCKET`, `ENV_DOCKER_SOCKET` and `ENV_FLASK_SECRET_KEY` from old compose files.

### Docker Compose
```bash
# Pull latest changes
git pull

# Rebuild and restart
docker compose up --build -d
```

### Standard Docker
```bash
# Pull latest image
docker pull dockerdiscordcontrol/dockerdiscordcontrol:latest

# Stop and remove old container
docker stop ddc && docker rm ddc

# Start new container (use same run command as installation)
```

### Unraid
- Go to "Docker" tab
- Click container's icon -> "Update Container"
- Confirm update when prompted

## Common Issues

### Permission Errors
- **Symptom**: Configuration not saving, "Permission denied" in logs, or the startup stops
  with "PERMISSION ERROR - CANNOT WRITE TO CONFIG"
- **Solution**: Set PUID/PGID to match your volume ownership:
  ```bash
  # Check who owns your config directory on the host
  ls -ln /path/to/your/config

  # Set PUID/PGID to match (example for Unraid)
  # PUID=99 PGID=100
  ```
  Then restart the container: the entrypoint repairs the ownership of unusable entries at
  every start. If it cannot (NFS/SMB restrictions), it says so in the log.

### Port Conflicts
- **Symptom**: Port already in use
- **Solution (bridge network)**: Change the host port mapping:
  ```yaml
  ports:
    - "9000:9374"  # Use port 9000 instead
  ```
- **Solution (host network)**: set `DDC_WEB_PORT` to a free port.

### Docker Socket Access
- **Symptom**: Cannot connect to Docker / container controls not working
- **Check the log** for these lines:
  - `Docker access: through the allowlist proxy` - correct
  - `Docker allowlist proxy did not come up within 5s` / `is not listening` - the proxy failed;
    DDC does not fall back to the raw socket
  - `Docker access: RAW socket, no allowlist proxy (container started with --user?)` - remove
    `--user`
  - `SECURITY: ... can open /var/run/docker.sock directly` or `PGID equals the Docker socket's
    GID` - fix the socket mode (660) or choose another `PGID`
- **Verify the socket**:
  ```bash
  # Check socket exists on the host
  ls -ln /var/run/docker.sock

  # Verify the container sees it
  docker exec -u ddc ddc ls -ln /var/run/docker.sock
  ```
  The entrypoint detects the socket's group ID and adds only the proxy user `ddcproxy` to that
  group (for a socket owned by group root, `ddcproxy` joins group root).

## Architecture Notes

- DDC uses a **multi-stage Alpine Linux build** (Alpine 3.24, pinned by digest) - see
  [Alpine Linux Base Image](Alpine-Linux-Migration)
- The application runs as **one process**: the Web UI in a daemon thread (Waitress; werkzeug's
  TLS server with `DDC_TLS_MODE=self-signed`) and the py-cord Discord bot on the main thread.
  Next to it the allowlist proxy runs as a separate process under user `ddcproxy`.
- The entrypoint uses `su-exec` for privilege dropping
- The Web UI port is **9374** unless `DDC_WEB_PORT` says otherwise

## Next Steps

- [Discord Bot Setup](Discord-Bot-Setup) - Create and configure your Discord bot
- [Configuration Guide](Configuration) - Detailed configuration options
- [Security Guide](Security) - Secure your installation
- [Troubleshooting](Troubleshooting) - Solve common problems
