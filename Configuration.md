# Configuration Guide

DDC is configured in the Web UI. Everything you save there ends up as JSON files in `/app/config`. A few settings exist only as environment variables (TLS, reverse proxy, port, session timeout, PUID/PGID).

**Which value wins:**

- **Advanced Settings** (cache, refresh, scheduler, live logs, Docker timeouts): Web UI value > environment variable > built-in default.
- **Bot token:** the `DISCORD_BOT_TOKEN` environment variable > the token saved in the Web UI.
- **Translation API key:** the environment variable (default name `TRANSLATION_API_KEY`) > the key saved in the Web UI.
- **Timezone:** the timezone set in the Web UI > `TZ`.

## Quick Start Configuration

### Step 1: Access Web UI

1. Navigate to `http://your-server:9374` in your web browser (with `DDC_TLS_MODE=self-signed`: `https://your-server:9374`, and accept the certificate once)
2. **First-time login** (only while no password is set):
   - Username: `admin`
   - Password: `setup`
3. You will be redirected to the `/setup` page to set your admin password (at least 12 characters)

If you set `DDC_ADMIN_PASSWORD` before the first start, that password is used instead and the setup login is not needed.

### Step 2: Configure Bot Credentials

The settings sit on five tabs: **Discord**, **Containers**, **Automation**, **System** and **Logs**. One **Save** button saves all tabs.

1. **Discord** tab: enter your **Discord Bot Token** (from [Discord Bot Setup](Discord-Bot-Setup)) and your **Guild ID** (Discord server ID)
2. **System** tab: choose the **Bot language** (Discord messages) and the **Panel language** (Web UI). 40 languages are available. The panel language switches immediately.
3. **System** tab: set the **Timezone** for scheduling features
4. Click **Save**

### Step 3: Add Containers

1. The **Containers** tab lists all Docker containers detected on the host (with a search box)
2. Check **Active** for each container you want to manage via Discord
3. Set a **Display Name** for each container
4. Select allowed actions per container: **Status**, **Start**, **Stop**, **Restart**
5. Arrange the order with the move up/down buttons. The top row appears first in Discord.
6. Click **Save**

Use the bar above the table to give a whole container group the same permissions in one step. Groups are edited in a dialog (the **+** beside the group picker).

### Step 4: Configure Channels

1. On the **Discord** tab, add Discord channels in two tables:
   - **Status Channels**: `/serverstatus` and `/ss`
   - **Control Channels**: control, scheduled tasks and `/info`. `/serverstatus` and `/ss` are **refused** in control channels. Use a separate status channel for them.
2. For each channel, configure:
   - Channel ID (17-19 digits)
   - Channel name (label)
   - Auto-refresh and inactivity timeout settings (minutes)
   - **Player joins** *(v3.1)*: announce here who joins a game server (see [Info Display and Player Counts](Info-Display-and-Player-Counts#player-join-notices))
3. Click **Save**

## Environment Variables

Environment variables are set in your `docker-compose.yml` or `.env` file (or the Unraid template). None of them is required.

### Common Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `FLASK_SECRET_KEY` | (generated) | Session signing key. If unset or a known placeholder, DDC generates one once and keeps it in `config/.flask_secret_key`, so sessions survive restarts. Generate your own with `openssl rand -hex 32` if you prefer. |
| `DISCORD_BOT_TOKEN` | None | Discord bot token. **If set, it wins over the token saved in the Web UI.** |
| `DDC_ADMIN_PASSWORD` | None | Web UI password. Applied at the first start, and again whenever you give it a **new** value - that is how a forgotten password is reset. The same value never overrides a password changed in the panel (DDC keeps a salted hash of the last value it applied). Shorter than 12 characters is accepted with a warning. See [Password Reset](#password-reset). |
| `TZ` | `Europe/Berlin` | Container timezone (log timestamps, and the fallback when no timezone is set in the Web UI) |
| `PUID` / `PGID` | `1000` / `1000` | User and group DDC drops to after fixing volume permissions. Unraid: `99` / `100`. Do **not** use `--user`: without the root start phase the Docker allowlist proxy cannot run. |

### Web Server and Security

| Variable | Default | Description |
|----------|---------|-------------|
| `DDC_WEB_PORT` | `9374` | Web UI port inside the container (also used by the healthcheck). Only needed with host networking when 9374 is taken. With bridge networking, change the host port mapping instead. |
| `DDC_WAITRESS_THREADS` | max(4, min(8, CPU count)) | Waitress thread pool size, clamped to 2-16 |
| `DDC_SESSION_IDLE_TIMEOUT` | `1800` | Seconds of inactivity before a Web UI session is cleared (minimum 60) |
| `DDC_TLS_MODE` | `off` | `off` = plain HTTP. `proxy` = TLS ends at your reverse proxy: needs `DDC_TRUSTED_PROXIES` (DDC refuses to start without it), and requests that did not arrive over HTTPS are refused except `/health`. `self-signed` = DDC serves HTTPS itself with a certificate in `config/tls/`. Any other value stops DDC from starting. |
| `DDC_TRUSTED_PROXIES` | (none) | Comma-separated addresses or CIDR ranges of your reverse proxy. DDC ignores `X-Forwarded-*` headers from any other peer. Without this setting the action log shows the proxy's address. |
| `DDC_TLS_HOSTNAMES` | (none) | Extra names/IPs for the self-signed certificate, comma-separated |

Production serves the Web UI with **Waitress**. With `DDC_TLS_MODE=self-signed` it uses werkzeug's TLS server instead, because Waitress cannot terminate TLS. Gunicorn is only used by the development scripts `scripts/start.sh` and `scripts/start_webui.sh`.

### Docker Access

The image sets `DOCKER_HOST=unix:///run/ddc-proxy/docker.sock`. At startup the entrypoint starts the Docker **allowlist proxy** on that socket and points `DOCKER_HOST` at it. That happens even if you set `DOCKER_HOST` yourself, so there is nothing to configure.

Only a container started with `--user` has no root phase and no proxy. DDC then falls back to the raw socket and logs a warning.

The v2.x setting `docker_socket_path` is no longer used. A non-default value is reported once in the log. `ENV_DOCKER_SOCKET` and `DOCKER_SOCKET` have no effect.

### Discord Bot Retry Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `DDC_TOKEN_RETRY_INTERVAL` | `60` | Seconds between bot token retry attempts |
| `DDC_TOKEN_MAX_RETRIES` | `0` | Max retries for token validation (0 = infinite) |

### Advanced / Performance Tuning Settings

These can be set as environment variables or in the Web UI under **Advanced Settings** (button on the System tab). Panel values are stored in `advanced_settings` inside `config.json`, and a value set in the Web UI takes precedence over the environment variable. The **Panel** column is the range the dialog accepts; settings marked **restart** carry the restart icon in the dialog and take effect after a restart, the others at once.

| Variable | Default | Panel | Description |
|----------|---------|-------|-------------|
| `DDC_DOCKER_CACHE_DURATION` | `30` | 10-300, restart | **Status update loop interval (s).** The one beat that fetches container states for the overviews, player counts, join notices and the [watchdog](Container-Watchdog); a channel with a shorter auto-refresh interval makes it faster. The status cache stays valid for 2.5× this value. See [Performance and Architecture](Performance-and-Architecture#one-beat-for-everything-that-asks-docker). |
| `DDC_DOCKER_QUERY_COOLDOWN` | `2` | 0-60, restart | Minimum seconds between Docker API calls for the same container |
| `DDC_DOCKER_MAX_CACHE_AGE` | `300` | 1-7200, restart | Maximum age of cached container data before a forced refresh (seconds) |
| `DDC_ENABLE_BACKGROUND_REFRESH` | `true` | switch, restart | Refresh the web panel's container list in the background |
| `DDC_BACKGROUND_REFRESH_INTERVAL` | `30` | 30-3600, restart | Seconds between refreshes of the web panel's container list. Since v3.1 only while the panel is used: five minutes after the last page, it stops asking Docker. |
| `DDC_BACKGROUND_REFRESH_LIMIT` | `50` | 1-1000, restart | Maximum containers per background refresh |
| `DDC_BACKGROUND_REFRESH_TIMEOUT` | `30` | 5-300, restart | Timeout per background refresh (seconds) |
| `DDC_MAX_CONTAINERS_DISPLAY` | `100` | 1-500, restart | Maximum containers shown in the Web UI |
| `DDC_SCHEDULER_CHECK_INTERVAL` | `60` | 1-300, restart | Scheduler check interval in seconds |
| `DDC_MAX_CONCURRENT_TASKS` | `3` | 1-50, restart | Maximum concurrent scheduled tasks |
| `DDC_TASK_BATCH_SIZE` | `5` | 1-100, restart | Tasks processed per scheduler batch |
| `DDC_FAST_STATS_TIMEOUT` | `45` | 1-60 | Timeout for fast Docker stats queries (seconds). The dialog suggests 10. |
| `DDC_SLOW_STATS_TIMEOUT` | `60` | 1-300 | Timeout for slow Docker stats queries (seconds). The dialog suggests 30. |
| `DDC_CONTAINER_LIST_TIMEOUT` | `30` | 1-120 | Timeout for Docker container list queries (seconds). The dialog suggests 15. |
| `DDC_LIVE_LOGS_ENABLED` | `true` | switch | The 📋 button in a container's info panel (control channels), which opens its log lines privately |
| `DDC_LIVE_LOGS_TAIL_LINES` | `50` | 10-200 | Log lines fetched for the panel. Since v3.1.1 it shows as many of them as fit into up to 4000 characters, with the time as HH:MM:SS in the panel's time zone. |
| `DDC_LIVE_LOGS_TIMEOUT` | `120` | 30-600 | Seconds the log panel stays after its last use, then it is deleted. *(v3.1.1: until then the setting had no effect.)* |
| `DDC_LIVE_LOGS_REFRESH_INTERVAL` | `5` | 1-30 | Seconds between live updates (▶️) |
| `DDC_LIVE_LOGS_MAX_REFRESHES` | `12` | 1-100 | Live updates per ▶️ press. *(v3.1.1)* They also end early enough for the panel to be deleted after its timeout: Discord lets DDC edit and delete a private panel for 15 minutes after a press. |
| `DDC_LIVE_LOGS_AUTO_START` | `false` | switch | Start the live updates as soon as 📋 opens the panel |

*(v3.1.1)* The log panel also has a 📥 button: it sends the last 5000 lines as a `.log` file, privately to whoever pressed it.

The following are read the same way (config first, then environment) but have no field in the dialog:

| Variable | Default | Description |
|----------|---------|-------------|
| `DDC_ENABLE_OPENGSQ` | `true` | Global switch for game-server player-count queries. The per-container **Players** checkbox is the real opt-in and defaults to off. |
| `DDC_FAST_INFO_TIMEOUT` | `45` | Timeout for fast container info queries (seconds) |
| `DDC_SLOW_INFO_TIMEOUT` | `60` | Timeout for slow container info queries (seconds) |
| `DDC_MAX_CACHED_CONTAINERS` | `100` | Maximum containers kept in the status cache |
| `DDC_CACHE_CLEANUP_INTERVAL` | `300` | Cache cleanup interval (seconds) |
| `DDC_MECH_DECAY_INTERVAL` | `30` | Mech decay background interval (seconds) |

### Internal / Debug Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `DDC_DISABLE_GC_FREEZE` | `false` | Disable GC freeze optimization at startup |
| `DDC_ENABLE_GEVENT` | off | Re-enable gevent monkey-patching (only for legacy gunicorn dev workers) |
| `DDC_ENABLE_MECH_DECAY` | `true` | Set to `false` to disable the mech decay background task |
| `DDC_ANIM_DISK_LIMIT_MB` | `200` | Disk cap for cached mech animations (MB). `0` disables eviction. |
| `DDC_CONFIG_DIR` | `/app/config` | Override config directory path |
| `DDC_SCHEDULER_CONFIG_DIR` | (config directory) | Override the directory holding `tasks.json` |
| `DDC_PROGRESS_DATA_DIR` | `config/progress` | Override mech progress data directory |
| `DDC_PROGRESS_MEMBER_COUNT_PATH` | (auto) | Override member count data file path |
| `DDC_LOG_LEVEL` | (not set) | Used by the test suite only |
| `HOST_IP` / `UNRAID_IP` / `SERVER_IP` | None | Host IP for port diagnostics |
| `TRANSLATION_API_KEY` | None | API key for channel translation. Wins over the key saved in the Web UI. The variable name itself is configurable (`api_key_env`). |

## Configuration Files

Configuration is stored in JSON files in the `/app/config` directory (mounted as a Docker volume).

### Directory Structure

```
config/
├── config.json                    # Main settings (token, guild, language, timezone, password hash,
│                                  #   heartbeat, advanced settings, copy of channel permissions)
├── config.json.bak                # Previous config.json, written before every save
├── .flask_secret_key              # Generated session key (if FLASK_SECRET_KEY is not set)
├── two_factor.json                # 2FA secret, recovery codes, trusted devices (mode 0600)
├── tasks.json                     # Scheduled tasks
├── groups.json                    # Container groups
├── auto_actions.json              # Auto-action rules, watchdog rules, alarm webhook
├── auto_actions_state.json        # Auto-action run state
├── message_lifetimes.json         # DDC's public notices and when they expire (see Message Lifetimes)
├── private_panels.json            # Open private panels, so a restart can still delete them (v3.1)
├── query_support.json             # Which containers answer a player query (v3.1)
├── image_updates_reported.json    # Newer images already reported by the watchdog
├── tasks_upgrade_state.json       # One-time pass that paused long-dead tasks after an upgrade
├── watchdog_state.json            # Last known container states (survives restarts)
├── watchdog_maintenance.json      # Running maintenance pauses
├── channel_translations.json      # Channel translation pairs and provider settings
├── .translation_key               # Key that encrypts the stored translation API key
├── channels_config.json           # Spam protection settings (spam_protection)
├── admins.json                    # Discord admin user IDs, notes, per-admin containers
├── server_order.json              # Container display order list
├── mech_state.json                # Mech display state
├── evolution_mode.json            # Mech evolution mode / difficulty
├── update_status.json             # Update notification status
├── containers/                    # One file per container
│   └── {container_name}.json
├── channels/                      # One file per configured Discord channel
│   ├── default.json               # Default channel permission template (from migration)
│   └── {channel_id}.json
├── progress/                      # Mech evolution progress data
│   ├── events.jsonl               # Global append-only event log
│   ├── config.json                # Progress service config
│   ├── member_count.json          # Cached status-channel member count
│   ├── last_seq.txt               # Last event number
│   ├── release_gifts_checked.json # Releases whose power gift was handled
│   └── snapshots/{mech_id}.json   # Consolidated state per mech
├── mech/                          # Optional own copies of mech files (e.g. decay.json)
├── tls/                           # ddc.crt / ddc.key with DDC_TLS_MODE=self-signed
├── backups/                       # Configs replaced by a restore (last 5)
├── info/                          # Created by the Dockerfile, not used by the code
└── tasks/                         # Created by the Dockerfile, not used by the code
```

Files ending in `.lock` (for example `tasks.json.lock`) belong to the file next to them: DDC locks it while writing. Backups leave them out.

### Legacy Files and Migration

DDC migrates older layouts automatically at startup:

1. **v1 single files → modular layout.** If `bot_config.json`, `docker_config.json` or `channels_config.json` exist, their modular targets are not yet filled and the marker `.modular_migration_complete` is missing, DDC first backs up all JSON files into a timestamped `backup_*` directory. It then splits them into `config.json`, `containers/*.json` and `channels/*.json` and removes `bot_config.json`, `docker_config.json`, `web_config.json`, `channels_config.json` and `heartbeat.json`.
2. **Modular settings files → config.json.** `auth.json`, `web_ui.json` and `docker_settings.json` from the v2.0 migration are folded into `config.json` once, after a backup. They are then renamed to `*.folded-<timestamp>`, and the marker `.legacy_settings_folded` keeps this step from running twice. From then on `config.json` is the only settings file.

`channels_config.json` can reappear after migration: v3.0 stores the spam protection settings in it.

### Main Configuration File: config.json

```json
{
  "language": "en",
  "ui_language": "en",
  "timezone": "Europe/Berlin",
  "guild_id": "123456789012345678",
  "bot_token": "encrypted_token_string",
  "web_ui_password_hash": "pbkdf2:sha256:600000$salt$hash",
  "heartbeat": {
    "enabled": false,
    "ping_url": "",
    "interval": 5
  },
  "advanced_settings": { "DDC_DOCKER_CACHE_DURATION": "30" },
  "debug_level_enabled": false,
  "channel_permissions": { ... }
}
```

**Key fields:**
- `language`: Bot language. One of 40 codes, unknown codes fall back to `en`. Default: `en`
- `ui_language`: Web UI language. Default: `en`
- `timezone`: Timezone string (e.g., `Europe/Berlin`). Default when unset: `UTC`
- `guild_id`: Discord server (guild) ID
- `bot_token`: Encrypted Discord bot token (see [Token Encryption](#token-encryption))
- `web_ui_password_hash`: Hashed admin password (see [Password Hashing](#password-hashing))
- `heartbeat`: Status Watchdog (external ping URL). Only `https://` URLs are accepted. Interval 1-60 minutes, default 5.
- `advanced_settings`: Values from the Advanced Settings dialog
- `debug_level_enabled`: The debug switch on the Logs tab
- `donation_disable_key`: Key that disables donation prompts (Advanced Settings dialog)
- `channel_permissions`: Denormalized copy of the channel configs (kept in sync by `ChannelConfigService`)

**Critical field protection:** each save merges with the existing file so that a partial save cannot erase `bot_token`, `guild_id`, `encrypted_bot_token`, `web_ui_password_hash` or `channel_permissions`. The previous file is kept as `config.json.bak`. A `config.json` that exists but cannot be read (broken JSON, wrong owner) is never written over: the save is refused with a message to repair or remove the file first. The same holds for `admins.json`.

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
  "query_enabled": false,
  "query_protocol": "source",
  "query_host": "",
  "query_port": 0,
  "query_token": "",
  "announce_joins": true,
  "info": {
    "enabled": false,
    "show_ip": false,
    "custom_ip": "",
    "custom_port": "",
    "custom_text": "",
    "protected_enabled": false,
    "protected_content": "",
    "protected_password": ""
  }
}
```

**Fields:**
- `docker_name` / `name` / `container_name`: Docker container name (must match exactly, case-sensitive). All three fields are kept for compatibility
- `display_name`: Name shown in Discord
- `active`: Whether the container appears in Discord. A file without `active` counts as active, `false` hides it
- `order`: Display order (lower numbers appear first; default 999). Set from the row position in the table
- `allowed_actions`: Array of permitted operations: `status`, `start`, `stop`, `restart`. An empty selection is saved as `["status"]`
- `allow_detailed_status`: Enable detailed status view (default: `true`)
- `query_*`: Game-server player count (opt-in per container). The port is `0` for auto-discovery or 1-65535; a port outside that range is refused on save, with the container and the value named. An empty host means the container's own address
- `announce_joins` *(v3.1)*: announce player joins for this game server (default `true`). Set with **Announce player joins** in the container's info dialog; the channel's **Player joins** box decides where they appear
- `info.enabled`: Enable the `/info` command for this container
- `info.show_ip`: Show IP address in info display
- `info.custom_ip`: Override auto-detected IP
- `info.custom_port`: Port to display in info
- `info.custom_text`: Additional information text
- `info.protected_enabled`: Enable password-protected info section
- `info.protected_content`: Content visible only after password entry (max 250 chars)
- `info.protected_password`: Password for protected content (max 60 chars)

### Channel Configuration

Each channel is stored in `config/channels/{channel_id}.json`:

```json
{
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
  "inactivity_timeout_minutes": 10,
  "player_joins": false
}
```

**Fields:**
- The file name is the Discord channel ID (17-19 digits). A `channel_id` field in the file is read too, but not needed.
- `name`: Human-readable channel label
- `commands`: Which features are allowed in this channel
  - `serverstatus` / `ss`: `/serverstatus` and `/ss` (only honoured in channels **without** `control`)
  - `control`: Container start/stop/restart
  - `schedule`: Scheduled task management
  - `info`: Container info
- `post_initial`: Post a status message immediately when the bot starts
- `enable_auto_refresh`: Automatically refresh the status message
- `update_interval_minutes`: Minutes between auto-refresh updates (minimum 1)
- `recreate_messages_on_inactivity`: Recreate the status message if it becomes inactive
- `inactivity_timeout_minutes`: Minutes of inactivity before recreating (minimum 1)
- `player_joins` *(v3.1)*: Announce player joins in this channel (default `false`)

**Channel types in the Web UI:**
- **Status Channels**: `serverstatus` and `ss` enabled; `control`, `schedule`, `info` disabled
- **Control Channels**: `control`, `schedule`, `info` enabled. `/serverstatus` and `/ss` are refused there.

If the same ID is entered in both tables, the control entry wins.

### Message Lifetimes

*(v3.1)* Every public message of DDC except the status and control overviews removes itself after a fixed time. The times are built in; they are not a setting.

| Message | Stays |
| :--- | :--- |
| Auto-action and watchdog notices | 1 hour |
| Player join notice | 30 minutes |
| Player warning before a restart or stop | until 15 minutes after the announced moment |
| Bulk action summary | 5 minutes |
| Thank-you for a donation | 24 hours |
| Notice of a new DDC version | 7 days |
| Scheduled donation reminder | stays |

Each such message is written down in `config/message_lifetimes.json` with its expiry, so the lifetime survives a restart of DDC. The status loop deletes what has expired at the start of each cycle, and the channel cleanup at startup spares what is still alive.

**The overview stays where it is** while only such notices stand below it. When a person, another bot or a webhook writes under it, it is posted anew at the bottom after the channel's inactivity timeout (`inactivity_timeout_minutes`), so nobody has to scroll for it. Every message under the overview counts, not only the last one.

**Private panels** (the ones only you can see) close themselves after at most ten minutes without use, the container and group admin panel after five, and are deleted. Panels that were open when DDC restarted are deleted at the next start, as long as Discord still allows it (15 minutes).

**Default channel permissions** (from `channels/default.json`, written by the migration, or built-in defaults):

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

Stores the Discord users with admin rights for bot commands:

```json
{
  "discord_admin_users": ["123456789012345678"],
  "admin_notes": { "123456789012345678": "note" },
  "admin_containers": { "123456789012345678": ["plex", "sonarr"] }
}
```

`admin_containers` limits an admin to those containers. A user without an entry may control every container, and an empty list means none. Only admins without an assignment can add admins.

### tasks.json

Stores scheduled tasks (start/stop/restart on a schedule):

```json
[
  {
    "id": "task_uuid",
    "container": "my_container",
    "action": "restart",
    "cycle": "daily",
    "schedule_details": { "time": "03:00" },
    "is_active": true,
    "target_is_group": false
  }
]
```

Cycles: `once`, `daily`, `weekly`, `monthly`, `yearly`, `cron` (plus internal `next_week`, `next_month`, `custom`). With `target_is_group: true`, `container` names a container group.

### groups.json

```json
{
  "groups": [
    { "name": "Media", "containers": ["plex", "sonarr"], "active": true,
      "allowed_actions": ["status", "start", "stop", "restart"] }
  ]
}
```

Group names are unique and at most 80 characters, with no `/`, `\`, tab or line break. A group can be used in scheduled tasks, auto-action rules, per-admin assignments and the Discord admin overview.

### server_order.json

Stores the display order of containers:

```json
{
  "server_order": ["container_a", "container_b", "container_c"]
}
```

### Spam Protection (channels_config.json)

The **Spam protection** dialog (System tab) stores its settings under `spam_protection` in `channels_config.json`:

- `command_cooldowns` / `button_cooldowns`: seconds, 0-300 each
- `global_settings.max_commands_per_minute`: 1-100 (default 20)
- `global_settings.max_buttons_per_minute`: 1-100 (default 30)

The server refuses values outside these ranges.

## Web UI Configuration

All settings are accessible via the Web UI at `http://your-server:9374`. The configuration page has five tabs:

1. **Discord**: bot token, guild ID, status and control channels, channel permissions, channel translation
2. **Containers**: the container table (active, display name, allowed actions, order, info, player-count query), group permissions bar, group editor dialog
3. **Automation**: scheduled tasks and auto-actions (message rules, container watchdog rules, alarm webhook, maintenance pauses)
4. **System**: panel/bot language and timezone; password, two-factor authentication and buttons for Advanced Settings, Spam protection and System diagnostics; Backup & restore; Status Watchdog (heartbeat)
5. **Logs**: application, bot, Discord, Web UI, action and container logs, plus the debug switch

The username is fixed to `admin`. Passwords are hashed with PBKDF2-SHA256 (600,000 iterations) and must be at least 12 characters long.

### Channel Translation

On the Discord tab, channel pairs (source channel → target channel + language) are translated by DeepL, Google or Microsoft. Settings:

- Provider (default `deepl`), API key (stored encrypted, or supplied via the env variable)
- Rate limit per minute: 1-600, default 60
- Maximum text length: 100-50,000, default 5,000
- Show a link to the original, show a provider footer

Messages from other bots and ordinary webhooks are not translated (two translation bots would translate each other in a loop). **Posts from an announcement channel your server follows are translated**: Discord delivers them through a webhook but marks them as crossposts, which no bot can fake.

### Auto-Actions and Container Watchdog

Rules live in `auto_actions.json`. A rule has a trigger and an action:

- **Message trigger:** keywords/regex in chosen channels, optional user/webhook filter. A "webhook only" rule must name the webhook's ID under Allowed User IDs.
- **Container state trigger:** `stopped`, `unhealthy`, `restart_loop` (threshold 2-50 restarts within 1-1440 minutes), `high_cpu` / `high_memory` (10-100 %, held for 1-1440 minutes; CPU measured per core (up to 6400 %) or as a share of the whole host; for memory, 128 MB to 1 TB for containers without a `--memory` limit), and `image_update`. The image check runs every six hours, and an image-update rule can only notify because DDC cannot pull.
- *(v3.1.1)* **`no_players`:** a game server nobody plays on for `empty_minutes` (5-1440, default 30). The rule must tick the game servers it watches, and only `STOP` and `NOTIFY` are allowed. A player count that cannot be read counts as empty. See [Container Watchdog](Container-Watchdog).
- **Actions:** `NOTIFY`, `START`, `STOP`, `RESTART`, `RECREATE`. `RECREATE` is shown as "coming soon" and carries out a restart. Delay 0-3600 s, cooldown 1-10080 minutes (per container or per rule), priority 1-100.

Global settings (defaults): enabled, global cooldown 30 s, protected containers `ddc` and `portainer`.

**Alarm webhook:** Auto-Actions → Settings. An `http(s)` URL (max 2048 characters) that receives watchdog notices:

- DDC recognises ntfy (host contains `ntfy`), Gotify (path ends in `/message` with `token=`) and anything else as a generic JSON POST.
- Mode `fallback` (default) sends only when Discord did not take the notice. `always` sends in addition to Discord.

**Maintenance:** pauses the watchdog for one container for 1 minute up to 7 days. Events of a paused container reach no rule. Pauses are kept in `watchdog_maintenance.json` and survive a restart. They can be set from the panel and from the Discord admin overview.

### Logs and Their Size

Nothing DDC writes grows without limit:

| Log | Limit |
|---|---|
| Container log (`docker logs`, the **Container logs** view) | Docker's rotation: 3 files of 10 MB with `--log-opt max-size=10m --log-opt max-file=3` (set in `docker-compose.yml` and the examples below) |
| `logs/discord.log` | 6 files of 10 MB |
| `logs/bot_error.log` | 4 files of 5 MB |
| `logs/user_actions.log` / `user_actions.json` | rotated at 5 MB / the last 10,000 actions |

The **Debug level** switch on the Logs tab adds DEBUG lines to the container log only; `discord.log` keeps INFO and above. *(v3.1.1)* A status beat without a problem writes nothing at INFO any more: the routine lines (server order, bulk fetch, cache update, message edits) are DEBUG, and the beat's summary reaches INFO when something failed.

### Two-Factor Authentication

2FA (TOTP with 10 recovery codes, optional "trust this device" for 90 days) is offered, not forced.

- Setting it up needs HTTPS (`DDC_TLS_MODE=proxy` or `self-signed`).
- **While it is on, the panel answers only over HTTPS.**
- The state is kept in `config/two_factor.json`.
- Lost phone and codes: run `docker exec -it -u ddc <container> python3 scripts/disable_2fa.py` on the host. It moves the file aside.

### Backup & Restore

The System tab can download the whole configuration as one zip. It contains every file under `config/`, including hidden ones like `.flask_secret_key`, plus a `ddc-backup.json` manifest.

- Downloading and restoring both ask for the panel password again.
- The zip is **not encrypted**. It holds the bot token and the 2FA secret, so store it safely.
- A restore **replaces** the configuration, it does not merge. The replaced configuration is kept in `config/backups/` (last 5), and DDC restarts.
- Limits: 50 MB archive, 200 MB unpacked, 5000 files.

## Advanced Configuration

### Token Encryption

Discord bot tokens are encrypted at rest:

- **Algorithm**: Fernet (`cryptography` library)
- **Key Derivation**: PBKDF2-HMAC-SHA256
- **Iterations**: 600,000
- **Salt**: a fixed salt built into the code (`ddc-salt-for-token-encryption-key-v1`), the same for every installation

**How it works:**
1. You enter the bot token in the Web UI
2. The token is encrypted using a key derived from your admin password hash
3. The encrypted token is stored in `config.json`
4. On bot startup, the token is decrypted using the stored password hash

**Changing the admin password keeps the token usable.** DDC decrypts the token with the old hash and re-encrypts it with the new one (panel and `reset_password.py` alike).

**A token stored in plain text is encrypted automatically** *(v3.1)* as soon as a Web UI password exists: when the password is set, on every save and at the next start.

### Password Hashing

Admin passwords are hashed using Werkzeug's `generate_password_hash` with:

- **Algorithm**: PBKDF2-SHA256
- **Iterations**: 600,000
- **Salt**: Random per password
- **Format**: `pbkdf2:sha256:600000$<salt>$<hash>`

The method is set in `main_routes.py` (first-time setup) and in `config_service.py`. `config_service.py` is used by the panel password change, `DDC_ADMIN_PASSWORD` and `reset_password.py`.

### Container Discovery

DDC queries the Docker API for all containers but only shows configured ones:

1. DDC queries the Docker API through the allowlist proxy for all containers
2. Only containers with a file in `config/containers/` that is not `active: false` appear in Discord
3. Container names must match Docker exactly (case-sensitive)
4. If Docker is unreachable, the Web UI falls back to a synthetic container list built from config files

### Configuration Backup

The easiest way is **System → Backup & restore** in the panel (see above). A manual copy works too:

```bash
# Backup entire config directory
tar czf ddc_config_backup_$(date +%Y%m%d).tar.gz config/

# Set secure permissions
chmod 600 ddc_config_backup_*.tar.gz
```

```bash
# Stop container
docker compose down

# Restore config
tar xzf ddc_config_backup_20251124.tar.gz

# Start container
docker compose up -d
```

**Important:** Going back from v3.0 to v2.4.1 is not supported. Keep a backup before upgrading. DDC also creates timestamped `backup_*` directories itself during migrations.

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
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
```

No environment variable is required. The session key is generated in `config/.flask_secret_key`, and the bot token is entered in the Web UI.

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
      # Optional: your own session key
      - FLASK_SECRET_KEY=${FLASK_SECRET_KEY}

      # Optional bot config (the env token wins over the Web UI token)
      - DISCORD_BOT_TOKEN=${DISCORD_BOT_TOKEN}
      - DDC_ADMIN_PASSWORD=${DDC_ADMIN_PASSWORD}

      # Volume owner (do not use --user)
      - PUID=1000
      - PGID=1000

      # Behind a reverse proxy that terminates TLS
      - DDC_TRUSTED_PROXIES=172.18.0.0/16
      - DDC_TLS_MODE=proxy

      # Timezone
      - TZ=America/New_York
    security_opt:
      - no-new-privileges:true
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
```

The `:ro` on the socket mount protects the socket file, not the Docker API behind it. The protection is the allowlist proxy, which only runs when the container starts without `--user`.

### Example 3: Unraid Configuration

**In Unraid Docker Template:**

```
Repository: dockerdiscordcontrol/dockerdiscordcontrol:latest
Port: 9374 -> 9374
Volume: /mnt/user/appdata/dockerdiscordcontrol/config -> /app/config
Volume: /mnt/user/appdata/dockerdiscordcontrol/logs -> /app/logs
Volume: /var/run/docker.sock -> /var/run/docker.sock

Environment Variables:
PUID: 99
PGID: 100
DDC_ADMIN_PASSWORD: [your_password]
TZ: America/New_York
```

The template in the DDC repository (`templates/DockerDiscordControl.xml`) also has fields for `DDC_TLS_MODE`, `DDC_TRUSTED_PROXIES` and `DDC_WEB_PORT`. If the template you installed has none, add them as variables. Unraid rotates the container log itself (Settings → Docker, "Docker LOG rotation").

## Troubleshooting Configuration

### Configuration Not Saving

**Problem:** Changes don't persist after restart

**Solutions:**
1. Check volume mount: `/app/config` must be mounted to a persistent host path
2. Verify file permissions: `docker exec -u ddc ddc ls -la /app/config` (DDC runs as user `ddc`, UID/GID from `PUID`/`PGID`)
3. Check logs: `docker logs ddc`
4. Ensure sufficient disk space

### Bot Token Invalid

**Problem:** "Invalid Discord Bot Token" error

**Solutions:**
1. Regenerate token in Discord Developer Portal
2. Copy token carefully (no spaces)
3. If `DISCORD_BOT_TOKEN` is set, fix it there and recreate the container, because it wins over the Web UI token
4. Otherwise re-enter the token via the Web UI. DDC restarts the bot automatically once a new token is saved
5. Check logs for decryption errors: `docker logs ddc | grep -i token`

### Password Reset

**Problem:** Cannot access the Web UI

**Solutions:**
1. Run the reset script inside the container as the ddc user:
   `docker exec -it -u ddc ddc python3 scripts/reset_password.py`
   (or non-interactive: `docker exec -u ddc -e DDC_ADMIN_PASSWORD=new_password ddc python3 scripts/reset_password.py`).
   The bot token is re-encrypted with the new password.
2. Or give `DDC_ADMIN_PASSWORD` a **new** value and restart (on Unraid: edit the template, Apply). The same value as before does nothing.
3. Locked out by 2FA: `docker exec -it -u ddc ddc python3 scripts/disable_2fa.py`

### Containers Not Appearing

**Problem:** Configured containers don't show in Discord

**Solutions:**
1. Verify container names match Docker exactly (case-sensitive)
2. Check that `active` is not `false` in the container's JSON file
3. Ensure at least one channel is configured in the Web UI. Use a **status** channel for `/serverstatus`, because control channels refuse it
4. Verify the bot has permissions in the Discord channel
5. Check logs: `docker logs ddc --tail 50`

## Next Steps

- [Web UI Settings](WebUI_Settings) - Detailed Web UI features
- [Security](Security) - Security best practices
- [Troubleshooting](Troubleshooting) - Common issues and solutions
- [Mech System](Mech_System) - Evolution and gamification features
