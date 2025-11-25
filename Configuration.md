# Configuration Guide

DDC uses a hierarchical configuration system with multiple layers for maximum flexibility:

**Priority Order:** Web UI Config Files > Environment Variables > Default Values

This means values configured via the Web UI take precedence over environment variables, which in turn override hardcoded defaults.

## Quick Start Configuration

### Step 1: Access Web UI

1. Navigate to `http://your-server:9374` in your web browser
2. **First-time login:**
   - Username: `admin`
   - Password: `setup`
3. **Change password immediately** after first login

### Step 2: Configure Bot Credentials

1. Go to **Configuration** section in Web UI
2. Enter your **Discord Bot Token** (from [Discord Bot Setup](Discord-Bot-Setup))
3. Enter your **Guild ID** (Discord server ID)
4. Select **Language** (English, German, or French)
5. Set **Timezone** for scheduling features
6. Click **Save**

### Step 3: Add Containers

1. Go to **Container Management** section
2. Click **Add Container**
3. Configure each container:
   - **Container Name**: Exact Docker container name
   - **Display Name**: Name shown in Discord
   - **Allowed Actions**: Select start, stop, restart
   - **Active**: Check to make visible in Discord
   - **Order**: Display order (lower numbers first)
4. Click **Save**

### Step 4: Configure Channels

1. Go to **Channel Configuration** section
2. Add Discord channel IDs where bot should respond
3. Set permissions for each channel
4. Configure auto-refresh settings if desired
5. Click **Save**

## Environment Variables

Environment variables are set in your `docker-compose.yml` or `.env` file.

### Required Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `FLASK_SECRET_KEY` | **REQUIRED** - Session encryption key (64 chars) | Generate with `openssl rand -hex 32` |
| `ENV_FLASK_SECRET_KEY` | Internal reference (auto-set to same value) | Same as `FLASK_SECRET_KEY` |

### Optional Configuration Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `DISCORD_BOT_TOKEN` | None | Discord bot token (can also set via Web UI) |
| `DDC_ADMIN_PASSWORD` | None | Initial web UI password. If not set, use `admin/setup` |
| `TZ` | `Europe/Berlin` | Container timezone for scheduling |

### Docker Socket Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `DOCKER_HOST` | `unix:///var/run/docker.sock` | Docker socket URL |
| `ENV_DOCKER_SOCKET` | `unix:///var/run/docker.sock` | Docker socket path |
| `DOCKER_SOCKET` | `unix:///var/run/docker.sock` | Alternative Docker socket path |

**Note:** Multiple socket variables ensure compatibility across different parts of the application.

### Gunicorn Web Server Settings

Configure the internal web server performance:

| Variable | Default | Description |
|----------|---------|-------------|
| `GUNICORN_WORKERS` | `1` | Worker processes (optimized for low RAM) |
| `GUNICORN_TIMEOUT` | `45` | Request timeout in seconds |
| `GUNICORN_MAX_REQUESTS` | `300` | Requests before worker recycle |
| `GUNICORN_MAX_REQUESTS_JITTER` | `30` | Random jitter for worker recycling |
| `GUNICORN_LOG_LEVEL` | `info` | Log level: `debug`, `info`, `warning`, `error` |

### Discord Bot Advanced Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `DDC_TOKEN_RETRY_INTERVAL` | `60` | Seconds between bot token retry attempts |
| `DDC_TOKEN_MAX_RETRIES` | `0` | Max retries for token validation (0 = infinite) |

### Live Logs Feature Settings

Control the live log streaming feature:

| Variable | Default | Description |
|----------|---------|-------------|
| `DDC_LIVE_LOGS_ENABLED` | `true` | Enable/disable live log streaming |
| `DDC_LIVE_LOGS_TAIL_LINES` | `50` | Initial number of log lines to fetch |
| `DDC_LIVE_LOGS_TIMEOUT` | `120` | Session timeout in seconds |
| `DDC_LIVE_LOGS_REFRESH_INTERVAL` | `5` | Refresh interval in seconds |
| `DDC_LIVE_LOGS_MAX_REFRESHES` | `12` | Maximum number of refreshes per session |
| `DDC_LIVE_LOGS_AUTO_START` | `false` | Auto-start logs on container view |

## Configuration Files

Configuration is stored in JSON files in the `/app/config` directory (mounted as a Docker volume).

### Directory Structure

```
config/
├── config.json                    # Main configuration (consolidated v2.0)
├── admins.json                    # Admin user management
├── mech_state.json                # Mech evolution state
├── server_order.json              # Container display order
├── tasks.json                     # Scheduled tasks
├── update_status.json             # Update notification status
├── containers/                    # Container-specific configurations
│   ├── {container_name}.json     # Individual container settings
│   └── ...
├── channels/                      # Channel-specific permissions
│   ├── {channel_id}.json         # Individual channel config
│   └── ...
├── info/                          # Container info cache
│   ├── {container_name}.json     # Cached container details
│   └── ...
├── progress/                      # Mech evolution progress data
│   └── mech_progress.json
└── tasks/                         # Scheduled task definitions
    └── scheduled_tasks.json
```

**Note**: In v2.0, settings that were previously in separate files (`auth.json`, `web_ui.json`, `docker_settings.json`) are now consolidated into the main `config.json` file for simplified configuration management.

### Main Configuration Files

#### config.json
Main system configuration (managed via Web UI):

```json
{
  "language": "en",
  "timezone": "Europe/Berlin",
  "guild_id": "your_discord_server_id",
  "bot_token": "encrypted_token_here",
  "web_ui_password_hash": "hashed_password"
}
```

**Fields:**
- `language`: Bot language (`en`, `de`, `fr`)
- `timezone`: Timezone string (e.g., `Europe/Berlin`, `America/New_York`)
- `guild_id`: Discord server (guild) ID
- `bot_token`: Encrypted Discord bot token (Fernet encryption with PBKDF2 key derivation)
- `web_ui_password_hash`: Hashed admin password (PBKDF2-SHA256 with 600,000 iterations)
- `docker_socket`: Docker socket path (default: `/var/run/docker.sock`)
- `spam_protection`: Rate limiting and cooldown settings
- `advanced_settings`: Cache durations, timeouts, and performance tuning

**v2.0 Consolidation**: All settings are stored in `config.json`. Previous versions used separate files (`auth.json`, `docker_settings.json`, `web_ui.json`) which are no longer used.

### Container Configuration

Each container is stored in `config/containers/{container_name}.json`:

```json
{
  "name": "container_name",
  "display_name": "My Container",
  "active": true,
  "order": 1,
  "allowed_actions": ["start", "stop", "restart", "status"],
  "info_enabled": true,
  "show_ip": true,
  "custom_ip": "192.168.1.100",
  "custom_port": "8080",
  "custom_text": "Additional info text"
}
```

**Fields:**
- `name`: Docker container name (must match exactly)
- `display_name`: Name shown in Discord
- `active`: Whether container appears in Discord
- `order`: Display order (lower numbers appear first)
- `allowed_actions`: Array of allowed operations
- `info_enabled`: Enable `/info` command for this container
- `show_ip`: Display IP address in info
- `custom_ip`: Override auto-detected IP
- `custom_port`: Port to display in info
- `custom_text`: Additional information text

### Channel Configuration

Each channel is stored in `config/channels/{channel_id}.json`:

```json
{
  "channel_id": "123456789012345678",
  "commands_enabled": ["serverstatus", "control", "info"],
  "auto_refresh_enabled": true,
  "refresh_interval": 5,
  "recreate_on_inactivity": true,
  "inactivity_timeout": 30,
  "spam_protection": {
    "enabled": true,
    "cooldown": 5,
    "max_requests_per_minute": 10
  }
}
```

**Fields:**
- `channel_id`: Discord channel ID
- `commands_enabled`: Array of allowed commands
- `auto_refresh_enabled`: Enable automatic status updates
- `refresh_interval`: Minutes between updates
- `recreate_on_inactivity`: Recreate message if inactive
- `inactivity_timeout`: Minutes before recreating
- `spam_protection`: Rate limiting settings

## Web UI Configuration

All settings are accessible via the Web UI at `http://your-server:9374`.

### System Settings Page

**Location:** Configuration → System Settings

- **Language**: Select bot language (affects Discord UI)
- **Timezone**: Set timezone for scheduling
- **Guild ID**: Discord server ID
- **Bot Token**: Discord bot token (encrypted on save)

### Container Management Page

**Location:** Configuration → Container Management

Add and configure containers:

1. **Add New Container:**
   - Click "Add Container"
   - Fill in container details
   - Select allowed actions
   - Set display order
   - Mark as active

2. **Edit Container:**
   - Click container name
   - Modify settings
   - Save changes

3. **Delete Container:**
   - Click delete icon
   - Confirm deletion

### Channel Configuration Page

**Location:** Configuration → Channel Configuration

Configure Discord channels:

1. **Add Channel:**
   - Enter channel ID
   - Select allowed commands
   - Configure auto-refresh
   - Set spam protection

2. **Edit Channel:**
   - Click channel ID
   - Modify settings
   - Save changes

### Settings Page

**Location:** Settings

- **Change Password**: Update admin password
- **Session Settings**: Configure session timeout
- **Advanced Settings**: Donation key, scheduler debug
- **Security Audit**: View security recommendations

## Advanced Configuration

### Token Encryption

Discord bot tokens are encrypted using industry-standard cryptography:

- **Algorithm**: Fernet (AES-128 CBC mode)
- **Key Derivation**: PBKDF2-HMAC-SHA256
- **Iterations**: 260,000
- **Salt**: Unique per installation

**How it works:**
1. You enter bot token in Web UI
2. Token is encrypted using your admin password
3. Encrypted token is stored in `config.json`
4. Token is decrypted on bot startup

**Security Notes:**
- Never share your admin password
- If you change admin password, bot token must be re-entered
- Encrypted tokens cannot be recovered without the password

### Password Hashing

Admin passwords use PBKDF2-SHA256 hashing:

- **Algorithm**: PBKDF2-SHA256
- **Iterations**: 600,000
- **Salt**: Random per password

### Container Discovery

DDC automatically discovers Docker containers but only shows configured ones:

1. DDC queries Docker API for all containers
2. Only containers in `config/containers/*.json` appear in Discord
3. Containers must be marked `active: true` to be visible
4. Container names must match Docker exactly (case-sensitive)

### Caching Strategy

DDC uses intelligent caching for performance:

- **Container List Cache**: 30 seconds (configurable)
- **Container Status Cache**: Updated on action
- **Background Refresh**: Every 30 seconds
- **Web UI Cache**: Real-time updates

### Configuration Backup

**Backup Command:**
```bash
# Backup entire config directory
tar czf ddc_config_backup_$(date +%Y%m%d).tar.gz config/

# Set secure permissions
chmod 600 ddc_config_backup_*.tar.gz
```

**Restore Command:**
```bash
# Stop container
docker compose down

# Restore config
tar xzf ddc_config_backup_20251124.tar.gz

# Start container
docker compose up -d
```

**Important:** Back up config directory before major updates!

## Configuration Examples

### Example 1: Basic Setup

**docker-compose.yml:**
```yaml
services:
  ddc:
    container_name: ddc
    image: dockerdiscordcontrol/dockerdiscordcontrol:latest
    restart: unless-stopped
    ports:
      - "9374:9374"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ./config:/app/config
    environment:
      - FLASK_SECRET_KEY=${FLASK_SECRET_KEY}
      - DISCORD_BOT_TOKEN=${DISCORD_BOT_TOKEN}
```

**.env file:**
```bash
FLASK_SECRET_KEY=your_64_character_secret_key_here
DISCORD_BOT_TOKEN=your_discord_bot_token_here
```

### Example 2: Advanced Setup with Customization

**docker-compose.yml:**
```yaml
services:
  ddc:
    container_name: ddc
    image: dockerdiscordcontrol/dockerdiscordcontrol:latest
    restart: unless-stopped
    ports:
      - "9374:9374"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ./config:/app/config
      - ./logs:/app/logs
    environment:
      # Required
      - FLASK_SECRET_KEY=${FLASK_SECRET_KEY}

      # Optional bot config
      - DISCORD_BOT_TOKEN=${DISCORD_BOT_TOKEN}
      - DDC_ADMIN_PASSWORD=${DDC_ADMIN_PASSWORD}

      # Timezone
      - TZ=America/New_York

      # Gunicorn optimization
      - GUNICORN_WORKERS=2
      - GUNICORN_TIMEOUT=60
      - GUNICORN_LOG_LEVEL=debug

      # Live logs
      - DDC_LIVE_LOGS_ENABLED=true
      - DDC_LIVE_LOGS_TAIL_LINES=100
```

### Example 3: Unraid Configuration

**In Unraid Docker Template:**

```
Repository: dockerdiscordcontrol/dockerdiscordcontrol:latest
Port: 9374 -> 9374
Volume: /mnt/user/appdata/ddc/config -> /app/config
Volume: /var/run/docker.sock -> /var/run/docker.sock (read-only)

Environment Variables:
FLASK_SECRET_KEY: [your_secret_key]
DDC_ADMIN_PASSWORD: [your_password]
TZ: America/New_York
```

## Troubleshooting Configuration

### Configuration Not Saving

**Problem:** Changes don't persist after restart

**Solutions:**
1. Check volume mount: `/app/config` must be mounted
2. Verify file permissions: `docker exec ddc ls -la /app/config`
3. Check logs: `docker logs ddc`
4. Ensure sufficient disk space

### Bot Token Invalid

**Problem:** "Invalid Discord Bot Token" error

**Solutions:**
1. Regenerate token in Discord Developer Portal
2. Copy token carefully (no spaces)
3. If using Web UI, re-enter token
4. If using env var, check `.env` file format
5. Verify token starts with `MTk` or similar Discord pattern

### Password Reset Not Working

**Problem:** Can't change admin password

**Solutions:**
1. Delete `config/config.json` to reset to defaults
2. Restart container: `docker compose restart`
3. Use `admin/setup` for first login
4. Set `DDC_ADMIN_PASSWORD` environment variable

### Containers Not Appearing

**Problem:** Configured containers don't show in Discord

**Solutions:**
1. Verify container names match Docker exactly
2. Check `active: true` in container config
3. Ensure channel is configured in Web UI
4. Verify bot has permissions in Discord channel
5. Check logs: `docker logs ddc --tail 50`

## Next Steps

- [Web UI Settings](WebUI_Settings) - Detailed Web UI features
- [Security](Security) - Security best practices
- [Troubleshooting](Troubleshooting) - Common issues and solutions
- [Mech System](Mech_System) - Evolution and gamification features
