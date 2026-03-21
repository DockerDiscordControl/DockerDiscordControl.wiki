# Configuration Guide

DDC uses a layered configuration system with three priority tiers:

**Priority Order:** Web UI / Config Files > Environment Variables > Hardcoded Defaults

Values saved via the Web UI (stored in JSON files) take precedence over environment variables, which in turn override hardcoded defaults.

## Quick Start Configuration

### Step 1: Access Web UI

1. Navigate to `http://your-server:9374` in your web browser
2. **First-time login:**
   - Username: `admin`
   - Password: `setup`
3. You will be redirected to the `/setup` page to set your admin password

### Step 2: Configure Bot Credentials

1. Go to the **Configuration** page in the Web UI
2. Enter your **Discord Bot Token** (from [Discord Bot Setup](Discord-Bot-Setup))
3. Enter your **Guild ID** (Discord server ID)
4. Select **Language** (`en`, `de`, or `fr`)
5. Set **Timezone** for scheduling features
6. Click **Save**

### Step 3: Add Containers

1. On the **Configuration** page, the **Container Management** section lists all Docker containers detected on the host
2. Check the **Active** checkbox for each container you want to manage via Discord
3. Set a **Display Name** for each container
4. Select allowed actions per container: **Status**, **Start**, **Stop**, **Restart**
5. Set the **Order** (lower numbers appear first in Discord)
6. Click **Save**

### Step 4: Configure Channels

1. On the **Configuration** page, add Discord channels in two categories:
   - **Status Channels**: read-only channels that show server status (serverstatus command only)
   - **Control Channels**: full-access channels (serverstatus, control, schedule, info commands)
2. For each channel, configure:
   - Channel ID
   - Channel name (label)
   - Auto-refresh and inactivity timeout settings
3. Click **Save**

## Environment Variables

Environment variables are set in your `docker-compose.yml` or `.env` file.

### Required Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `FLASK_SECRET_KEY` | Session encryption key for the web UI. Generate with `openssl rand -hex 32` | 64-character hex string |
| `ENV_FLASK_SECRET_KEY` | Set to the same value as `FLASK_SECRET_KEY` (used by Supervisor) | Same as `FLASK_SECRET_KEY` |

### Optional Configuration Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `DISCORD_BOT_TOKEN` | None | Discord bot token (can also be set via Web UI; Web UI value takes precedence) |
| `DDC_ADMIN_PASSWORD` | None | Sets the initial web UI password on first run. Only applied when no password hash is configured or the current hash matches the old default `admin` |
| `TZ` | `Europe/Berlin` | Container timezone, used by the bot for scheduling and log timestamps |

### Docker Socket Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `DOCKER_HOST` | `unix:///var/run/docker.sock` | Docker daemon URL |
| `ENV_DOCKER_SOCKET` | `unix:///var/run/docker.sock` | Docker socket path (used in web UI) |
| `DOCKER_SOCKET` | `unix:///var/run/docker.sock` | Alternative Docker socket path |

### Web Server Settings

Production uses **Waitress** (not Gunicorn). The `run.py` entry point starts Waitress with 4 threads on port 9374. Development scripts use **Gunicorn** with gevent workers.

The Waitress configuration is hardcoded in `run.py` -- there are no environment variables for tuning it. Gunicorn is only used in the development `scripts/start.sh` and `scripts/start_webui.sh`.

| Variable | Default | Description |
|----------|---------|-------------|
| `DDC_WEB_PORT` | `5000` | Internal web server port (used by `app/web_ui.py` for the Flask dev server; production Waitress always binds to 9374) |

### Discord Bot Retry Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `DDC_TOKEN_RETRY_INTERVAL` | `60` | Seconds between bot token retry attempts |
| `DDC_TOKEN_MAX_RETRIES` | `0` | Max retries for token validation (0 = infinite) |

### Live Logs Feature Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `DDC_LIVE_LOGS_ENABLED` | `true` | Enable/disable live log streaming |
| `DDC_LIVE_LOGS_TAIL_LINES` | `50` | Initial number of log lines to fetch |
| `DDC_LIVE_LOGS_TIMEOUT` | `120` | Session timeout in seconds |
| `DDC_LIVE_LOGS_REFRESH_INTERVAL` | `5` | Refresh interval in seconds |
| `DDC_LIVE_LOGS_MAX_REFRESHES` | `12` | Maximum number of refreshes per session |
| `DDC_LIVE_LOGS_AUTO_START` | `false` | Auto-start logs on container view |

### Advanced / Performance Tuning Settings

These can be set as environment variables or configured in the Web UI under **Advanced Settings** (stored in `advanced_settings` inside `web_config.json`). The Web UI value takes precedence over the environment variable.

| Variable | Default | Description |
|----------|---------|-------------|
| `DDC_DOCKER_CACHE_DURATION` | `30` | Container list cache TTL in seconds |
| `DDC_DOCKER_QUERY_COOLDOWN` | `2` | Minimum seconds between Docker API requests |
| `DDC_DOCKER_MAX_CACHE_AGE` | `300` | Maximum age for container data before forced update (seconds) |
| `DDC_ENABLE_BACKGROUND_REFRESH` | `true` | Enable background container status refresh |
| `DDC_BACKGROUND_REFRESH_INTERVAL` | `30` | Background refresh interval in seconds |
| `DDC_BACKGROUND_REFRESH_LIMIT` | `50` | Maximum containers to refresh per cycle |
| `DDC_BACKGROUND_REFRESH_TIMEOUT` | `30` | Timeout per background refresh cycle (seconds) |
| `DDC_MAX_CONTAINERS_DISPLAY` | `100` | Maximum containers shown in the UI |
| `DDC_SCHEDULER_CHECK_INTERVAL` | `120` | Scheduler check interval in seconds |
| `DDC_MAX_CONCURRENT_TASKS` | `3` | Maximum concurrent scheduled tasks |
| `DDC_TASK_BATCH_SIZE` | `5` | Tasks processed per scheduler batch |
| `DDC_FAST_STATS_TIMEOUT` | `10` | Timeout for fast Docker stats queries (seconds) |
| `DDC_SLOW_STATS_TIMEOUT` | `30` | Timeout for slow Docker stats queries (seconds) |
| `DDC_CONTAINER_LIST_TIMEOUT` | `15` | Timeout for Docker container list queries (seconds) |

### Internal / Debug Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `DDC_DISABLE_GC_FREEZE` | `false` | Disable GC freeze optimization at startup |
| `DDC_CONFIG_DIR` | `/app/config` | Override config directory path |
| `DDC_SCHEDULER_CONFIG_DIR` | (project root `/config`) | Override scheduler config directory |
| `DDC_PROGRESS_DATA_DIR` | `config/progress` | Override mech progress data directory |
| `DDC_PROGRESS_MEMBER_COUNT_PATH` | (auto) | Override member count data file path |
| `DDC_LOG_LEVEL` | (not set) | Override log level for tests |
| `HOST_IP` / `UNRAID_IP` / `SERVER_IP` | None | Host IP for port diagnostics |

## Configuration Files

Configuration is stored in JSON files in the `/app/config` directory (mounted as a Docker volume).

### Directory Structure

```
config/
├── config.json                    # Main configuration (system settings, auth, heartbeat)
├── auth.json                      # Bot token and encryption flag
├── web_ui.json                    # Web UI settings (password hash, session timeout)
├── docker_settings.json           # Docker socket path and API settings
├── server_order.json              # Container display order list
├── tasks.json                     # Scheduled tasks
├── admins.json                    # Discord admin user IDs
├── mech_state.json                # Mech display state per channel
├── evolution_mode.json            # Mech evolution mode settings
├── update_status.json             # Update notification status
├── containers/                    # Container-specific configurations
│   ├── {container_name}.json     # One file per managed container
│   └── ...
├── channels/                      # Channel-specific configurations
│   ├── default.json              # Default channel permission template
│   ├── {channel_id}.json         # One file per configured Discord channel
│   └── ...
├── info/                          # (Created by Dockerfile, reserved for container info cache)
├── progress/                      # Mech evolution progress data
│   ├── events.jsonl              # Global append-only event log
│   ├── config.json               # Progress service config (bins, requirements, decay)
│   ├── member_count.json         # Cached status-channel member count
│   └── snapshots/                # Consolidated state per mech
│       └── {mech_id}.json
└── tasks/                         # (Created by Dockerfile, reserved for task data)
```

### Modular Configuration System

DDC uses a **modular configuration** architecture. On startup, the `ConfigLoaderService` checks whether "real modular" files exist (individual files in `channels/` and `containers/` directories). If they do, it loads from those files. If not, it falls back to a "virtual modular" mode that reads from legacy single-file configs (`bot_config.json`, `docker_config.json`, `web_config.json`, `channels_config.json`).

**Migration is automatic.** When DDC starts and detects legacy files without a real modular structure, the `ConfigMigrationService` performs an automatic migration:

1. Creates a backup of all JSON files in a timestamped `backup_*` directory
2. Splits legacy files into the modular structure
3. Removes legacy files after successful migration

Legacy files that are cleaned up after migration: `bot_config.json`, `docker_config.json`, `web_config.json`, `channels_config.json`, `heartbeat.json`.

### Main Configuration File: config.json

The main `config.json` stores system-level settings:

```json
{
  "language": "en",
  "timezone": "Europe/Berlin",
  "guild_id": "123456789012345678",
  "bot_token": "encrypted_token_string",
  "web_ui_password_hash": "pbkdf2:sha256:600000$salt$hash",
  "heartbeat": {
    "enabled": false,
    "ping_url": "",
    "interval": 5
  },
  "channel_permissions": { ... },
  "system_logs": {
    "level": "INFO",
    "max_file_size_mb": 10,
    "backup_count": 5,
    "enable_debug": false
  }
}
```

**Key fields:**
- `language`: Bot language (`en`, `de`, `fr`). Default: `en`
- `timezone`: Timezone string (e.g., `Europe/Berlin`). Default: `UTC`
- `guild_id`: Discord server (guild) ID
- `bot_token`: Encrypted Discord bot token (see [Token Encryption](#token-encryption))
- `web_ui_password_hash`: Hashed admin password (see [Password Hashing](#password-hashing))
- `heartbeat`: Status Watchdog configuration (external ping URL for uptime monitoring)
- `channel_permissions`: Denormalized copy of channel configs (kept in sync by `ChannelConfigService`)

**Critical field protection:** When saving, `config_service.py` merges with the existing file to prevent accidental loss of `bot_token`, `guild_id`, and `encrypted_bot_token`.

### auth.json

Stores bot token and encryption flag (created during migration):

```json
{
  "bot_token": "encrypted_token_string",
  "encryption_enabled": true
}
```

### web_ui.json

Stores Web UI authentication and session settings:

```json
{
  "web_ui_user": "admin",
  "web_ui_password_hash": "pbkdf2:sha256:600000$salt$hash",
  "admin_enabled": true,
  "session_timeout": 3600,
  "donation_disable_key": "",
  "scheduler_debug_mode": false
}
```

### docker_settings.json

Stores Docker connection and behavior settings:

```json
{
  "docker_socket_path": "/var/run/docker.sock",
  "container_command_cooldown": 5,
  "docker_api_timeout": 30,
  "max_log_lines": 50
}
```

### Container Configuration

Each container is stored in `config/containers/{container_name}.json`:

```json
{
  "docker_name": "my_container",
  "name": "my_container",
  "container_name": "my_container",
  "display_name": "My Container",
  "active": true,
  "order": 1,
  "allowed_actions": ["status", "start", "stop", "restart"],
  "allow_detailed_status": true,
  "enabled": false,
  "show_ip": false,
  "custom_ip": "",
  "custom_port": "",
  "custom_text": "",
  "protected_enabled": false,
  "protected_content": "",
  "protected_password": ""
}
```

**Fields:**
- `docker_name` / `name` / `container_name`: Docker container name (must match exactly, case-sensitive). All three fields are kept for compatibility
- `display_name`: Name shown in Discord
- `active`: Whether container appears in Discord. **Only active containers are loaded by the bot**
- `order`: Display order (lower numbers appear first; default 999)
- `allowed_actions`: Array of permitted operations: `status`, `start`, `stop`, `restart`
- `allow_detailed_status`: Enable detailed status view (default: `true`)
- `enabled`: Enable the `/info` command for this container
- `show_ip`: Show IP address in info display
- `custom_ip`: Override auto-detected IP
- `custom_port`: Port to display in info
- `custom_text`: Additional information text
- `protected_enabled`: Enable password-protected info section
- `protected_content`: Content visible only after password entry (max 250 chars)
- `protected_password`: Password for protected content (max 60 chars)

### Channel Configuration

Each channel is stored in `config/channels/{channel_id}.json`:

```json
{
  "channel_id": "123456789012345678",
  "name": "my-status-channel",
  "commands": {
    "serverstatus": true,
    "ss": true,
    "control": false,
    "schedule": false,
    "info": false
  },
  "post_initial": false,
  "enable_auto_refresh": true,
  "update_interval_minutes": 10,
  "recreate_messages_on_inactivity": true,
  "inactivity_timeout_minutes": 10
}
```

**Fields:**
- `channel_id`: Discord channel ID (17-19 digit number)
- `name`: Human-readable channel label
- `commands`: Object controlling which slash commands are enabled in this channel
  - `serverstatus` / `ss`: Show server status overview
  - `control`: Allow container start/stop/restart
  - `schedule`: Allow scheduled task management
  - `info`: Allow container info command
- `post_initial`: Post a status message immediately when the bot starts
- `enable_auto_refresh`: Automatically refresh the status message
- `update_interval_minutes`: Minutes between auto-refresh updates
- `recreate_messages_on_inactivity`: Recreate the status message if it becomes inactive
- `inactivity_timeout_minutes`: Minutes of inactivity before recreating

**Channel types in the Web UI:**
- **Status Channels**: `serverstatus` and `ss` enabled; `control`, `schedule`, `info` disabled
- **Control Channels**: All commands enabled

**Default channel permissions** (from `channels/default.json` or hardcoded defaults):

```json
{
  "commands": {
    "serverstatus": true,
    "command": false,
    "control": false,
    "schedule": false
  },
  "post_initial": false,
  "update_interval_minutes": 10,
  "inactivity_timeout_minutes": 10,
  "enable_auto_refresh": true,
  "recreate_messages_on_inactivity": true
}
```

### admins.json

Stores Discord user IDs that have admin privileges for bot commands:

```json
{
  "admin_user_ids": ["123456789012345678"]
}
```

### tasks.json

Stores scheduled tasks (start/stop/restart on a schedule):

```json
[
  {
    "id": "task_uuid",
    "container_name": "my_container",
    "action": "restart",
    "cycle": "daily",
    "time": "03:00",
    "enabled": true
  }
]
```

### server_order.json

Stores the display order of containers:

```json
{
  "server_order": ["container_a", "container_b", "container_c"]
}
```

## Web UI Configuration

All settings are accessible via the Web UI at `http://your-server:9374`.

### Configuration Page

The main configuration page contains:

1. **Bot Credentials**: Language, timezone, guild ID, bot token
2. **Status Watchdog (Heartbeat)**: External ping URL for uptime monitoring services
3. **Container Management**: Table of all Docker containers with active toggle, display name, allowed actions, order, and info settings
4. **Status Channels**: Configure read-only Discord channels for server status
5. **Control Channels**: Configure full-access Discord channels
6. **Scheduled Tasks**: Create and manage automated container actions
7. **Advanced Settings**: Performance tuning (cache durations, timeouts, refresh intervals)
8. **Donation Settings**: Donation key to disable donation prompts

### Settings Page

**Location:** Settings (gear icon)

- **Change Password**: Update admin password (hashed with PBKDF2-SHA256, 600,000 iterations)
- **Session Settings**: Configure session timeout
- **Advanced Settings**: Donation key, scheduler debug mode
- **Security Audit**: View security recommendations (checks Flask secret key, password strength, etc.)

## Advanced Configuration

### Token Encryption

Discord bot tokens are encrypted at rest using industry-standard cryptography:

- **Algorithm**: Fernet (AES-128 in CBC mode with HMAC-SHA256 authentication)
- **Key Derivation**: PBKDF2-HMAC-SHA256
- **Iterations**: 600,000
- **Salt**: Static per-installation salt (`ddc-salt-for-token-encryption-key-v1`)

**How it works:**
1. You enter the bot token in the Web UI
2. The token is encrypted using a key derived from your admin password hash
3. The encrypted token is stored in `config.json` (and `auth.json`)
4. On bot startup, the token is decrypted using the stored password hash

**Important:** If you change your admin password, the bot token must be re-entered because the encryption key is derived from the password hash.

### Password Hashing

Admin passwords are hashed using Werkzeug's `generate_password_hash` with:

- **Algorithm**: PBKDF2-SHA256
- **Iterations**: 600,000
- **Salt**: Random per password
- **Format**: `pbkdf2:sha256:600000$<salt>$<hash>`

The hash is explicitly set with `method="pbkdf2:sha256:600000"` in all code paths (`main_routes.py`, `web_helpers.py`, `reset_password.py`).

### Container Discovery

DDC queries the Docker API for all containers but only shows configured ones:

1. DDC queries the Docker API via the mounted socket for all containers
2. Only containers with a file in `config/containers/` **and** `active: true` appear in Discord
3. Container names must match Docker exactly (case-sensitive)
4. If Docker is unreachable, the Web UI falls back to a synthetic container list built from config files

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

**Important:** Back up the config directory before major updates. DDC automatically creates backups in timestamped `backup_*` subdirectories during migrations.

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
      - ENV_FLASK_SECRET_KEY=${FLASK_SECRET_KEY}
```

**.env file:**
```bash
FLASK_SECRET_KEY=your_64_character_secret_key_here
```

### Example 2: Advanced Setup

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
      - ENV_FLASK_SECRET_KEY=${FLASK_SECRET_KEY}

      # Docker socket
      - DOCKER_HOST=unix:///var/run/docker.sock
      - ENV_DOCKER_SOCKET=unix:///var/run/docker.sock
      - DOCKER_SOCKET=unix:///var/run/docker.sock

      # Optional bot config
      - DISCORD_BOT_TOKEN=${DISCORD_BOT_TOKEN}
      - DDC_ADMIN_PASSWORD=${DDC_ADMIN_PASSWORD}

      # Timezone
      - TZ=America/New_York
    security_opt:
      - no-new-privileges:true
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
ENV_FLASK_SECRET_KEY: [same_secret_key]
DDC_ADMIN_PASSWORD: [your_password]
TZ: America/New_York
```

## Troubleshooting Configuration

### Configuration Not Saving

**Problem:** Changes don't persist after restart

**Solutions:**
1. Check volume mount: `/app/config` must be mounted to a persistent host path
2. Verify file permissions: `docker exec ddc ls -la /app/config`
3. Check logs: `docker logs ddc`
4. Ensure sufficient disk space

### Bot Token Invalid

**Problem:** "Invalid Discord Bot Token" error

**Solutions:**
1. Regenerate token in Discord Developer Portal
2. Copy token carefully (no spaces)
3. Re-enter the token via the Web UI (the token is re-encrypted on each save)
4. If you recently changed your admin password, the token must be re-entered
5. Check logs for decryption errors: `docker logs ddc | grep -i token`

### Password Reset

**Problem:** Cannot access the Web UI

**Solutions:**
1. Set `DDC_ADMIN_PASSWORD` environment variable and restart the container
2. Use the reset script inside the container: `docker exec ddc python3 scripts/reset_password.py`
3. Delete `config/config.json` and `config/web_ui.json` to reset to setup mode, then restart and use `admin/setup`

### Containers Not Appearing

**Problem:** Configured containers don't show in Discord

**Solutions:**
1. Verify container names match Docker exactly (case-sensitive)
2. Check that `active` is set to `true` in the container's JSON file
3. Ensure at least one channel is configured in the Web UI
4. Verify the bot has permissions in the Discord channel
5. Check logs: `docker logs ddc --tail 50`

## Next Steps

- [Web UI Settings](WebUI_Settings) - Detailed Web UI features
- [Security](Security) - Security best practices
- [Troubleshooting](Troubleshooting) - Common issues and solutions
- [Mech System](Mech_System) - Evolution and gamification features
