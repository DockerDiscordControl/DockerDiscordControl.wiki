# Web UI Settings

The Web Dashboard provides a single-page configuration interface for DDC. Access it at `http://<your-ip>:9374` (default container port).

## Page Layout Overview

The config page is a single long form with inline sections, plus several modal dialogs accessible via buttons. From top to bottom, the page contains:

1. **Donation Section** (header area, hidden if donations are disabled via premium key)
2. **Discord Bot Settings** -- Bot Token
3. **Channel Settings** -- Guild ID
4. **Status Channels / Control Channels** -- channel permissions table with Admin Users modal
5. **Container Selection & Bot Permissions** -- per-container configuration table with Info modal
6. **Schedule New Task** -- task creation form
7. **Scheduled Tasks** -- task list with edit/delete
8. **Auto-Action System (AAS)** -- link to AAS modal
9. **Language and Timezone**
10. **Web UI Authentication** -- password change, plus buttons to open Spam Protection, Advanced Settings, and System Diagnostics modals
11. **Save Button**
12. **Status Watchdog (Heartbeat)** -- outside the main form
13. **System Logs** -- log viewer with multiple log types
14. **User Action Log** -- persistent action audit log

Several features are configured through **modal dialogs** opened from buttons on the page:

- Spam Protection Settings
- Advanced Settings (Docker performance, scheduler, live logs, timeouts, donation system control)
- System Diagnostics
- Admin Users
- Auto-Actions (AAS)
- Token Security
- Container Info Configuration
- Donation Management
- Edit Task

---

## Discord Bot Settings

A single card containing:

*   **Bot Token**: Password input field for the Discord bot authentication token.
*   **Setup Guide** button: Links to an in-app Discord bot setup guide page.
*   **Token Security** button: Opens a modal that shows the current token security status (e.g., whether the token is encrypted at rest). The modal has a "Refresh Status" button to re-check.

---

## Channel Settings

*   **Discord Server (Guild) ID**: Text input for your Discord server ID. Tooltip explains how to find it via Developer Mode. Accepts only numbers.

---

## Status Channels and Control Channels

The permissions table is split into two distinct sections: **Status Channels** and **Control Channels**.

### Status Channels

Labeled "For the community." Status channels display container status messages with restricted control access.

**Permissions model for status channels:**
- **All users** can use the `/serverstatus` command to view container status.
- **Admin users** (configured separately) get full access to Start, Stop, Restart buttons, the Task system, the Info system, and the Admin Control Panel.

Each status channel row has these columns:

| Column | Description |
| :--- | :--- |
| **Channel Name** | A friendly display name for reference |
| **Channel ID** | The Discord channel ID |
| **Initial** | Checkbox: post initial status messages on bot start |
| **Refresh** | Checkbox: enable periodic auto-refresh of status messages |
| **Minutes** (Refresh) | Refresh interval in minutes (enabled only when Refresh is checked) |
| **Recreate** | Checkbox: recreate messages after channel inactivity |
| **Minutes** (Recreate) | Inactivity timeout in minutes before recreating (enabled only when Recreate is checked) |
| **Action** | Delete button to remove the channel row |

An **"+ Add Channel"** button adds new rows. An **"Admin Users"** button opens the Admin Users modal.

### Control Channels

Labeled "For Admins." Control channels provide full container management capabilities.

**Security warning displayed in the UI:** ALL users in control channels have unrestricted access to ALL container management functions including Start, Stop, Restart, Task system, and Info editing. Only add trusted channels.

Control channel rows have the same columns as status channels (Channel Name, Channel ID, Initial, Refresh, Minutes, Recreate, Minutes, Action).

### Admin Users Modal

Opened from the "Admin Users" button in the Status Channels section. Manages Discord users who get elevated permissions in Status Channels.

- **Add Admin User**: Enter a Discord User ID and an optional note (e.g., username).
- **Current Admin Users**: Lists all configured admin users with the ability to remove them.
- Admin status only affects Status Channels. In Control Channels, all users have full access regardless.

---

## Container Selection & Bot Permissions

A table listing all Docker containers detected on the system. Each container row has:

| Column | Description |
| :--- | :--- |
| **Order** | Sort position with Move Up (+) and Move Down (-) buttons |
| **Active** | Checkbox: whether the bot should manage this container |
| **Container Name / Status / Image** | Read-only display of the Docker container name, current status, and image name |
| **Display Name in Bot** | Text input for the friendly name shown in Discord (disabled until Active is checked) |
| **Status** | Checkbox: allow the bot to fetch CPU/RAM/Uptime for this container |
| **Start** | Checkbox: allow the bot to start the container |
| **Stop** | Checkbox: allow the bot to stop the container |
| **Restart** | Checkbox: allow the bot to restart the container |
| **Info** | Button to open the Container Info Configuration modal |

The action checkboxes (Status, Start, Stop, Restart) and the Info button are disabled until the container is marked Active.

Below the table: a cache timestamp showing when the container list was last updated, with a **Refresh** button to re-query Docker.

### Container Info Configuration Modal

Opened by clicking the Info button on a container row. Contains:

- **Custom IP/URL Override**: Text input to override auto-detected public IP (e.g., `mydomain.com` or `192.168.1.100`).
- **Custom Port**: Optional port number for the server.
- **Enable Info Button**: Checkbox to activate the info button in Discord for this container.
- **Show IP Address**: Checkbox to display the IP address in the info embed.
- **Custom Info Text**: Textarea (max 250 characters) for freeform info shown in Discord (e.g., passwords, mod lists, max players). Supports line breaks.
- **Protected Information** section:
    - **Enable Password-Protected Content**: Checkbox to gate sensitive content behind a password in Discord.
    - **Protected Content**: Textarea (max 250 characters) for sensitive info (admin passwords, secret IPs, etc.).
    - **Access Password**: Text input (max 60 characters) -- users in Discord must enter this password to view the protected content.

---

## Schedule New Task

An inline form for creating scheduled container actions:

- **Container**: Dropdown of all active (checked) containers.
- **Action**: Dropdown with options: Start, Stop, Restart.
- **Cycle**: Dropdown with options: Once, Daily, Weekly, Monthly, Yearly, Cron.
- **Time (HH:MM)**: Time input, shown in the configured server timezone.
- **Date fields** (Day, Month, Year): Shown/hidden and enabled/disabled based on the selected cycle. For Weekly, the Day field becomes a weekday dropdown (Monday through Sunday).
- **Cron String**: Text input shown only when Cycle is set to "Cron" (e.g., `*/5 * * * *`).

Buttons: **Create** and **Cancel**.

## Scheduled Tasks

A table listing all scheduled tasks with filtering and management:

- **Filter dropdown**: All Status, Active Only, Deactivated, Expired.
- **Refresh** button.

Table columns: ID, Container, Action, Cycle, Schedule Details, Next Run, Status, Active, Last Run Result, Created At, Actions (edit/delete).

An **Edit Task** modal allows modifying any existing task with the same fields as the creation form, plus an "Active" toggle.

---

## Auto-Action System (AAS)

A card section with a **"Manage Auto-Actions"** button that opens the AAS modal. A preview list of configured rules is shown inline.

### AAS Modal

The modal has three tabs:

#### Rules Tab
- Search/filter rules by name.
- **"Add New Rule"** button to open the Rule Editor.
- Lists all configured auto-action rules.

#### Execution History Tab
- Table with columns: Time, Rule, Container, Action, Result.
- Refresh button.

#### Global Settings Tab
- **Global Cooldown (Seconds)**: Minimum time between any auto-action executions (default: 30).
- **Audit Log Channel**: Dropdown to select a Discord channel for AAS event logging.
- **Protected Containers**: Comma-separated list of containers AAS cannot touch (default: `ddc,portainer`).

### Rule Editor Modal

Each auto-action rule has four sections:

**1. Basic Info**
- **Rule Name**: Text input (e.g., "Icarus Update Watcher").
- **Priority**: Number input (1-100, default: 10). Higher executes first.

**2. Trigger Conditions**
- **Monitored Channel ID(s)**: Discord channel IDs to watch (comma-separated, required).
- **Allowed User IDs (Whitelist)**: Optional filter to only trigger on messages from specific users/bots.
- **Required Keyword(s)**: All must match (AND logic). E.g., the game name.
- **Trigger Keywords**: At least one must match (OR logic). E.g., "update, released, patch".
- **Advanced Trigger Options** (collapsible):
    - Match Mode: Any Keyword (OR) or All Keywords (AND).
    - Ignore Keywords (Blacklist): Prevents false triggers.
    - Regex Pattern (Python): E.g., `v\d+\.\d+`.
    - Only trigger on Webhook messages: Checkbox.

**3. Action & Execution**
- **Action Type**: RESTART, STOP, START, Notification Only (plus RECREATE listed as "Coming Soon" and disabled).
- **Target Container(s)**: Checkbox list of containers to apply the action to.
- **Delay (Seconds)**: Wait time before execution (default: 0).
- **Feedback Channel(s)**: Checkbox list of channels for action feedback messages.

**4. Safety Settings**
- **Cooldown (Minutes)**: Prevents re-triggering (default: 1440 = 24 hours).
- **Only execute if container is RUNNING**: Checkbox (default: checked). Prevents starting intentionally-stopped containers.

**Test Match Logic (Dry Run)**: Textarea to paste example Discord messages and test whether the rule would trigger, without executing any action.

---

## Language and Timezone

*   **Bot Language**: Dropdown with options: English, Deutsch, Francais. Changes take effect immediately.
*   **Timezone**: Dropdown of common IANA timezones. Affects logs, scheduled tasks, and all time-related functionality. Changes take effect immediately.

---

## Web UI Authentication

*   **Username**: Fixed to `admin` (read-only field).
*   **New Password**: Password input. Leave blank to keep the current password. If the password hash is removed from `config.json`, it resets to the default `admin` on next startup.

Below the password fields, three buttons open modal dialogs:

- **Spam Protection Settings** (modal)
- **Advanced Settings** (modal)
- **System Diagnostics** (modal)

---

## Spam Protection (Modal)

Accessed via the "Spam Protection Settings" button in the Auth section. All settings are saved via a dedicated API endpoint and take effect without restart.

### Global Settings

| Setting | Default | Description |
| :--- | :--- | :--- |
| **Enable Spam Protection** | Enabled | Master on/off switch |
| **Show Cooldown Messages** | Enabled | Display cooldown warnings to users |
| **Log Rate Limit Violations** | Enabled | Record spam attempts |
| **Max Commands/Minute** | 20 | Per-user command rate limit |
| **Max Button Clicks/Minute** | 30 | Per-user button interaction rate limit |

### Command Cooldowns (seconds)

| Command | Default |
| :--- | :--- |
| `/control` | 5 |
| `/serverstatus` & `/ss` | 30 |
| `/info` | 5 |
| `/help` | 3 |
| `/ping` | 3 |
| `/donate` | 5 |
| `/language` | 30 |
| `/forceupdate` | 60 |

### Button Cooldowns (seconds)

| Button | Default |
| :--- | :--- |
| Start | 10 |
| Stop | 10 |
| Restart | 15 |
| Info | 3 |
| Live Logs | 10 |
| Live Logs Refresh | 3 |
| Mech Expand | 3 |
| Mech Collapse | 2 |
| Mech Donate | 10 |
| Mech History | 5 |
| Mech Display | 3 |
| Mech Story | 5 |
| Mech Music | 8 |

---

## Advanced Settings (Modal)

Accessed via the "Advanced Settings" button in the Auth section. Contains six subsections. Changes here require a container restart to take effect (saved via the main form save mechanism).

### Docker Performance

| Setting | Env Variable | Placeholder | Description |
| :--- | :--- | :--- | :--- |
| **Status update loop interval (s)** | `DDC_DOCKER_CACHE_DURATION` | 30 | How often to fetch fresh container status for Discord commands. Recommended: 30-60s |
| **Cache TTL (calculated)** | -- | Auto | Read-only. Automatically calculated as interval x 2.5 |
| **Docker query cooldown (s)** | `DDC_DOCKER_QUERY_COOLDOWN` | 2 | Minimum time between Docker API calls for the same container |
| **Docker max cache age (s)** | `DDC_DOCKER_MAX_CACHE_AGE` | 300 | Force refresh after this time regardless of TTL |
| **Enable background refresh** | `DDC_ENABLE_BACKGROUND_REFRESH` | Enabled | Toggle for Web UI auto-refresh of container list |

### Background Refresh

| Setting | Env Variable | Placeholder | Description |
| :--- | :--- | :--- | :--- |
| **Refresh interval (s)** | `DDC_BACKGROUND_REFRESH_INTERVAL` | 300 | Web UI container list refresh cycle. Recommended: 300-600s |
| **Background refresh limit** | `DDC_BACKGROUND_REFRESH_LIMIT` | 50 | Max containers per refresh cycle |
| **Refresh timeout (s)** | `DDC_BACKGROUND_REFRESH_TIMEOUT` | 30 | Skip slow containers after this timeout |
| **Max containers display** | `DDC_MAX_CONTAINERS_DISPLAY` | 100 | Web UI container list display limit |

### Scheduler Throughput

| Setting | Env Variable | Placeholder | Description |
| :--- | :--- | :--- | :--- |
| **Scheduler check interval (s)** | `DDC_SCHEDULER_CHECK_INTERVAL` | 120 | How often the scheduler checks for pending tasks. Recommended: 60-180s |
| **Max concurrent tasks** | `DDC_MAX_CONCURRENT_TASKS` | 3 | Parallel task execution limit |
| **Task batch size** | `DDC_TASK_BATCH_SIZE` | 5 | Tasks processed per scheduler cycle |

### Live Logs Settings

| Setting | Env Variable | Placeholder | Description |
| :--- | :--- | :--- | :--- |
| **Auto-refresh interval (s)** | `DDC_LIVE_LOGS_REFRESH_INTERVAL` | 5 | Discord log message update frequency |
| **Max refresh cycles** | `DDC_LIVE_LOGS_MAX_REFRESHES` | 12 | Auto-stop after X refreshes |
| **Log lines to fetch** | `DDC_LIVE_LOGS_TAIL_LINES` | 50 | Number of recent log lines per container |
| **Message timeout (s)** | `DDC_LIVE_LOGS_TIMEOUT` | 120 | Auto-delete log messages after timeout |
| **Enable Live Logs feature** | `DDC_LIVE_LOGS_ENABLED` | Enabled | Toggle for `/logs` command in Discord |
| **Auto-start on button click** | `DDC_LIVE_LOGS_AUTO_START` | Disabled | Start streaming immediately vs. manual control |

### Docker Timeouts

| Setting | Env Variable | Placeholder | Description |
| :--- | :--- | :--- | :--- |
| **Fast stats timeout (s)** | `DDC_FAST_STATS_TIMEOUT` | 10 | Quick container stats timeout |
| **Slow stats timeout (s)** | `DDC_SLOW_STATS_TIMEOUT` | 30 | Extended timeout for slow containers |
| **Container list timeout (s)** | `DDC_CONTAINER_LIST_TIMEOUT` | 15 | Docker daemon list operation timeout |

### Donation System Control

- **Disable Donation System Key**: Text input for a premium license key that removes all donation elements from both Web UI and Discord.
- **Validate Key** button: Checks the key client-side.
- **Buy License** link: Opens the Buy Me a Coffee extras page.
- **Manage Donations** button: Opens a separate Donation Management modal showing total power, total donations, mech level, and a list of all donation events with the ability to delete individual donations.

When donations are not disabled, an additional **Mech Evolution Difficulty** section appears:

- **Static Difficulty Override** toggle: When OFF, evolution costs adjust dynamically based on Discord community size (minimum 1.0x). When ON, uses static custom difficulty settings. Changes save immediately.
- **Evolution Cost Multiplier** slider: Range 0.5x (Easy) to 2.4x (Hard) in 0.1 steps. Default: 1.0x.
- Quick-set buttons: Easy (0.5x), Normal (1.0x), Hard (2.0x).

---

## System Diagnostics (Modal)

Accessed via the "System Diagnostics" button in the Auth section. Focused on port and connectivity troubleshooting.

- **Run Port Diagnostics** button: Runs a diagnostic check and displays a report.
- **Common Issues & Solutions** section with guidance for:
    - Cannot access Web UI (check port mapping Host: 8374 to Container: 9374)
    - Unraid users: edit DDC container, set WebUI port correctly
    - Docker users: use `-p 8374:9374`
    - Firewall issues: ensure port 8374 is open on host
- **View Documentation** button: links to external docs.

---

## Save Button

A save button at the bottom of the main form. Saves all inline form settings (Discord settings, channels, container selection, language, timezone, auth password) via AJAX. An unsaved-changes alert warns if you navigate away with unsaved changes. Some settings (marked with `data-immediate-effect`) take effect immediately; others (marked with `requires-restart`) require a container restart.

---

## Status Watchdog (Heartbeat)

Located outside the main form, below the save button. This is a collapsible section with an enable/disable toggle.

**How it works (Dead Man's Switch):** DDC periodically pings an external monitoring URL. If the ping stops, the monitoring service sends you an alert.

Settings:

*   **Enable toggle**: Master switch for the Status Watchdog.
*   **Monitoring URL**: HTTPS URL to ping (e.g., `https://hc-ping.com/your-uuid` for Healthchecks.io, or an Uptime Kuma push URL). Must start with `https://`. Only a simple GET request is sent -- no tokens or data.
*   **Ping Interval (Minutes)**: How often DDC sends a ping (default: 5, range: 1-60). Recommended: 5 minutes with the monitoring service timeout set to ~15 minutes.

---

## System Logs

A log viewer section with:

- **Log Type dropdown**: Container Logs, Bot Logs, Discord Bot Logs, Web UI Logs, Application Logs, User Action Log.
- **Auto-refresh toggle**: Checkbox to enable automatic log refresh.
- **Refresh** button, **Download** button, **Clear** button.
- **Debug Level toggle**: Switch between Debug and Info log levels. Debug shows detailed system information, Info shows standard messages.
- **Log display area**: Monospace terminal-style display showing the last 500 lines of the selected log type.

---

## User Action Log

A separate section (below System Logs) that tracks user-initiated actions (Start, Stop, Restart, log clearing, etc.). This log:

- Persists across container restarts (if stored in a volume).
- Is not subject to Docker's automatic log rotation.
- Is only cleared when you click the "Clear Log" button.

Controls: **Download**, **Clear Log**, **Refresh**.

---

## Donation Section (Header)

Visible at the top of the page unless disabled by a premium key. Contains:

- **Buy Me a Coffee** and **PayPal** donation links.
- **Mech animation** display with power bar and evolution progress bar.
- A donation input modal (amount, donor name, option to announce in Discord).
