# Web UI Settings

The Web Dashboard provides a comprehensive interface to configure and manage DDC. Access it at `http://<your-ip>:9374` (default port).

## Overview

The Web UI is organized into several sections:
- **Discord Settings**: Bot token, Guild ID, and Discord connection
- **Docker Configuration**: Docker socket path and API settings
- **Container Management**: Per-container configuration and permissions
- **Channel Permissions**: Control which Discord channels can execute commands
- **Spam Protection**: Rate limiting and cooldown configuration
- **Advanced Settings**: Performance tuning and feature toggles
- **Task Scheduler**: View and manage scheduled container tasks
- **Action Log**: Audit trail of all container actions
- **Diagnostics**: System health monitoring and troubleshooting

## Main Settings

### Bot Configuration
*   **Bot Token**: Discord bot authentication token (required)
*   **Guild ID**: Your Discord server ID (required)
*   **Bot Status**: Shows connection status and latency

### Docker Configuration
*   **Docker Socket Path**: Path to Docker socket (default: `/var/run/docker.sock`)
*   **Container Timeout**: Maximum wait time for Docker API responses (default: 30 seconds)
*   **Connection Status**: Real-time Docker daemon connectivity indicator

## Spam Protection

DDC includes a robust spam protection system to prevent abuse of bot buttons and commands. Access via the "Spam Protection" modal in the Web UI.

### Global Settings

*   **Enable Spam Protection**: Master switch to turn rate limiting on/off (default: enabled)
*   **Max Commands/Min**: Maximum commands allowed globally per minute (default: 20)
*   **Max Buttons/Min**: Maximum button interactions allowed globally per minute (default: 35 for new installations, 30 in legacy configs)
*   **Show Cooldown Messages**: Display cooldown warnings to users (default: enabled)
*   **Log Violations**: Record spam attempts in action log (default: enabled)

### Command Cooldowns

Individual cooldown timers per Discord command (in seconds):

| Command | Default Cooldown | Description |
| :--- | :--- | :--- |
| **start** | 10s | Start container command |
| **stop** | 10s | Stop container command |
| **restart** | 15s | Restart container command |
| **info** | 5s | View container information |
| **info_edit** | 10s | Edit container info message |
| **serverstatus** | 30s | View all server status |
| **help** | 3s | Show help information |
| **ping** | 3s | Test bot responsiveness |
| **donate** | 5s | Open donation interface |
| **donatebroadcast** | 60s | Broadcast donation message |
| **language** | 30s | Change language settings |
| **forceupdate** | 60s | Force configuration update |
| **command** | 5s | Generic command cooldown |

### Button Cooldowns

Individual cooldown timers per button interaction (in seconds):

| Button Type | Default Cooldown | Description |
| :--- | :--- | :--- |
| **start** | 10s | Start container button |
| **stop** | 10s | Stop container button |
| **restart** | 20s | Restart container button |
| **info** | 3s | Container info button |
| **refresh** | 5s | Refresh status display |
| **logs** | 10s | View container logs |
| **live_refresh** | 5s | Live log refresh |
| **auto_refresh** | 5s | Auto-refresh toggle |
| **mech_expand** | 3s | Expand mech display |
| **mech_collapse** | 2s | Collapse mech display |
| **mech_donate** | 10s | Mech donation button |
| **mech_history** | 5s | View mech evolution history |
| **mech_display** | 3s | Toggle mech display mode |
| **mech_story** | 5s | View mech story/lore |
| **mech_music** | 8s | Mech music controls |

### How Cooldowns Work

- Cooldowns are tracked per-user, per-action
- Timer starts when user executes an action
- Subsequent attempts during cooldown are blocked
- Cooldown message displayed (if enabled)
- Violations logged for monitoring (if enabled)
- Global rate limits apply across all users

## Advanced Settings

These settings control low-level performance and behavior of DDC. Access via the "Advanced Settings" modal in the Web UI.

### Docker Cache Settings

Controls how DDC caches Docker container information to reduce API load:

*   **Docker Cache Duration** (default: 30s, env: `DDC_DOCKER_CACHE_DURATION`)
    - How long container lists are kept in memory
    - Increase for systems with many containers to reduce CPU load
    - Decrease for faster status updates

*   **Docker Query Cooldown** (default: 2s, env: `DDC_DOCKER_QUERY_COOLDOWN`)
    - Minimum time between Docker API queries
    - Prevents API spam from rapid requests

*   **Docker Max Cache Age** (default: 300s, env: `DDC_DOCKER_MAX_CACHE_AGE`)
    - Maximum age before cache is considered stale
    - Forces refresh if cache exceeds this age

### Background Refresh Settings

Automatic container status updates that run in the background:

*   **Enable Background Refresh** (default: enabled, env: `DDC_ENABLE_BACKGROUND_REFRESH`)
    - Master switch for background refresh system

*   **Background Refresh Interval** (default: 30s, env: `DDC_BACKGROUND_REFRESH_INTERVAL`)
    - How often the bot updates container states automatically
    - Lower values = more current status, higher CPU usage

*   **Background Refresh Limit** (default: 50, env: `DDC_BACKGROUND_REFRESH_LIMIT`)
    - Maximum containers to refresh per cycle
    - Prevents overload on systems with many containers

*   **Background Refresh Timeout** (default: 30s, env: `DDC_BACKGROUND_REFRESH_TIMEOUT`)
    - Maximum time allowed for refresh operation
    - Prevents hung refresh operations

### Scheduler Settings

Task scheduler performance and execution controls:

*   **Scheduler Check Interval** (default: 60s in code, 120s in Web UI display, env: `DDC_SCHEDULER_CHECK_INTERVAL`)
    - How often scheduler checks for due tasks
    - Code default is 60s, but Web UI shows 120s for user convenience
    - Lower values = more precise scheduling, higher CPU usage

*   **Max Concurrent Tasks** (default: 3, env: `DDC_MAX_CONCURRENT_TASKS`)
    - Maximum scheduled tasks running simultaneously
    - Prevents system overload from parallel operations

*   **Task Batch Size** (default: 5, env: `DDC_TASK_BATCH_SIZE`)
    - Number of tasks processed per scheduler cycle
    - Balances responsiveness with system load

### Live Logs Settings

Real-time container log viewing in Web UI:

*   **Enable Live Logs** (default: enabled, env: `DDC_LIVE_LOGS_ENABLED`)
    - Allow viewing real-time container logs
    - Disable to reduce memory usage

*   **Live Logs Tail Lines** (default: 50, env: `DDC_LIVE_LOGS_TAIL_LINES`)
    - Number of past log lines to show when opening viewer
    - Higher values use more memory

*   **Live Logs Auto Start** (default: disabled, env: `DDC_LIVE_LOGS_AUTO_START`)
    - Whether logs start streaming immediately when modal opens
    - Enable for convenience, disable to reduce bandwidth

*   **Live Logs Refresh Interval** (default: 5s, env: `DDC_LIVE_LOGS_REFRESH_INTERVAL`)
    - How often to fetch new log lines
    - Lower values = more real-time, higher network usage

*   **Live Logs Max Refreshes** (default: 12, env: `DDC_LIVE_LOGS_MAX_REFRESHES`)
    - Maximum number of refresh cycles before auto-stop
    - Prevents runaway log streaming

*   **Live Logs Timeout** (default: 120s, env: `DDC_LIVE_LOGS_TIMEOUT`)
    - Maximum time for log fetch operation
    - Prevents hung log requests

### Display Limits

Controls UI limits to maintain performance:

*   **Max Containers Display** (default: 100, env: `DDC_MAX_CONTAINERS_DISPLAY`)
    - Maximum containers shown in lists
    - Prevents UI lag on systems with many containers

### Docker API Timeouts

Controls timeout behavior for Docker operations:

*   **Container List Timeout** (default: 30s in code, 15s in Web UI display, env: `DDC_CONTAINER_LIST_TIMEOUT`)
    - Timeout for fetching container list
    - Code uses 30s (increased from 15s), Web UI displays legacy 15s default
    - Lower for faster failures, higher for slow systems

*   **Fast Stats Timeout** (default: 45s in code, 10s in Web UI display, env: `DDC_FAST_STATS_TIMEOUT`)
    - Timeout for quick stat operations
    - Code uses 45s (increased from 10s due to slower Docker daemons), Web UI displays legacy 10s
    - Used for status updates

*   **Slow Stats Timeout** (default: 60s in code, 30s in Web UI display, env: `DDC_SLOW_STATS_TIMEOUT`)
    - Timeout for detailed stat operations
    - Code uses 60s, Web UI displays legacy 30s default
    - Used for comprehensive container info

## Container Configuration

Each container can be individually configured in the Web UI:

### Basic Settings

*   **Container Name**: Docker container name (must match exactly)
*   **Display Name**: Friendly name shown in Discord
*   **Description**: Container description for info embeds
*   **Order**: Sort position in container lists (lower numbers appear first)

### Permissions

Control which actions are allowed for this container:

*   **Start**: Allow starting the container
*   **Stop**: Allow stopping the container
*   **Restart**: Allow restarting the container
*   **View Logs**: Allow viewing container logs
*   **View Stats**: Allow viewing container statistics

### Channel Restrictions

Limit container control to specific Discord channels:

*   **Allowed Channels**: List of channel IDs that can control this container
*   **All Channels**: Allow control from any channel (if channel list is empty)

## Language & Timezone

Configure localization and time settings:

*   **Language**: Interface language (English, German, French, etc.)
*   **Timezone**: Server timezone for task scheduling and timestamps
*   **Common Timezones**: Quick selection of popular timezones
*   **Custom Timezone**: Enter any valid IANA timezone identifier

## Security Features

### Token Protection

*   **Secure Token Storage**: Bot token encrypted in configuration
*   **Token Masking**: Token hidden in UI (shows only last 4 characters)
*   **Token Regeneration**: Update token without restarting bot

### Access Control

*   **Web UI Authentication**: Optional password protection (via environment variables)
*   **Discord Role Restrictions**: Limit command access by Discord roles
*   **Channel Permissions**: Control command availability per-channel

## Diagnostics & Monitoring

### System Health

View real-time system health metrics:

*   **Bot Status**: Online/offline, latency, uptime
*   **Docker Status**: Connection state, API responsiveness
*   **Cache Status**: Hit rate, size, staleness
*   **Scheduler Status**: Active tasks, queue depth, execution stats

### Action Log

Complete audit trail of all container actions:

*   **Action Type**: Start, stop, restart, etc.
*   **Container Name**: Which container was affected
*   **User**: Who executed the action
*   **Timestamp**: When action occurred
*   **Result**: Success or error details
*   **Export**: Download logs as CSV/JSON

### Performance Stats

Monitor resource usage and performance:

*   **Memory Usage**: Bot memory consumption
*   **Cache Size**: Docker cache memory usage
*   **API Response Times**: Docker API performance
*   **Task Execution Times**: Scheduler performance

## Best Practices

### Performance Optimization

1. **Adjust cache duration** based on system size:
   - Small systems (1-10 containers): 15-30s cache
   - Medium systems (10-50 containers): 30-60s cache
   - Large systems (50+ containers): 60-120s cache

2. **Balance refresh intervals**:
   - Critical monitoring: 15-30s refresh
   - Normal operation: 30-60s refresh
   - Low-priority systems: 60-120s refresh

3. **Tune concurrent limits**:
   - Single-core systems: 1-2 concurrent tasks
   - Multi-core systems: 3-5 concurrent tasks
   - High-performance servers: 5-10 concurrent tasks

### Security Hardening

1. **Enable spam protection** to prevent abuse
2. **Configure channel restrictions** for sensitive containers
3. **Use role-based permissions** in Discord
4. **Enable action logging** for audit trail
5. **Review permissions regularly** for least-privilege access

### Monitoring & Maintenance

1. **Check diagnostics regularly** for system health
2. **Review action logs** for unusual activity
3. **Monitor performance stats** for bottlenecks
4. **Export logs periodically** for long-term audit
5. **Test backup/restore** procedures

## Troubleshooting

### Web UI Not Accessible

**Cause**: Port not exposed or firewall blocking
**Solution**: Verify port 9374 is exposed in Docker and firewall allows access

### Configuration Changes Not Saving

**Cause**: File permissions or disk space issues
**Solution**: Check container has write access to `/config` volume

### High Memory Usage

**Cause**: Large cache or too many concurrent operations
**Solution**: Reduce cache duration, lower concurrent task limit, decrease refresh frequency

### Slow Performance

**Cause**: Frequent Docker API calls or large container count
**Solution**: Increase cache duration, reduce refresh frequency, enable background refresh

### Tasks Not Executing

**Cause**: Scheduler settings or timezone mismatch
**Solution**: Check scheduler interval, verify timezone matches system, enable debug logging
