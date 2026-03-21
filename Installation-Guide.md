# Installation Guide

This guide covers installing DockerDiscordControl on various platforms.

## Prerequisites

### Discord Bot Setup
Before installing DDC, you need a Discord bot. Follow the [Discord Bot Setup Guide](Discord-Bot-Setup) to:
- Create Discord application and bot
- Get bot token and guild ID
- Configure permissions and intents

### System Requirements
- **Docker**: Version 20.10 or later
- **Docker Compose**: Version 2.0 or later (recommended)
- **Memory**: Minimum 512MB RAM available
- **CPU**: 1+ cores (2+ recommended for optimal performance)
- **Storage**: ~500MB for container + config/logs storage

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

3. **Create Environment File**
   Create a `.env` file with your configuration:
   ```bash
   # Generate secure secret key (strongly recommended)
   echo "FLASK_SECRET_KEY=$(openssl rand -hex 32)" > .env

   # Optional: Add Discord bot token (can also configure via Web UI)
   echo "DISCORD_BOT_TOKEN=your_bot_token_here" >> .env
   ```

   > **Note:** If `FLASK_SECRET_KEY` is not set, DDC will auto-generate a random key on each startup. This means user sessions will be invalidated every time the container restarts. Setting a persistent key avoids this.

4. **Review Docker Compose Configuration**
   The `docker-compose.yml` included in the repository:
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
       environment:
         FLASK_SECRET_KEY: ${FLASK_SECRET_KEY}
         ENV_FLASK_SECRET_KEY: ${FLASK_SECRET_KEY}
         ENV_DOCKER_SOCKET: 'unix:///var/run/docker.sock'
         DOCKER_SOCKET: 'unix:///var/run/docker.sock'
         DOCKER_HOST: 'unix:///var/run/docker.sock'
         DISCORD_BOT_TOKEN: ${DISCORD_BOT_TOKEN:-}
       security_opt:
         - no-new-privileges:true
       healthcheck:
         test: ["CMD", "python3", "-c", "import urllib.request; urllib.request.urlopen('http://localhost:9374/health')"]
         interval: 30s
         timeout: 10s
         retries: 3
         start_period: 30s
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
           reservations:
             cpus: '0.25'
             memory: 128M
   ```

   Key points:
   - Docker socket is mounted **read-only** (`:ro`) for security
   - Config volumes use `:cached` for better performance on macOS/NAS
   - `security_opt: no-new-privileges` is enabled by default
   - A health check polls `http://localhost:9374/health` inside the container
   - Logging is configured to prevent disk space issues

5. **Build and Start Container**
   ```bash
   docker compose up --build -d
   ```

6. **Verify Installation**
   ```bash
   # Check container status
   docker compose ps

   # View logs
   docker compose logs -f
   ```

### Custom Configuration

**Different Docker Socket Location:**
```yaml
volumes:
  - /path/to/your/docker.sock:/var/run/docker.sock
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

# Run container
docker run -d \
  --name ddc \
  -p 9374:9374 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v $(pwd)/config:/app/config \
  -v $(pwd)/logs:/app/logs \
  -e FLASK_SECRET_KEY="$(openssl rand -hex 32)" \
  --restart unless-stopped \
  dockerdiscordcontrol
```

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
   - **Name**: `DockerDiscordControl` (or your preferred name)
   - **Repository**: `dockerdiscordcontrol/dockerdiscordcontrol:latest`
   - **Network Type**: `bridge`

   **Port Configuration:**
   - **Container Port**: `9374`
   - **Host Port**: `9374` (change if port conflicts)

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

   **Environment Variables:**
   ```
   FLASK_SECRET_KEY: [Generate with: openssl rand -hex 32]
   PUID: 99
   PGID: 100
   ```

4. **Apply Configuration**
   - Click "Apply" to create and start container
   - Monitor logs during first startup

### Manual Unraid Installation

1. **Access Unraid Terminal**
   ```bash
   # Create app directory
   mkdir -p /mnt/user/appdata/dockerdiscordcontrol/{config,logs}

   # Set permissions
   chown -R nobody:users /mnt/user/appdata/dockerdiscordcontrol
   chmod -R 755 /mnt/user/appdata/dockerdiscordcontrol
   ```

2. **Create Docker Command**
   ```bash
   docker run -d \
     --name='DockerDiscordControl' \
     --net='bridge' \
     -e FLASK_SECRET_KEY="$(openssl rand -hex 32)" \
     -e PUID=99 \
     -e PGID=100 \
     -p '9374:9374' \
     -v '/mnt/user/appdata/dockerdiscordcontrol/config':'/app/config':'rw' \
     -v '/mnt/user/appdata/dockerdiscordcontrol/logs':'/app/logs':'rw' \
     -v '/var/run/docker.sock':'/var/run/docker.sock':'rw' \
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
   FLASK_SECRET_KEY=[Generated key]
   PUID=1026
   PGID=100
   ```

4. **Start Container**
   - Apply settings and start container
   - Access via `http://synology-ip:9374`

## How PUID/PGID Works

DDC's entrypoint starts as root to set up file permissions, then drops privileges to a non-root `ddc` user via `su-exec`. The `PUID` and `PGID` environment variables control which UID/GID that user is created with:

- The entrypoint creates (or reconfigures) the `ddc` user with the specified UID/GID
- It then `chown`s the data directories (`/app/config`, `/app/logs`, `/app/cached_displays`) to match
- After verifying write access, it drops from root to the `ddc` user using `su-exec`
- If `PUID`/`PGID` are not set, they default to `1000:1000`
- Valid range: 1-65534 (UID 0 is allowed with a security warning)

This ensures the container process runs as a non-root user whose UID/GID matches the ownership of your mounted volumes.

## Environment Variables

### Core Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `FLASK_SECRET_KEY` | Auto-generated | 64-character hex key for session security. If not set, a random key is generated on every startup (sessions will not persist across restarts). Generate with `openssl rand -hex 32` |
| `DISCORD_BOT_TOKEN` | None | Discord bot token. Can also be configured via the Web UI |
| `DDC_ADMIN_PASSWORD` | None | Sets the web UI admin password. Only applied if the current password is unset or still the default `admin`. If not set, first-time login uses `admin`/`setup` |

### NAS / Permission Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `PUID` | `1000` | User ID for the container process. Common values: Unraid `99`, Synology `1026`, TrueNAS `568`, QNAP `1000` |
| `PGID` | `1000` | Group ID for the container process. Common values: Unraid `100`, Synology `100`, TrueNAS `568`, QNAP `1000` |
| `TZ` | `Europe/Berlin` | Container timezone (used for scheduling and log timestamps) |

### Docker Socket Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `DOCKER_HOST` | `unix:///var/run/docker.sock` | Docker daemon socket URL |
| `DOCKER_SOCKET` | `/var/run/docker.sock` | Docker socket path (used by Flask app) |
| `ENV_DOCKER_SOCKET` | `unix:///var/run/docker.sock` | Docker socket path (legacy compatibility) |
| `ENV_FLASK_SECRET_KEY` | Same as `FLASK_SECRET_KEY` | Internal reference (set to the same value as `FLASK_SECRET_KEY`) |

### Discord Bot Tuning

| Variable | Default | Description |
|----------|---------|-------------|
| `DDC_TOKEN_RETRY_INTERVAL` | `60` | Seconds between bot token validation retries |
| `DDC_TOKEN_MAX_RETRIES` | `0` | Maximum token validation retries (0 = infinite) |

### Live Logs

| Variable | Default | Description |
|----------|---------|-------------|
| `DDC_LIVE_LOGS_ENABLED` | `true` | Enable live log streaming feature |
| `DDC_LIVE_LOGS_TAIL_LINES` | `50` | Number of initial log lines to fetch |
| `DDC_LIVE_LOGS_TIMEOUT` | `120` | Live logs session timeout in seconds |
| `DDC_LIVE_LOGS_REFRESH_INTERVAL` | `5` | Log refresh interval in seconds |
| `DDC_LIVE_LOGS_MAX_REFRESHES` | `12` | Maximum number of log refreshes per session |
| `DDC_LIVE_LOGS_AUTO_START` | `false` | Auto-start live logs on container status view |

### Docker Cache / Performance

| Variable | Default | Description |
|----------|---------|-------------|
| `DDC_DOCKER_CACHE_DURATION` | `30` | Seconds to cache Docker container status queries |
| `DDC_DOCKER_QUERY_COOLDOWN` | `2` | Minimum seconds between Docker API queries |
| `DDC_DOCKER_MAX_CACHE_AGE` | `300` | Maximum age (seconds) before cached Docker data is considered stale |
| `DDC_DISABLE_GC_FREEZE` | `false` | Set to `true` to disable Python GC freeze optimization |

## Volumes

DDC uses three data directories inside the container:

| Container Path | Purpose | Required |
|----------------|---------|----------|
| `/app/config` | Configuration files (bot config, user settings, tasks, channel mappings) | Yes |
| `/app/logs` | Application log files | Recommended |
| `/app/cached_displays` | Cached display images (built into the image, but can be mounted for persistence) | Optional |
| `/var/run/docker.sock` | Docker daemon socket for container management | Yes |

The config directory automatically creates subdirectories: `info/`, `tasks/`, `channels/`.

## Post-Installation Setup

1. **Access Web UI**
   - Open browser to `http://your-server-ip:9374`
   - **First-time login credentials:**
     - Username: `admin`
     - Password: `setup`
   - You will be directed to set up a permanent password

2. **Initial Configuration** (via Web UI)
   - **IMPORTANT:** Set a secure admin password immediately
   - Enter your Discord bot token (from [Discord Bot Setup](Discord-Bot-Setup))
   - Enter your Discord Guild ID (server ID)
   - Configure language and timezone
   - Select containers to manage
   - Set up channel permissions

3. **Test Installation**
   - Save configuration in the Web UI
   - The bot will automatically connect to Discord
   - Test Discord bot functionality by typing `/serverstatus` in your Discord server
   - Verify container controls work using Discord buttons

**Security Note:** If you set the `DDC_ADMIN_PASSWORD` environment variable, that password will be applied automatically on startup (only when the current password is unset or still the default).

## Password Reset

If you are locked out of the Web UI, you can reset the admin password:

```bash
# Interactive mode
docker exec -it ddc python3 scripts/reset_password.py

# Or set password via environment variable
docker exec -e DDC_ADMIN_PASSWORD=your_new_password ddc python3 scripts/reset_password.py
```

## Upgrading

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
- **Symptom**: Configuration not saving, "Permission denied" in logs
- **Solution**: Set PUID/PGID to match your volume ownership:
  ```bash
  # Check who owns your config directory on the host
  ls -ln /path/to/your/config

  # Set PUID/PGID to match (example for Unraid)
  # PUID=99 PGID=100
  ```

  Alternatively, the container includes a `fix_permissions.sh` helper script:
  ```bash
  docker exec ddc sh /app/scripts/fix_permissions.sh
  ```

### Port Conflicts
- **Symptom**: Port already in use
- **Solution**: Change the host port mapping:
  ```yaml
  ports:
    - "9000:9374"  # Use port 9000 instead
  ```

### Docker Socket Access
- **Symptom**: Cannot connect to Docker / container controls not working
- **Solution**: Verify socket path and permissions
  ```bash
  # Check socket exists on the host
  ls -la /var/run/docker.sock

  # Verify container has access
  docker exec ddc ls -la /var/run/docker.sock
  ```

  The entrypoint automatically detects the Docker socket's GID and adds the `ddc` user to the matching group. If the socket is mounted read-only (`:ro`), some operations that require write access may not work.

## Architecture Notes

- DDC uses a **multi-stage Alpine Linux build** (Alpine 3.23.3) to produce a minimal production image
- The application runs as a **single process**: Waitress (WSGI server) serves the Flask Web UI in a daemon thread, while the py-cord Discord bot runs on the main thread
- The entrypoint uses `su-exec` (not `gosu`) for privilege dropping, which is standard on Alpine
- Port **9374** is hardcoded in `run.py` for the Waitress server

## Next Steps

- [Discord Bot Setup](Discord-Bot-Setup) - Create and configure your Discord bot
- [Configuration Guide](Configuration) - Detailed configuration options
- [Security Guide](Security) - Secure your installation
- [Troubleshooting](Troubleshooting) - Solve common problems
