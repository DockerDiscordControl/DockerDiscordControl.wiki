# Web UI Settings

The Web Dashboard is DDC's configuration interface. Access it at `http://<your-ip>:9374` (default container port, changeable with `DDC_WEB_PORT`); with `DDC_TLS_MODE=self-signed` at `https://<your-ip>:9374`.

## Page Layout Overview

At the top of the page is the donation/mech section (hidden when donations are disabled by a key). Below it, the settings are split into **tabs**:

| Tab | Contents |
|---|---|
| **Discord** | Discord Bot Settings (token), Channel Settings (Guild ID), Status Channels, Control Channels, Channel Translation |
| **Containers** | Container Selection & Bot Permissions (with search, paging, stacks, player count) and Container Groups |
| **Automation** | Schedule New Task, Scheduled Tasks, Auto-Action System (AAS) |
| **System** | Language and Timezone, Web UI Authentication (plus 2FA, Spam Protection, Advanced Settings, Diagnostics), Backup & Restore, Status Watchdog (Heartbeat) |
| **Logs** | System Logs |

One **Save Configuration** button sits below the tabs and is always visible. Switching tabs only hides fields; a save always writes the settings of every tab. The tab you were on is remembered across a reload.

Several features are configured through **modal dialogs**:

- Admin Users
- Container Info Configuration
- Container Groups
- Edit Task
- Auto-Actions (AAS) and the Rule Editor
- Channel Translation pair editor
- Two-Factor Authentication
- Spam Protection Settings
- Advanced Settings (Docker performance, scheduler, live logs, timeouts, donation system control)
- System Diagnostics
- Token Security
- Donation Management

---

## Discord Tab

### Discord Bot Settings

*   **Bot Token**: Password input for the Discord bot token. Requires a restart.
*   **Setup Guide** button: Opens the in-app Discord bot setup guide page.
*   **Token Security** button: Opens a modal showing the current token security status, with a "Refresh Status" button.

### Channel Settings

*   **Discord Server (Guild) ID**: Digits only. Tooltip explains how to copy it via Developer Mode. Requires a restart.

### Status Channels and Control Channels

The permissions table is split into **Status Channels** and **Control Channels**.

#### Status Channels

Labeled "For the community." Status channels display container status messages with restricted control access.

**Permissions shown in the UI:**
- **All users** can use the `/serverstatus` command to view container status.
- **Admin users** get full access to the Start, Stop and Restart buttons, tasks, container info and the Admin Control Panel.

Each channel row has these columns:

| Column | Description |
| :--- | :--- |
| **Channel Name** | A display name for reference |
| **Channel ID** | The Discord channel ID |
| **Initial** | Post initial status messages on bot start |
| **Refresh** | Enable periodic status updates |
| **Minutes** (Refresh) | Update interval in minutes (enabled only when Refresh is checked) |
| **Recreate** | Recreate messages after channel inactivity |
| **Minutes** (Recreate) | Minutes of inactivity before recreating (enabled only when Recreate is checked) |
| **Player joins** *(v3.1)* | Announce here who joins a game server (containers with the Players box ticked). See [Info Display and Player Counts](Info-Display-and-Player-Counts#player-join-notices). |
| **Action** | Delete button for the row |

**"+ Add Channel"** adds a row. **"Admin Users"** opens the Admin Users modal.

#### Control Channels

Labeled "For Admins." Control channels give full container management to ALL users in the channel.

**Security warning displayed in the UI:** ALL users in control channels have unrestricted access to ALL container management functions including Start, Stop, Restart, Task system, and Info editing. Only add trusted channels.

Control channel rows have the same columns as status channels.

#### Admin Users Modal

Manages Discord users who get elevated permissions in Status Channels.

- **Add Admin User**: Discord User ID plus an optional note (e.g. the username).
- **Current Admin Users**: all configured admins, with remove.
- **Container assignment**: per admin, "All containers" (the default, also covers containers added later) or untick it and choose the containers and groups this admin may control. An admin with an assignment acts only on those.
- Admin status only affects Status Channels. In Control Channels, all users have full access regardless.

### Channel Translation

A card with an **Enabled** switch that translates messages from one Discord channel into another.

- **Translation Provider**: DeepL, Google Translate or Microsoft Translator; **API Key**; **DeepL API Tier** (Free/Pro) or **Azure region** (Microsoft).
- **Save Translation Settings** (these settings have their own save button, separate from the main Save).
- **Advanced Settings** (collapsible): Rate Limit (per minute, 1-600, default 60), Max Text Length (100-50000, default 5000), Test Connection, Show "Original" link, Show "Translated from ... via ..." footer.
- **Test Translation**: text, target language, Test.
- **Channel Pairs**: search and **Add Pair**. The pair editor has Pair Name, Source Channel ID, Target Channel ID, Target Language, Source Language (Auto-Detect recommended), "Translate Embed Content" and Enabled.

Messages from other bots and ordinary webhooks are not translated (two translation bots would translate each other in a loop). **Posts from an announcement channel your server follows are translated**: Discord delivers them through a webhook but marks them as crossposts, which no bot can fake. The card explains how to follow a channel.

---

## Containers Tab

### Container Selection & Bot Permissions

A table of all Docker containers, searchable, shown seven rows per page. When at least one container belongs to a Compose stack, a **Sort by stack** button puts each stack's containers together (save to keep the order).

| Column | Description |
| :--- | :--- |
| **Order** | Position with Move Up (+) and Move Down (-) buttons |
| **Active** | Whether the bot should manage this container |
| **Container Name / Status / Image** | Read-only: name, status, image, and Stack if it has one |
| **Display Name in Bot** | Name shown in Discord (disabled until Active is checked) |
| **Status** | Allow the bot to fetch CPU/RAM/Uptime |
| **Start** | Allow the bot to start the container |
| **Stop** | Allow the bot to stop the container |
| **Restart** | Allow the bot to restart the container |
| **Players** | Show the live player count (x/y) in the Discord status overview. Locked until the server has answered a player-count query (Satisfactory/Palworld are never locked). |
| **Info** | Opens the Container Info Configuration modal |

The action boxes and the Info button are disabled until the container is Active.

Below the table: when the container list was last updated, with a **Refresh** button.

### Container Groups

Groups are shown as rows under the containers, in the same columns. A group has its **own** Active and its own four permissions; they are independent of what each member container may do, and a tick is saved immediately. The **+** next to "Container Groups" opens the group editor: group name, the containers that belong to it (search, All/None), Save group, Rename group, Delete. A group can be the target of a scheduled task, of an auto-action rule and of an admin assignment, and is offered in Discord's admin list next to the containers.

### Container Info Configuration Modal

- **Custom IP/URL Override**: override the auto-detected public IP (e.g. `mydomain.com` or `192.168.1.100`).
- **Custom Port**: optional.
- **Enable Info Button** and **Show IP Address** checkboxes.
- **Custom Info Text**: max 250 characters, line breaks allowed.
- **Player Count (Live)**: active when the "Players" box is checked. Protocol (Source/A2S, Minecraft, Satisfactory, Palworld), Query Host and Query Port (empty/0 = auto-detect), a token field for Satisfactory (App Token) or Palworld (Admin Password), and **Test now** (probes up to 3 times, 60 s apart, and unlocks the checkbox if the server answers). A query port outside 1-65535 is refused on save.
- **Announce player joins** *(v3.1)*: on by default; posted in the channels where "Player joins" is ticked, and removed after 30 minutes.
- *(v3.1)* While a Satisfactory or Palworld container has **Players** ticked but no token, its Info button in the table glows, and the dialog says at the top "The player count still needs: <field>", with that field glowing too.
- **Protected Information**:
    - **Enable Password-Protected Content**
    - **Protected Content**: max 250 characters.
    - **Access Password**: max 60 characters; Discord users must enter it to see the protected content.

---

## Automation Tab

### Schedule New Task

- **Container**: active containers, plus your **Container Groups**.
- **Action**: Start, Stop, Restart.
- **Cycle**: Once, Daily, Weekly, Monthly, Yearly, Cron.
- **Time (HH:MM)**: local time in the configured timezone.
- **Date** (Day, Month, Year): used for once, monthly, weekly or yearly. For Weekly the Day field becomes a weekday dropdown (Monday-Sunday).
- **Cron String**: shown only for Cron (e.g. `*/5 * * * *`); an unreadable expression is refused on save.
- *(v3.1)* For Restart and Stop: **Only when nobody plays**, **Wait at most (minutes)** (1-720, default 120) and **Warn in Discord before (minutes, 0 = off)** (0-60). See [Task System](Task-System#only-when-nobody-plays).

Buttons: **Create** and **Cancel**. See [Task System](Task-System) for how tasks run.

### Scheduled Tasks

- **Filter**: All Statuses, Active Only, Deactivated, Expired; **Refresh**.
- Columns: ID, Container, Action, Cycle, Schedule Details, Next Run, Status, Active, Last Run Result, Created At, Actions (edit/delete).
- **Edit Scheduled Task** modal: the same fields plus "Task is active".

### Auto-Action System (AAS)

A card with **Manage Auto-Actions** and an inline preview of the rules.

#### AAS Modal

A **System Enabled** switch in the header and four tabs:

- **Rules**: search, **Add New Rule**, list of rules.
- **Execution History**: Time, Rule, Container, Action, Result; Refresh.
- **Global Settings**: Global Cooldown (Seconds, default 30); Protected Containers (default `ddc,portainer`, case-insensitive); **Alert Webhook (optional)** - an ntfy topic, a Gotify URL or any JSON webhook - with **Send**: "only when Discord fails" or "always, alongside Discord"; Save Global Settings.
- **Maintenance**: pause the watchdog for one container (30 min, 1 h, 4 h or 24 h): no notices, no automatic restarts. The pause ends by itself and survives a DDC restart. Also available in Discord (🔧 on a container's admin panel).

#### Rule Editor

**1. Basic Info** - Rule Name; Priority (1-100, default 10, higher executes first).

**2. Trigger Conditions** - **Trigger**: *Discord message* or *Container state (watchdog)*.
- Container state: react when a container stops (it was running), turns unhealthy, restarts repeatedly (Restarts / within minutes, default 3 in 10), uses more CPU than the threshold (default 90 %, of one core or of the whole host), uses more memory than the threshold (90 % for a container with `--memory`, 4096 MB for one without), for at least N minutes (default 5), or has a newer image in the registry (checked every 6 hours; notify only). *(v3.1.1)* Or is a game server nobody plays on, for "nobody online for (minutes)" (5-1440, default 30); such a rule must tick its game servers and can only stop or notify. The ticked target containers are the ones watched (none = all, except for the game-server state).
- Discord message: Monitored Channel ID(s); Allowed User IDs (Whitelist); Required Keyword(s) (all must match); Trigger Keywords (at least one); **Advanced Trigger Options**: Match Mode, Ignore Keywords, Regex Pattern (Python), "Only trigger on webhook messages".

**3. Action & Execution** - Action Type: RESTART, STOP, START, Notification Only (Recreate is shown as "Coming Soon" and disabled); Target Container(s); Delay (Seconds, default 0); Feedback Channel(s). *(v3.1)* For Restart and Stop the same player options as for tasks: only when nobody plays, wait at most, warn before.

**4. Safety Settings** - Cooldown (Minutes, default 1440) with scope "Per container (default)" or "Per rule (all containers)"; "Only run if the container is RUNNING" (default on).

**Test Match Logic (Dry Run)**: paste an example message and press **Check Match**.

---

## System Tab

### Language and Timezone

*   **Web UI Language**: language of this panel (40 languages).
*   **Bot Language**: language of the bot in Discord (same 40 languages).
*   **Timezone**: timezone for the whole container. If you change it and existing tasks were made in another zone, the save asks whether they keep their clock time (10:00 stays 10:00 in the new zone) or their moment.

All three take effect immediately.

### Web UI Authentication

*   **Username**: fixed to `admin`.
*   **New Password** (leave blank to keep the current one) and **Confirm Password**. A new password must be at least 12 characters long.
*   Forgot the password? Run `scripts/reset_password.py` in the container, or remove the `web_ui_password_hash` line from `config.json` and restart: DDC then starts in first-time setup mode, where you log in with `admin` / `setup` and choose a new password on `/setup` (the bot token then has to be entered again).

Four buttons below:

- **Two-Factor Authentication** (dialog)
- **Spam Protection Settings** (dialog)
- **Advanced Settings** (dialog)
- **System Diagnostics** (dialog)

### Two-Factor Authentication

Offered and recommended, never forced. While it is off, a prompt (with "Later") and then a notice appear. Setting it up needs HTTPS: set `DDC_TLS_MODE` to `proxy` (behind your reverse proxy) or `self-signed` and open the panel via `https://`. When it is on, the dialog shows how many recovery codes are left, lets you allow remembering devices, and switches 2FA off with a code or recovery code.

### Spam Protection (Modal)

All settings are saved through their own Save button.

**Global Settings**

| Setting | Default | Description |
| :--- | :--- | :--- |
| **Enable Spam Protection** | Enabled | Master switch |
| **Show Cooldown Messages** | Enabled | Show cooldown warnings |
| **Log Rate Limit Violations** | Enabled | Record spam attempts |
| **Max Commands/Minute** | 20 | Per user (1-100) |
| **Max Button Clicks/Minute** | 30 | Per user (1-100) |

**Command Cooldowns (seconds, 0-300)**

| Command | Default |
| :--- | :--- |
| `/control` | 5 |
| `/serverstatus` & `/ss` | 30 |
| `/info` | 5 |
| `/help` | 3 |
| `/ping` | 3 |
| `/donate` | 5 |


**Button Cooldowns (seconds, 0-300)**

| Button | Default |
| :--- | :--- |
| Start | 10 |
| Stop | 10 |
| Restart | 20 |
| Info | 3 |
| Live Logs | 10 |
| Live Logs Refresh | 5 |
| Mech Donate | 10 |
| Mech History | 5 |
| Mech Details | 5 |
| Mech Display | 3 |
| Mech Story | 5 |
| Mech Music | 8 |
| Admin | 5 |
| Help | 5 |
| Tasks | 5 |
| Task Delete | 5 |
| Edit Info | 3 |
| Protected Info | 3 |
| Protected Info Edit | 3 |

### Advanced Settings (Modal)

Settings marked with the restart badge (Docker Performance, Background Refresh, Scheduler Throughput) take effect after a container restart; the others apply when you save. Saving copies the values into the main form and saves it.

#### Docker Performance

| Setting | Env Variable | Placeholder | Description |
| :--- | :--- | :--- | :--- |
| **Status update loop interval (s)** | `DDC_DOCKER_CACHE_DURATION` | 30 | The status beat (10-300 s): container states for the overviews, player counts, join notices and the watchdog. A channel with a shorter auto-refresh interval makes it faster. |
| **Cache TTL (calculated)** | -- | Auto | Read-only, interval x 2.5 |
| **Docker query cooldown (s)** | `DDC_DOCKER_QUERY_COOLDOWN` | 2 | Minimum time between Docker API calls for the same container |
| **Docker max cache age (s)** | `DDC_DOCKER_MAX_CACHE_AGE` | 300 | Force refresh after this time regardless of TTL |
| **Enable background refresh** | `DDC_ENABLE_BACKGROUND_REFRESH` | Enabled | Web UI auto-refresh of the container list |

#### Background Refresh

| Setting | Env Variable | Placeholder | Description |
| :--- | :--- | :--- | :--- |
| **Refresh interval (s)** | `DDC_BACKGROUND_REFRESH_INTERVAL` | 300 | Web UI container list refresh (30-3600 s; used when the field is empty: 30). Since v3.1 only while the panel is used. |
| **Background refresh limit** | `DDC_BACKGROUND_REFRESH_LIMIT` | 50 | Max containers per refresh cycle |
| **Refresh timeout (s)** | `DDC_BACKGROUND_REFRESH_TIMEOUT` | 30 | Skip slow containers after this timeout |
| **Max containers shown** | `DDC_MAX_CONTAINERS_DISPLAY` | 100 | Web UI display limit |

#### Scheduler Throughput

| Setting | Env Variable | Placeholder | Description |
| :--- | :--- | :--- | :--- |
| **Scheduler check interval (s)** | `DDC_SCHEDULER_CHECK_INTERVAL` | 60 | How often the scheduler checks for due tasks. Recommended: 60-180s |
| **Max concurrent tasks** | `DDC_MAX_CONCURRENT_TASKS` | 3 | Parallel task limit |
| **Task batch size** | `DDC_TASK_BATCH_SIZE` | 5 | Tasks processed per scheduler cycle |

#### Live Logs Settings

| Setting | Env Variable | Placeholder | Description |
| :--- | :--- | :--- | :--- |
| **Auto-refresh interval (s)** | `DDC_LIVE_LOGS_REFRESH_INTERVAL` | 5 | Seconds between live updates (1-30) |
| **Max refresh cycles** | `DDC_LIVE_LOGS_MAX_REFRESHES` | 12 | Live updates per ▶️ press (1-100) |
| **Log lines to fetch** | `DDC_LIVE_LOGS_TAIL_LINES` | 50 | Lines fetched (10-200); *(v3.1.1)* the panel shows as many as fit into 4000 characters |
| **Message timeout (s)** | `DDC_LIVE_LOGS_TIMEOUT` | 120 | Seconds the panel stays after its last use, then it is deleted (30-600). *(v3.1.1: before, the setting had no effect.)* |
| **Enable Live Logs feature** | `DDC_LIVE_LOGS_ENABLED` | Enabled | The 📋 button in a container's info panel (control channels) |
| **Auto-start on button click** | `DDC_LIVE_LOGS_AUTO_START` | Disabled | Start the live updates as soon as 📋 opens the panel |

*(v3.1.1)* The panel is titled "📋 <container>", shows the time as HH:MM:SS in the panel's time zone, and has 🔄 (refresh), ▶️/⏹️ (live updates), 📥 (the last 5000 lines as a `.log` file, sent only to you) and ✕.

#### Docker Timeouts

| Setting | Env Variable | Placeholder | Description |
| :--- | :--- | :--- | :--- |
| **Fast stats timeout (s)** | `DDC_FAST_STATS_TIMEOUT` | 10 | Quick stats timeout |
| **Slow stats timeout (s)** | `DDC_SLOW_STATS_TIMEOUT` | 30 | Extended timeout for slow containers |
| **Container list timeout (s)** | `DDC_CONTAINER_LIST_TIMEOUT` | 15 | Docker list operation timeout |

#### Donation System Control

- **Disable Donation System Key**: a key that removes all donation elements from the Web UI and Discord.
- **Validate Key**, **Buy License**, **Manage Donations** buttons. *(v3.1.1)* **Validate Key** asks the server, which checks by the same list as the save; after a save that switches the donations on or off, the page reloads itself.
- **Donation Management** modal: Total Power, Total Donations, Average Donation, and the Donation History. Deleting a donation adds a compensation event and recalculates levels and costs; a deleted donation can be restored.

When donations are not disabled, **Mech Evolution Difficulty** appears:

- **Static Difficulty Override** toggle: OFF = dynamic costs based on community size (min 1.0x); ON = the slider value. Saved immediately.
- **Evolution Cost Multiplier** slider: 0.5x (Easy) to 2.4x (Hard) in 0.1 steps, default 1.0x.
- Quick buttons: Easy (0.5x), Normal (1.0x), Hard (2.0x).

### System Diagnostics (Modal)

- **Run Port Diagnostics**: runs a check and shows a report.
- **Common Issues & Solutions**: cannot access Web UI (port mapping Host 8374 -> Container 9374), Unraid (set the WebUI port), Docker (`-p 8374:9374`), firewall (open port 8374).
- **View Documentation**: opens `docs/TROUBLESHOOTING.md` on GitHub.

### Backup & Restore

Saves the complete configuration as one `.zip` file, or replaces it with a saved one. The file holds the bot token, the second factor and the password hash **unencrypted** - keep it safe.

- **Panel password (asked again)**, then **Download backup**.
- **Backup file (.zip)**, then **Check backup** shows a preview; **Replace configuration and restart** replaces everything (including the panel password and the second factor from the backup). The previous configuration is kept in `config/backups/`.

### Status Watchdog (Heartbeat)

A collapsible section with an enable toggle.

**How it works (Dead Man's Switch):** every few minutes DDC tells an outside service "I'm still running". If that stops - DDC crashed, the container is stopped, the server is off or has no internet - the service notices and warns you. DDC cannot warn about its own outage, so the warning has to come from outside.

1. Create a free account at Healthchecks.io (or run Uptime Kuma yourself).
2. Create a new check there and copy its ping URL.
3. Paste the URL below and choose the interval.
4. **In Healthchecks.io or Uptime Kuma, choose how you want to be warned** (email, Discord, Telegram, ...). Without this step the service notices the outage but tells no one.

*   **Enable toggle**
*   **Monitoring URL**: must start with `https://` (e.g. `https://hc-ping.com/your-uuid` or an Uptime Kuma push URL). Only a simple GET request is sent.
*   **Ping Interval (Minutes)**: default 5, range 1-60. Recommended: 5 minutes, and about 15 minutes before the service raises an alarm (Healthchecks.io: "Grace Time"), so a single late ping does not wake you.

This heartbeat reports whether DDC itself runs. Watching your *containers* is done by the Auto-Action System's container-state rules.

---

## Logs Tab

- **Log type**: Container Logs, Bot Logs, Discord Bot Logs, Web UI Logs, Application Logs, User Action Log.
- **Auto** (auto-refresh), **Refresh**, **Download**.
- **Debug Level** switch: Debug shows detailed system information, Info shows standard messages. DEBUG lines go to the container log only, never into `discord.log`.
- Display of the last 500 lines of the selected log.
- *(v3.1.1)* A status beat without a problem writes nothing at INFO; the routine lines appear only with Debug Level on.

Every log is bounded (Docker 3 × 10 MB, `discord.log` 6 × 10 MB, `bot_error.log` 4 × 5 MB, user actions 5 MB / 10,000 entries); see [Logs and Their Size](Configuration#logs-and-their-size).

---

## Save Button

**Save Configuration** saves all fields of all tabs via AJAX. Some settings take effect immediately, others show a "Requires restart" badge. Settings with their own save (Channel Translation, Spam Protection, AAS, groups, admin users, 2FA, Backup) are not part of it.

---

## Donation Section (Header)

Visible at the top unless disabled by a key:

- **Buy Me a Coffee** and **PayPal** links.
- **Mech animation** with power bar and evolution progress bar.
- A donation input dialog (amount, donor name, "announce in Discord").
