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
   Create `.env` file with secure configuration:
   ```bash
   # Generate secure secret key (REQUIRED)
   echo "FLASK_SECRET_KEY=$(openssl rand -hex 32)" > .env

   # Optional: Add Discord bot token (can also configure via Web UI)
   echo "DISCORD_BOT_TOKEN=your_bot_token_here" >> .env

   # Optional: Set custom admin password (default: admin/setup for first login)
   echo "DDC_ADMIN_PASSWORD=your_secure_password" >> .env
   ```

4. **Review Docker Compose Configuration**
   The default `docker-compose.yml` includes:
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
         - FLASK_SECRET_KEY=${FLASK_SECRET_KEY}
         - ENV_FLASK_SECRET_KEY=${FLASK_SECRET_KEY}
         - DISCORD_BOT_TOKEN=${DISCORD_BOT_TOKEN:-}
         - ENV_DOCKER_SOCKET=unix:///var/run/docker.sock
         - DOCKER_SOCKET=unix:///var/run/docker.sock
         - DOCKER_HOST=unix:///var/run/docker.sock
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
   - Config volumes use `:cached` for better performance
   - Multiple environment variables ensure compatibility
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
docker build -t ddc .

# Run container
docker run -d \
  --name ddc \
  -p 9374:9374 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v $(pwd)/config:/app/config \
  -v $(pwd)/logs:/app/logs \
  -e FLASK_SECRET_KEY="$(openssl rand -hex 32)" \
  --restart unless-stopped \
  ddc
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
   FLASK_SECRET_KEY: [Generate 32-byte hex key]
   DDC_ADMIN_PASSWORD: [Your secure password]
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
     -e DDC_ADMIN_PASSWORD='your_password' \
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
   /docker/dockerdiscordcontrol/config → /app/config
   /docker/dockerdiscordcontrol/logs → /app/logs
   /var/run/docker.sock → /var/run/docker.sock
   ```

   **Environment Variables:**
   ```
   FLASK_SECRET_KEY=[Generated key]
   DDC_ADMIN_PASSWORD=[Your password]
   ```

4. **Start Container**
   - Apply settings and start container
   - Access via `http://synology-ip:9374`

## Environment Variables

### Required Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `FLASK_SECRET_KEY` | None | **REQUIRED** - 64-character hex key for session security. Generate with `openssl rand -hex 32` |
| `ENV_FLASK_SECRET_KEY` | Same as `FLASK_SECRET_KEY` | Internal reference to Flask secret key (set automatically) |

### Optional Configuration Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `DISCORD_BOT_TOKEN` | None | Discord bot token (can also configure via Web UI) |
| `DDC_ADMIN_PASSWORD` | None | Initial web UI password. If not set, use `admin/setup` for first login |
| `DOCKER_HOST` | `unix:///var/run/docker.sock` | Docker socket URL |
| `ENV_DOCKER_SOCKET` | `unix:///var/run/docker.sock` | Docker socket path |
| `DOCKER_SOCKET` | `unix:///var/run/docker.sock` | Alternative Docker socket path |
| `TZ` | `Europe/Berlin` | Container timezone for scheduling |

### NAS Platform Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `PUID` | `1000` | User ID for file ownership (Unraid: `99`, Synology: `1026`, TrueNAS: `568`) |
| `PGID` | `1000` | Group ID for file ownership (Unraid: `100`, Synology: `100`, TrueNAS: `568`) |

### Advanced Bot Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `DDC_TOKEN_RETRY_INTERVAL` | `60` | Seconds to wait before retrying bot token validation |
| `DDC_TOKEN_MAX_RETRIES` | `0` | Maximum retries for token validation (0 = infinite) |
| `DDC_LIVE_LOGS_ENABLED` | `true` | Enable live log streaming feature |
| `DDC_LIVE_LOGS_TAIL_LINES` | `50` | Number of initial log lines to fetch |
| `DDC_LIVE_LOGS_TIMEOUT` | `120` | Live logs session timeout in seconds |
| `DDC_LIVE_LOGS_REFRESH_INTERVAL` | `5` | Log refresh interval in seconds |
| `DDC_LIVE_LOGS_MAX_REFRESHES` | `12` | Maximum number of log refreshes |
| `DDC_LIVE_LOGS_AUTO_START` | `false` | Auto-start live logs on container status view |

## Post-Installation Setup

1. **Access Web UI**
   - Open browser to `http://your-server-ip:9374`
   - **First-time login credentials:**
     - Username: `admin`
     - Password: `setup`
   - Alternatively, visit `http://your-server-ip:9374/setup` for guided setup

2. **Initial Configuration** (via Web UI)
   - **IMPORTANT:** Change the default password immediately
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

**Security Note:** If you set `DDC_ADMIN_PASSWORD` environment variable, that password will be used instead of the default `setup` password.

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
- Click container's icon → "Update Container"
- Confirm update when prompted

## Common Issues

### Permission Errors
- **Symptom**: Configuration not saving, "Permission denied" in logs
- **Solution**: Set PUID/PGID to match your system, or fix file permissions:
  ```bash
  # Option 1: Set PUID/PGID environment variables (recommended)
  # Unraid: PUID=99, PGID=100
  # Synology: PUID=1026, PGID=100

  # Option 2: Fix permissions manually
  chown -R 1000:1000 /path/to/your/config /path/to/your/logs
  ```

### Port Conflicts
- **Symptom**: Port already in use
- **Solution**: Change host port in configuration
  ```yaml
  ports:
    - "9000:9374"  # Use port 9000 instead
  ```

### Docker Socket Access
- **Symptom**: Cannot connect to Docker
- **Solution**: Verify socket path and permissions
  ```bash
  # Check socket exists
  ls -la /var/run/docker.sock
  
  # Verify container has access
  docker exec ddc ls -la /var/run/docker.sock
  ```

## Next Steps

- [Discord Bot Setup](Discord-Bot-Setup) - Create and configure your Discord bot
- [Configuration Guide](Configuration) - Detailed configuration options
- [Security Guide](Security) - Secure your installation
- [Troubleshooting](Troubleshooting) - Solve common problems 