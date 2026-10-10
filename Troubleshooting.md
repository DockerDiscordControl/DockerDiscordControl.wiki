# Troubleshooting Guide

This guide covers common issues with DockerDiscordControl (DDC) 3.1, using the actual messages from the code and how to fix each one.

The examples use the container name `ddc` (as in `docker-compose.yml`). The Unraid template names the container `dockerdiscordcontrol`, so use that name there.

> **Always run `docker exec` as the `ddc` user** (`docker exec -u ddc ...`). The image has no `USER` line, so a plain `docker exec` runs as root. Files it creates in `config/` then belong to root, and the entrypoint has to repair them at the next start.

> **New in DDC 3.1:** player counts and ⚠️ ([section 7](#7-player-counts-and-join-notices)), notices that remove themselves and panels that close ([section 6](#6-panels-overviews-and-notices)), and game servers that stop when nobody plays ([section 8](#8-scheduled-tasks-and-automatic-stops)). Items marked *v3.1.1* are in the next release and not yet published.

## Contents

- [Quick Diagnostics](#quick-diagnostics)
- [1. Web UI Issues](#1-web-ui-issues)
- [2. HTTPS, Reverse Proxy and 2FA](#2-https-reverse-proxy-and-2fa)
- [3. Discord Bot Connection Issues](#3-discord-bot-connection-issues)
- [4. Container Actions Not Working](#4-container-actions-not-working)
- [5. Slash Commands Not Appearing](#5-slash-commands-not-appearing)
- [6. Panels, Overviews and Notices](#6-panels-overviews-and-notices)
- [7. Player Counts and Join Notices](#7-player-counts-and-join-notices)
- [8. Scheduled Tasks and Automatic Stops](#8-scheduled-tasks-and-automatic-stops)
- [9. Configuration Issues](#9-configuration-issues)
- [10. Permission Errors (PUID/PGID)](#10-permission-errors-puidpgid)
- [11. Docker Socket and the Allowlist Proxy](#11-docker-socket-and-the-allowlist-proxy)
- [12. Unraid-Specific Issues](#12-unraid-specific-issues)
- [13. Startup Errors](#13-startup-errors)
- [14. Backup and Restore](#14-backup-and-restore)
- [15. Logs and Debug Mode](#15-logs-and-debug-mode)
- [16. Emergency Recovery](#16-emergency-recovery)
- [Getting Help](#getting-help)

## Quick Diagnostics

```bash
# Check container status
docker ps | grep ddc

# View last 50 log lines
docker logs ddc --tail 50

# Follow logs in real-time
docker logs ddc -f

# Health, including whether Docker is reachable (no login needed).
# -L follows the redirect to HTTPS when DDC_TLS_MODE=self-signed is set,
# -k accepts the self-signed certificate.
curl -skL http://localhost:9374/health

# Check config file permissions
docker exec -u ddc ddc ls -la /app/config/

# Show the app user's UID, GID and groups (plain "docker exec ddc id" shows root)
docker exec -u ddc ddc id
```

`/health` answers `200` with JSON. The `docker` field tells you how DDC reaches Docker and whether that works:

| `docker.state` | Meaning |
|---|---|
| `ok` | Docker is reachable |
| `proxy_unreachable` | DDC's allowlist proxy socket cannot be opened. Restart the container (see section 11). |
| `docker_unreachable` | The proxy answers but the Docker daemon does not (or, without a proxy, the socket cannot be opened). This is a problem on the host. |
| `error` | Unexpected answer |

`/health` stays `200` when Docker is down, so a "healthy" container can still have a Docker problem. Read the `docker` field.

---

## 1. Web UI Issues

### Cannot Access Web UI

**Check that the Web UI started:**
```bash
docker logs ddc | grep "Starting Web UI"

# Expected (plain HTTP or behind a reverse proxy):
# 🚀 Starting Web UI via Waitress on port 9374...
# With DDC_TLS_MODE=self-signed:
# 🚀 Starting Web UI via werkzeug (TLS) on port 9374...
```

**Internal port:** 9374 by default. It can be changed with `DDC_WEB_PORT` (needed only with host networking when 9374 is taken). With bridge networking, change the host side of the port mapping instead.

**Default port mappings:**
- Unraid Community Apps template: Host `9374` -> Container `9374`
- `docker-compose.yml`: Host `9374` -> Container `9374`

```bash
# Verify port mapping
docker port ddc

# Test from the Docker host
curl -I http://localhost:9374   # or your mapped port
```
What to expect:

| Setup | Answer |
|---|---|
| `DDC_TLS_MODE=off` (default), 2FA off | `302` redirect to `/login` |
| `DDC_TLS_MODE=self-signed` | `301` redirect to `https://...` on the same port |
| `DDC_TLS_MODE=proxy`, request not via the trusted proxy | `403` "DDC runs with DDC_TLS_MODE=proxy: open it through your reverse proxy over HTTPS." |
| 2FA on, plain HTTP | `403` "Two-factor authentication is on, so DDC answers only over HTTPS." |

### Error: `Port 9374 is already in use`

```
Port 9374 is already in use (attempt 1/5) - retrying in 3 s...
🔥 Port 9374 is already in use. With host networking set DDC_WEB_PORT to a free port; with bridge networking change the host port mapping.
```
DDC then terminates itself (`💀 Web UI is not running - terminating DDC so the container gets restarted`), so Docker's restart policy restarts the container.

### Port Diagnostics

After the bot has logged in to Discord, DDC logs a port report:
```bash
docker logs ddc | grep -A 10 "DDC Port Diagnostics"
```
If the Web UI is not listening, it shows:
```
Internal Web UI Port 9374: NOT LISTENING
Web UI service is not listening on port 9374
```
Check the log above it for `Web Server failed to start`. The report always checks port 9374, even when `DDC_WEB_PORT` is set. It does not run while the bot is waiting for a token.

### Login Issues

**First login:**
- While no password is set, log in with username `admin`, password `setup`. You are sent to `/setup`.
- `/setup` requires a password of at least 12 characters with at least three of: lowercase letter, uppercase letter, digit, symbol.
- Or set `DDC_ADMIN_PASSWORD` before the first start (see below).

**Error: `Too many login attempts. Please try again later.` (HTTP 429)**

**Cause:** The login rate limit is 100 per minute per client address. It counts login form posts and requests that carry HTTP Basic credentials. `/setup` has its own, tighter limit of 5 per minute (`Too many setup attempts. Please try again later.`).

**Solution:** Wait 60 seconds. Behind a reverse proxy, set `DDC_TRUSTED_PROXIES` (section 2). Otherwise all users share the proxy's address and its limit.

**Error: `Configuration Unreadable` (HTTP 401)**

Log:
```
SECURITY: The configuration could not be read (...). That is a read error, not a fresh install - the admin/setup first-time login stays closed. Check the permissions on config/ (the app runs as user 'ddc').
```
**Cause:** A config file exists but cannot be read or parsed. DDC then keeps the login and `/setup` closed instead of treating it as a new install.

**Solution:** Fix the permissions (section 10) or the broken file (section 9).

**Password Reset:**

1. **Reset script (for a forgotten password):**
   ```bash
   docker exec -it -u ddc ddc python3 scripts/reset_password.py
   ```
   It asks for the new password twice. Non-interactive:
   ```bash
   docker exec -u ddc -e DDC_ADMIN_PASSWORD='new-password' ddc python3 scripts/reset_password.py
   ```
   The stored bot token is re-encrypted with the new key.

2. **`DDC_ADMIN_PASSWORD` with a new value:** give the variable a value different from the last one and restart (on Unraid: edit the template, Apply). DDC applies it once and every session ends. The same value as before does nothing, so a password changed in the panel is never overridden by an old variable.

3. **First-time setup:** if no password hash is configured, visit `http://your-server:PORT/setup`.

### Session Expiry

- Sessions last up to **7 days** (`PERMANENT_SESSION_LIFETIME`).
- A session that is **idle for 30 minutes** is cleared, and the next page asks you to log in again. The timeout can be changed with `DDC_SESSION_IDLE_TIMEOUT` (seconds, minimum 60).
- Changing the password ends every session.
- Session cookies (`ddc_session`) are `HttpOnly` and `SameSite=Lax`. The `Secure` flag comes from configuration, not from the individual request. It is set with `DDC_TLS_MODE=proxy` or `self-signed`, and for every response while 2FA is on.

---

## 2. HTTPS, Reverse Proxy and 2FA

### `DDC_TLS_MODE`

| Value | Behaviour |
|---|---|
| `off` (default) | Plain HTTP |
| `proxy` | TLS ends at your reverse proxy. Requires `DDC_TRUSTED_PROXIES`. Requests that did not come over HTTPS through a trusted proxy get 403 (except `/health`). |
| `self-signed` | DDC serves HTTPS itself with a certificate in `config/tls/` |

Any other value stops the Web UI:
`Web Server failed to start: DDC_TLS_MODE='...' is not one of off, proxy, self-signed - refusing to start rather than serving plain HTTP where TLS was asked for`

`proxy` without trusted proxies also stops it:
`DDC_TLS_MODE=proxy needs DDC_TRUSTED_PROXIES - the address or range of your reverse proxy. ...`

### Self-signed certificate warnings

With `self-signed` the browser warns about the certificate. That is expected. Compare the fingerprint it shows with the one in the log:
```
🔒 HTTPS with a self-signed certificate (new, valid until 2028-12-31). Trust step: compare the browser's SHA-256 fingerprint with AB:CD:...
```
- The certificate is valid for 825 days and is renewed at startup when less than 60 days are left (`TLS certificate expires ... - renewing it now`).
- DDC learns the addresses the panel is reached on (at most 16) and issues a new certificate naming them (`TLS certificate does not name ... - issuing a new one`, `Certificate reissued for ...`). **Each reissue changes the fingerprint**, so the browser warns again once. To name hosts up front, set `DDC_TLS_HOSTNAMES`.
- Plain `http://` requests to the port are redirected (`301`) to `https://`.

### Behind a reverse proxy: `DDC_TRUSTED_PROXIES`

DDC believes `X-Forwarded-*` only from the addresses or CIDR ranges in `DDC_TRUSTED_PROXIES` (comma-separated, e.g. `172.18.0.0/16`). Without it the log says:
```
Forwarded headers ignored (DDC_TRUSTED_PROXIES not set)
```
Then the action log shows the proxy's address instead of the client's, and all clients share the proxy's rate limit. An invalid entry is reported and skipped:
`DDC_TRUSTED_PROXIES: '<entry>' is not an address or range - ignored`

### Two-factor authentication (2FA)

- 2FA is offered, never forced. Setting it up requires HTTPS (`DDC_TLS_MODE=proxy` or `self-signed`).
- **While 2FA is on, DDC answers only over HTTPS.** Plain HTTP gets 403:
  ```
  Two-factor authentication is on, so DDC answers only over HTTPS.
  Open the panel through your reverse proxy, or set DDC_TLS_MODE.
  ```
- Codes are limited to 5 attempts per minute per address.
- 10 recovery codes are shown once, at setup. Each works once.

**Lost phone, still have a recovery code:** enter the recovery code instead of the six-digit code.

**Switched TLS off after enabling 2FA:** switching 2FA off works over plain HTTP with the panel password and a current code:
```bash
curl -u admin -d code=123456 http://<host>:<port>/security/2fa/disable
```

**Break-glass (lost phone and lost recovery codes):** run on the Docker host:
```bash
docker exec -it -u ddc ddc python3 scripts/disable_2fa.py
```
It prints `Two-factor authentication is now OFF. The old state is kept as .../two_factor.json.removed-<timestamp>`. Log in with the password and set 2FA up again. Renaming the file back restores the old 2FA state.

**Error `The two-factor state cannot be read; see the DDC log.` (HTTP 503):** `config/two_factor.json` is unreadable. The panel stays closed until the file is fixed or moved aside (for example with `disable_2fa.py`).

---

## 3. Discord Bot Connection Issues

### Error: `FATAL: Bot token not found or could not be decrypted.`

**Full log message:**
```
FATAL: Bot token not found or could not be decrypted.
Please configure the bot token in the Web UI or check the configuration files.
```

**Cause:** No usable bot token was found. DDC checks these sources in order:
1. `DISCORD_BOT_TOKEN` environment variable
2. The token decrypted when the configuration was loaded (`config.json`, saved by the Web UI)
3. The ConfigService, reloaded (pre-decrypted token, then decrypting the stored token)
4. A plaintext `bot_token` in the legacy `config/bot_config.json` (fallback only)
5. Manual decryption from `bot_config.json` + `web_config.json`

**Solutions:**

1. **Set the token via the Web UI:** log in, open the **Discord** tab, enter the **Bot Token** and save.

2. **Set the token via environment variable:**
   ```yaml
   environment:
     - DISCORD_BOT_TOKEN=your-token
   ```

3. **Check if the token was regenerated:** A token regenerated in the Discord Developer Portal replaces the old one. Enter the new token.

**Note:** DDC checks again every 60 seconds (`DDC_TOKEN_RETRY_INTERVAL`), indefinitely by default (`DDC_TOKEN_MAX_RETRIES=0`). The Web UI stays available, so you can enter the token while the bot waits. Repeats are logged less and less often: `Still no usable bot token after N attempts (M minutes). Configure it in the Web UI - DDC keeps checking every 60 s.`

**A plaintext bot token is encrypted automatically** *(v3.1.0)* once a Web UI password exists: when the password is set, on every save and at the next start. A `config.json` that changes after the first start is expected.

### Info: `No DISCORD_BOT_TOKEN in the environment - reading the token from the configuration`

**Cause:** Informational only. Entering the token in the Web UI is the normal way. No action is needed.

### Error: `FATAL: Discord rejected the bot token (invalid or reset token).`

**Cause:** Discord refused the token at login: it is wrong, was reset or was revoked.

The next line tells you where to fix it:
- `Fix the bot token in the Web UI - DDC restarts automatically as soon as a new token is saved.`
- or, when the token comes from the environment: `The token comes from the DISCORD_BOT_TOKEN environment variable - fix it in the container settings and recreate the container.`

The container keeps running with the Web UI available. When a new token is saved, DDC logs `New bot token detected - restarting DDC to log in again...`.

**Solutions:**
- Verify or regenerate the token in the [Discord Developer Portal](https://discord.com/developers/applications)
- Make sure the complete token was copied

### Error: `FATAL: Required privileged intents (Server Members Intent, Message Content Intent) are not enabled for this bot in the Discord Developer Portal.`

**Cause:** DDC requests the **Server Members** and **Message Content** privileged intents, and they are not enabled for the bot.

**Solution:**
1. Go to the [Discord Developer Portal](https://discord.com/developers/applications)
2. Select your bot application
3. Open "Bot" in the sidebar
4. Under "Privileged Gateway Intents", enable **Server Members Intent** and **Message Content Intent**
5. Save. DDC retries the login automatically (`DDC retries the login automatically in about N s (or restart the container)`). The Web UI stays available in the meantime.

### Error: `All token decryption methods failed`

**Cause:** DDC found no token it could use. The stored token is encrypted with a key derived from the Web UI password hash. If the two no longer belong together (a hand-edited config, an interrupted password change), decryption fails. You then see `Could not get the bot token from the ConfigService (...). Fix it in the Web UI - the bot keeps retrying.`

**Solutions:**
- Re-enter the token on the **Discord** tab of the Web UI
- Or set `DISCORD_BOT_TOKEN`
- Change the password only through the Web UI or `scripts/reset_password.py`. Both re-encrypt the token with the new key.

---

## 4. Container Actions Not Working

### Start/Stop/Restart Buttons Do Not Work

1. **Check Docker access** (see section 11 and `/health`)

2. **Verify allowed actions:** Each container must be active and have its permitted actions set. Check on the **Containers** tab, or in the container file:
   ```bash
   docker exec -u ddc ddc cat /app/config/containers/<container_name>.json
   # Look for: "active": true and "allowed_actions": ["status", "start", "stop", "restart"]
   ```

3. **Check channel permissions:** Container actions are limited by both container-level AND channel-level permissions. The Discord channel needs the `control` command enabled (**Discord** tab, channel settings).

4. **One action per container at a time:** while an action on a container is still running (up to 120 s), another press is refused with `⏳ An action on <name> is still running - wait until it is done.`

### Discord Interaction Timeouts

**Symptom:** "This interaction failed" in Discord.

**Cause:** Discord expects a quick response. If the Docker API is slow, the interaction may time out.

**Solutions:**
1. Check Docker daemon responsiveness on the host:
   ```bash
   time docker ps
   ```
2. Adjust the timeouts in **Advanced Settings**: Fast stats timeout, Slow stats timeout, Container list timeout (the fields show 10, 30 and 15 seconds as placeholders).

---

## 5. Slash Commands Not Appearing

**Cause:** DDC registers slash commands as guild commands. It needs a configured Guild ID.

**Diagnostic steps:**

1. **Check that the guild ID is configured:**
   ```bash
   docker logs ddc | grep -i "guild"
   ```
   If you see `No guild ID configured, skipping command synchronization`, set the Guild ID in the channel settings on the **Discord** tab. It requires a restart.

2. **Verify the bot's invite:** The in-app bot setup guide uses the scopes `bot` and `applications.commands` and the permission "Use Slash Commands", among others.

3. **Check for sync errors:**
   ```bash
   docker logs ddc | grep -i "sync.*command\|command.*error"
   ```
   `Error syncing commands: ...` is followed by a fallback that registers the commands one by one.

4. **Force re-registration:** restart the container:
   ```bash
   docker restart ddc
   ```

---

## 6. Panels, Overviews and Notices

### A notice disappeared, or the overview was posted again

Since v3.1.0 every public message of DDC except the status and control overviews has a lifetime: an auto-action or watchdog notice 1 hour, a player join notice 30 minutes, a player warning until 15 minutes after the moment it announces, a bulk action summary 5 minutes, a donation thank-you 24 hours, the notice of a new DDC version 7 days. The scheduled donation reminder stays. The lifetimes survive a restart (`config/message_lifetimes.json`).

The overview stays where it is while only such notices stand below it. When a person, another bot or a webhook writes under it, it is posted anew at the bottom after the channel's inactivity time (**Discord** tab, channel table). See [Message Lifetimes](Configuration#message-lifetimes).

### My private panel vanished

Panels only you can see close after at most 10 minutes without use (the container and group admin panel after 5) and are deleted. Panels left open when DDC restarted are deleted at the next start, as long as Discord still allows it (15 minutes). "This interaction failed" on an old panel means it outlived Discord's 15 minutes: open it again.

*(v3.1.1, not yet released)* The live-log panel and a container's info panel follow the same rule. Up to v3.1.0 they could stay behind and had to be dismissed by hand.

### The live-log panel (📋)

📋 is in a container's info panel (ℹ️) in a control channel. If it answers `❌ Live Logs are currently disabled by the administrator.`, switch on **Enable Live Logs feature** in **Advanced Settings**.

*(v3.1.1, not yet released)* 🔄 refreshes, ▶️ starts live updates, and 📥 sends the last 5000 lines as a `.log` file, only to you. The panel closes after **Message timeout (s)** (30 to 600 s, 120 by default) without use. Live updates end at the latest when one more timeout would no longer fit into Discord's 15 minutes; ▶️ starts them again.

---

## 7. Player Counts and Join Notices

### The player count shows nothing

1. **Players** must be ticked for the container on the **Containers** tab, and player counts must be on in **Advanced Settings** (`DDC_ENABLE_OPENGSQ`, on by default).
2. A running container that has never answered is asked every minute for 15 minutes, then left alone. A server that answered before and then fell silent is asked again every 30 minutes.
3. Satisfactory and Palworld deliver the count only with their token. While it is missing, the container's Info button glows and its info dialog says `The player count still needs: <field>`.
4. A query port outside 1-65535 is refused when you save.

Details: [Info Display and Player Counts](Info-Display-and-Player-Counts).

### ⚠️ instead of 🟢 ("Game not answering")

The container runs, but the game in it does not answer its player query. Check the game server's own log (`docker logs <game container>`); the container may be up while the game crashed or is still loading.

### Join notices do not appear

- The channel needs **Player joins** ticked (**Discord** tab, channel table); it is off by default.
- The container needs **Players** ticked and **Announce player joins** on in its info dialog (on by default).
- Nobody is announced for being online when the bot starts. Games that only count players (Icarus, Satisfactory) are announced by count: `👋 A player joined Icarus (3/8)`.

---

## 8. Scheduled Tasks and Automatic Stops

1. **Verify the task is active:** check under **Automation**, or in the task file:
   ```bash
   docker exec -u ddc ddc cat /app/config/tasks.json
   # Each task: "is_active": true
   ```

2. **Check the schedule:** Tasks run once, daily, weekly, monthly or yearly, or by a cron expression. For cron, test the expression, e.g. at [crontab.guru](https://crontab.guru). A monthly task on the 29th-31st runs on the last day of shorter months.

3. **Check container and channel permissions:** Task actions are limited by both the container's `allowed_actions` AND the channel's enabled commands.

4. **Check the task's timezone:** Each task stores the timezone it was created in (`timezone_str` in `tasks.json`). The container's `TZ` variable says nothing about a task. When you change the panel's timezone, DDC asks whether existing tasks keep their clock time or their moment.

5. **Turn on debug logging:** on the **Logs** tab, switch on **Debug Level** (it applies immediately, no Save needed) and watch the logs:
   ```bash
   docker logs ddc -f | grep -i "scheduler\|task"
   ```

### A task ran late, or not at all after a restart

- A restart or stop with **Only when nobody plays** waits until the player count is 0, at the latest for **Wait at most (minutes)**, and only then acts. See [Task System](Task-System#only-when-nobody-plays).
- A task late by more than `max(3 x check interval, 300)` seconds (plus its wait time) is not run: it is marked failed with `Missed scheduled time ... not executed`, and a recurring task moves to its next run.
- A run that a DDC restart interrupted is not repeated: the task moves to its next run, and a one-time task is switched off.

### "There is no day 31 in February."

*(v3.1.1, not yet released)* The task dropdowns in Discord offer only dates that exist (after the 31st, seven months; 29 February for a one-time task only in leap years), and **Create Task** refuses an impossible date from a panel opened before. 29 February stays possible for a yearly task and runs on the 28th in ordinary years.

### My game server stopped by itself

Two features stop a game server on purpose:

- a scheduled task or an auto-action with **Only when nobody plays** *(v3.1.0)*;
- *(v3.1.1, not yet released)* a watchdog rule "a game server nobody plays on" (**Auto-Actions**, trigger "Container state"), which stops a server after the set minutes without players.

The notice in Discord and the action log name the rule. A player count DDC cannot read counts as **empty**, so a server whose count cannot be read is stopped that many minutes after every start; the rule editor warns about this when you save. See [Container Watchdog](Container-Watchdog) and [Auto-Action System](Auto-Action-System).

---

## 9. Configuration Issues

### JSON Parse Errors

**Log message:**
```
Invalid JSON in /app/config/<filename>.json: <json error details>
```

**Cause:** A configuration file contains invalid JSON (syntax error, truncation, corruption).

**Solution:**
1. Validate the file:
   ```bash
   docker exec -u ddc ddc python3 -m json.tool /app/config/config.json
   ```
2. Look for the copies DDC keeps:
   ```bash
   docker exec -u ddc ddc ls -la /app/config/config.json.bak /app/config/backups/
   ```
   - `config.json.bak` is the previous `config.json`, copied before every save.
   - `backups/before-restore-*.zip` holds the configuration as it was before each restore (the last 5).
3. Restore the file from one of these or from your own backup (section "Backup and Restore").

### File Access Errors

**Log message:**
```
File access error loading /app/config/<filename>.json: [Errno 13] Permission denied
```

**Cause:** The container user cannot read the config file. This is often a file created by `docker exec` without `-u ddc`.

**Solution:** Restart the container. The entrypoint repairs entries `ddc` cannot use. If it cannot (NFS/SMB), fix the ownership on the host (section 10).

### Config Layout

Under `/app/config/`:
- `config.json` and related JSON files: main settings
- `containers/<name>.json`: one file per container (`active`, `allowed_actions`)
- `channels/`: channel configuration
- `tasks.json`: all scheduled tasks, in one file
- `two_factor.json`: 2FA state (only while 2FA is on)
- `tls/`: self-signed certificate (only with `DDC_TLS_MODE=self-signed`)

The entrypoint creates the `info/`, `tasks/` and `channels/` directories if they are missing.

### Configuration Not Saving

**Cause:** Usually a permission issue. DDC writes config files atomically (write to temp file, then rename), which needs write permission on the config directory.

**Solutions:**
1. Check that the volume is mounted correctly:
   ```yaml
   volumes:
     - ./config:/app/config
   ```
2. Fix permissions (see section 10)
3. Verify **as the ddc user** (as root the test always succeeds):
   ```bash
   docker exec -u ddc ddc touch /app/config/test.txt && \
   docker exec -u ddc ddc rm /app/config/test.txt && \
   echo "Write OK"
   ```

### Donation key "invalid"

*(v3.1.1, not yet released)* **Validate key** in **Advanced Settings** asks DDC, which checks by the same list as the save. `The key could not be checked. Please try again.` means the panel could not reach DDC (an expired session, the network), not that the key is wrong. A key the save refuses is named in the save message: `The donation key was not accepted and was not saved`. Up to v3.1.0 the button checked its own copy of the key list, which lacked one key: if it says "invalid" for a key you bought, save anyway and read the save message.

---

## 10. Permission Errors (PUID/PGID)

The entrypoint starts as root. It creates a `ddc` user with the UID/GID from `PUID` and `PGID` (default 1000/1000) and checks the data directories (`/app/config`, `/app/logs`, `/app/cached_displays`, `/app/cached_animations`, `/app/assets`). Only entries that `ddc` cannot use are handed over to it. The repair never follows a link. It then tests that `ddc` can write to `/app/config`. **Of these permission steps only the write test is fatal:** failed repairs are logged as warnings, and startup continues to the write test. (Invalid PUID/PGID values stop the start earlier, see below.)

### Error: `PERMISSION ERROR - CANNOT WRITE TO CONFIG`

**Message from entrypoint.sh (abbreviated):**
```
===============================================================
   PERMISSION ERROR - CANNOT WRITE TO CONFIG
===============================================================

User ddc (UID 1000) cannot write to /app/config

Diagnostic information:
  User info: ...
  Volume:    ...

This commonly occurs on NAS systems where volumes are owned
by a specific user (e.g., 'nobody' on Unraid).

SOLUTIONS (try in order):

  1. Set PUID/PGID to match your volume owner:
     - Check owner: ls -ln /path/to/your/appdata/ddc
     - Set environment variables to match:
         PUID=<owner_uid>
         PGID=<owner_gid>

  2. Fix permissions on the host:
     chown -R <uid>:<gid> /path/to/your/appdata/ddc

  3. Last resort (less secure):
     chmod -R 777 /path/to/your/appdata/ddc
...
```
It is followed by `FATAL ERROR` / `Cannot continue without write access to config directory`.

**Cause:** The container user cannot write to the mounted config volume. This is the most common issue on NAS systems.

**Solution:** Set `PUID` and `PGID` to match the owner of your appdata directory. The entrypoint prints these defaults as hints:

| System | PUID | PGID | User:Group |
|--------|------|------|------------|
| Unraid | 99 | 100 | nobody:users |
| Synology | 1026 | 100 | |
| TrueNAS | 568 | 568 | apps:apps |
| QNAP | 1000 | 1000 | |
| Standard Linux | 1000 | 1000 | |

```yaml
# docker-compose.yml
environment:
  - PUID=99    # Match your system
  - PGID=100
```

To find the correct values, check ownership on the host:
```bash
ls -ln /path/to/your/appdata/ddc
# The third and fourth columns are UID and GID
```

> Do not pick a `PGID` equal to the Docker socket's group. That gives DDC the raw socket and bypasses the allowlist proxy (see section 11).

### Error: `PUID must be a positive integer, got: '<value>'` (or `PGID ...`)

**Cause:** The value contains something other than digits, for example quotes. Surrounding whitespace is removed automatically, so `PUID= 99` works.

**Solution:** Use plain integers:
```yaml
environment:
  - PUID=99     # Correct
  # - PUID="99" # Avoid quoting in some Docker UIs
```

### Error: `PUID/PGID too large (max 65534)` / `PUID must be between 1 and 65534` / `PGID must be between 0 and 65534`

**Cause:** The first message appears for values longer than five digits. The other two appear for five-digit values above 65534.

**Solution:** Use a PUID of 1-65534 and a PGID of 0-65534. PGID 0 is accepted with the warning `PGID=0 detected - using ROOT group!`.

### Error: `Cannot write to /app/config` (non-root startup)

**Full message:**
```
===============================================================
   PERMISSION ERROR
===============================================================
Cannot write to /app/config as uid=1000(ddc) gid=1000(ddc) ...

If you used --user flag, ensure the volume has correct permissions.
Otherwise, set PUID/PGID environment variables.

Example for Unraid: PUID=99 PGID=100
===============================================================
```

**Cause:** The container was started with `--user` (or `user:` in compose). That skips the entrypoint's root phase: no permission setup, and **no Docker allowlist proxy** (see section 11). PUID/PGID are then ignored:
```
[DDC] WARNING: PUID=99 was set but running as UID 1000
[DDC] WARNING: PUID/PGID are ignored when using --user flag
```

**Solution:** Remove `--user` and use `PUID`/`PGID` instead.

### Warning: `PUID=0 detected - running as ROOT user!`

**Cause:** `PUID` was set to 0, so the application runs as root inside the container.

**Solution:** This is a security risk. Use a non-root user:
```yaml
environment:
  - PUID=1000
  - PGID=1000
```

### Warning: `Could not fix entries in /app/config (e.g. <path>) - NFS/SMB restrictions?`

It is followed by:
```
[DDC] WARNING: Some chown operations failed
[DDC] WARNING: Will verify actual write access next...
```

**Cause:** The volume is on a network filesystem (NFS, SMB/CIFS) that does not allow ownership changes.

**Solution:** Set `PUID`/`PGID` to match the volume owner instead of relying on the repair. The write test that follows decides whether the container starts.

### Root-owned files after `docker exec`

Running a script with `docker exec` without `-u ddc` creates root-owned files. The entrypoint finds and repairs them at the next start (look for `entries not usable by UID=..., GID=... (e.g. ...) (needs fix)`). To avoid them, always use `docker exec -u ddc`.

> The old `fix_permissions.sh` is **not in the image**. `docker exec ddc /app/scripts/fix_permissions.sh` fails. Restarting the container runs the ownership repair.

---

## 11. Docker Socket and the Allowlist Proxy

Since v3.0, DDC does not talk to the Docker socket itself. Inside the container, a separate user `ddcproxy` (UID/GID 2375) runs an **allowlist proxy**. Only this user joins the socket's group. DDC (user `ddc`) reaches Docker only through `/run/ddc-proxy/docker.sock` (`DOCKER_HOST` is set to it in the image).

The proxy passes only `_ping`, `version`, container list/inspect/logs/stats, container start/stop/restart and a read-only image inspect. Everything else, such as `create`, `exec` or `/info`, is refused with 403.

Healthy startup lines:
```
[DDC] Docker socket GID: 999
[DDC] Added ddcproxy to docker group (docker, GID 999)
[DDC] Docker allowlist proxy listening on /run/ddc-proxy/docker.sock
[DDC] Docker access: through the allowlist proxy
```

### Warning: `Docker socket not found at /var/run/docker.sock`

**Full message from entrypoint.sh:**
```
[DDC] WARNING: Docker socket not found at /var/run/docker.sock
[DDC] WARNING: Docker operations will not work!
[DDC] WARNING: Mount the socket with: -v /var/run/docker.sock:/var/run/docker.sock
```
followed by `Docker socket not mounted - the allowlist proxy is not started` and `Docker socket not mounted - container control will not work`.

**Cause:** The Docker socket is not mounted into the container.

**Solution:** Add the socket mount:
```yaml
volumes:
  - /var/run/docker.sock:/var/run/docker.sock:ro
```
The shipped `docker-compose.yml` mounts it `:ro`. That protects the socket file, not the API behind it. The proxy is what limits what DDC can ask for.

### Error: `Docker allowlist proxy did not come up within 5s`

Related messages:
```
[DDC] ERROR: Allowlist proxy missing at /opt/ddc-proxy/allowlist_proxy.py - Docker control will not work
[DDC] docker proxy exited - restarting in 2s
[DDC] ERROR: Docker allowlist proxy is not listening on /run/ddc-proxy/docker.sock - container control
[DDC] ERROR: does not work until it is back. DDC does NOT fall back to the raw socket.
[DDC] ERROR: Docker allowlist proxy socket not usable - container control will not work
```

**Cause:** The proxy process did not start or keeps exiting. A loop restarts it every 2 seconds. DDC deliberately does **not** fall back to the raw socket. `/health` then reports `docker.state: proxy_unreachable`.

**Solution:** Read the lines around it in `docker logs ddc` for the proxy's own error, then restart the container. "Allowlist proxy missing" means the image is damaged. Pull a fresh image.

### Error: `Could not add ddcproxy to group <group>` / `Could not create group for Docker socket GID <gid>`

**Cause:** The entrypoint could not give the proxy user the socket's group. It logs `Docker operations may fail`, and every Docker call through the proxy then fails.

**Solution:** Check the socket on the host (`ls -ln /var/run/docker.sock`) and restart the container.

If the socket belongs to the root group (GID 0), the entrypoint adds `ddcproxy` to `root`. It logs:
```
[DDC] WARNING: Docker socket owned by root group (GID 0) - adding ddcproxy to it
```
This is expected. If it also logs `Could not add ddcproxy to group root - Docker operations may fail`, Docker control will not work.

### Warning: `Could not determine Docker socket GID`

**Cause:** The entrypoint could not read the group of the socket file.

**Solution:** This is unusual, and it is followed by `Docker operations may fail`. Check `/health` after startup.

### Warning: `SECURITY: ddc can open /var/run/docker.sock directly - the allowlist proxy`

```
[DDC] WARNING: SECURITY: ddc can open /var/run/docker.sock directly - the allowlist proxy
[DDC] WARNING: does not bind DDC. Check the socket's mode on the host (should be 660).
```
The web panel also shows a red notice to logged-in users: *"SECURITY: DDC can open the Docker socket directly, so the allowlist proxy restricts nothing. Check the socket on the host: its group must not be your PGID or 2375, and its mode should be 660 (not 666)."*

**Cause:** DDC could bypass the proxy, for one of these reasons:
- the socket has mode `666` on the host
- your `PGID` equals the socket's group. The log also says: `PGID equals the Docker socket's GID (<gid>): ddc can reach the socket` / `directly, past the allowlist proxy. Use a PGID other than <gid>.`
- the socket's group is `2375`, the proxy user's own group. The log says: `SECURITY: the Docker socket's group (2375) is the proxy user's own group -` / `ddc can open the socket directly, past the allowlist proxy.`

DDC still starts. The warning is loud on purpose instead of refusing to start.

**Solution:** Give the socket mode `660` and its usual `docker` group on the host, and choose a `PGID` different from that group.

### Warning: `Docker access: RAW socket, no allowlist proxy (container started with --user?)`

```
[DDC] WARNING: Docker access: RAW socket, no allowlist proxy (container started with --user?)
[DDC] WARNING: Start without --user and use PUID/PGID so the proxy can run.
```

**Cause:** With `--user` there is no root phase, so no proxy can run. DDC then uses the raw socket. This is the only case where it does.

**Solution:** Remove `--user` (or `user:` in compose) and set `PUID`/`PGID`.

### Error: `Docker socket: NO ACCESS - container control will not work`

**Cause:** This appears only on the `--user` path. The user you started the container as cannot read or write the raw socket.

**Solution:** Start without `--user` and use `PUID`/`PGID`, so the proxy handles socket access.

### 403 / 502 / 503 from the proxy

When DDC (or anything else inside the container using `DOCKER_HOST`) asks for something that is not on the allowlist, the proxy logs:
```
docker proxy: DENIED POST /containers/create
```
and answers `403` with `{"message": "endpoint not allowed (DDC docker proxy)"}`. Other refusals:

| Status | Message | Meaning |
|---|---|---|
| 403 | `endpoint not allowed` | Method, path or a query parameter is not on the allowlist |
| 403 | `request bodies are not allowed` / `streamed bodies and upgrades are not allowed` | DDC's calls carry no body |
| 400 | `malformed request` / `bad content-length` | Request could not be parsed safely |
| 502 | `docker daemon unreachable` | The proxy is up, Docker is not (`/health`: `docker_unreachable`) |
| 503 | `too many connections` | More than 64 concurrent connections |

A 403 for one of DDC's own buttons is a bug. Please report it together with the `DENIED` line.

---

## 12. Unraid-Specific Issues

### Port Mapping

The Unraid Community Apps template maps host port **9374** to container port **9374**. If you cannot access the Web UI:

1. Go to Unraid Web UI -> Docker tab
2. Click on your DDC container
3. Check the "Web UI Port" mapping
4. Open the Web UI at `http://<UNRAID-IP>:9374` (or the host port you chose)

If the port is already in use, change the host port to any free port while keeping container port 9374.

The Community Apps template has no fields for `DDC_TLS_MODE`, `DDC_TRUSTED_PROXIES` or `DDC_WEB_PORT` yet. Add them with **Add another Path, Port, Variable, Label or Device** > **Variable**, with the variable name as Key.

### Permissions on Unraid

Unraid uses `nobody:users` (UID 99, GID 100). The template sets these by default:
```
PUID=99
PGID=100
```

Or fix ownership on the Unraid console:
```bash
chown -R nobody:users /mnt/user/appdata/dockerdiscordcontrol
```

---

## 13. Startup Errors

### Error: `su-exec not found`

**Log (the write test runs first and fails):**
```
[DDC] ERROR: su-exec not found!
[DDC] ERROR: The container image may be corrupted.
[DDC] ERROR: Please pull a fresh image: docker pull dockerdiscordcontrol/dockerdiscordcontrol

===============================================================
   FATAL ERROR
===============================================================
Cannot continue without write access to config directory
===============================================================
```

**Cause:** The container image is corrupt or was modified.

**Solution:** Pull a fresh image:
```bash
docker pull dockerdiscordcontrol/dockerdiscordcontrol:latest
```
Do not work around it with `--user`. That also disables the Docker allowlist proxy.

### Error: `Web Server failed to start`

**Log message:**
```
🔥 Web Server failed to start: <error details>
💀 Web UI is not running - terminating DDC so the container gets restarted
```

**Common causes:**
- An invalid `DDC_TLS_MODE`, or `DDC_TLS_MODE=proxy` without `DDC_TRUSTED_PROXIES` (section 2)
- The port is still in use after five attempts (section 1)
- A Python import error, meaning the image is damaged. Pull a fresh image.

DDC exits on purpose, so Docker's restart policy restarts it. Without a restart policy the container stays stopped.

### Error: `Bot crashed: <error>`

**Log message:**
```
💀 Bot crashed: <error details>
```

**Cause:** An unhandled exception in the Discord bot. A rejected token or missing intents do **not** end up here: those keep the Web UI running and wait (section 3).

**Solution:** Check the full traceback in the logs and in `/app/logs/bot_error.log`.

---

## 14. Backup and Restore

The panel's **System** tab has **Backup & Restore**:
- Every step asks for the panel password again (5 attempts per minute per address).
- A restore has two steps. The uploaded file is checked and described first, and applied only after a second confirmation with the password.
- The configuration being replaced is kept as `config/backups/before-restore-<timestamp>.zip` (the last 5 are kept).
- After a restore DDC restarts its own container.

The backup file is **not encrypted**. It contains the bot token, the 2FA secret and the password hash, so store it safely.

A refused upload names the reason, for example `the archive has no DDC backup manifest - it was not made by DDC` or `the backup holds no config.json`.

---

## 15. Logs and Debug Mode

### Log File Locations

DDC logs are available via `docker logs` and as files in `/app/logs` (mount it to keep them):

| Location | Content | Limit |
|----------|---------|-------|
| `docker logs ddc` | Everything: entrypoint, proxy, Web UI and bot. DDC is one process. A rebuild empties it. | 3 x 10 MB with the shipped `docker-compose.yml` (and with Unraid's Docker log rotation); unlimited when the container was started without `--log-opt` |
| `/app/logs/discord.log` | INFO and above from all DDC modules | 6 files x 10 MB |
| `/app/logs/bot_error.log` | ERROR and above only. Survives a rebuild. | 4 files x 5 MB |
| `/app/logs/user_actions.log` | Action log (who did what). Also downloadable in the panel. | Rotates at 5 MB; the panel keeps the last 10,000 actions |

Access log files directly:
```bash
docker exec -u ddc ddc cat /app/logs/bot_error.log
```

Or from the host if logs are volume-mounted:
```bash
# Unraid
cat /mnt/user/appdata/dockerdiscordcontrol/logs/bot_error.log
```

If `/app/logs` is not writable, the log says `File logging disabled - cannot write to ... Logging to the console only.` The entrypoint warns `Cannot write to /app/logs` / `File logging will be disabled`.

### Debug Level

On the **Logs** tab, switch on **Debug Level**. It is stored and applied immediately (no Save needed) and switches DDC's logging from INFO to DEBUG. Switch it off again afterwards.

DEBUG lines appear in `docker logs` only; `discord.log` keeps INFO and above.

*(v3.1.1, not yet released)* A minute without a problem writes nothing at INFO: the routine lines of the status beat (bulk fetch, server order, cache) are DEBUG, and the beat's summary reaches the normal log only when something failed.

### Filtering Logs

```bash
# Bot connection issues
docker logs ddc | grep -i "discord\|bot\|guild\|token"

# Configuration issues
docker logs ddc | grep -i "config\|permission\|save\|json"

# Task scheduler issues
docker logs ddc | grep -i "scheduler\|task\|cron"

# Docker operations and the allowlist proxy
docker logs ddc | grep -i "docker\|container\|socket\|proxy"

# Security warnings
docker logs ddc 2>&1 | grep "SECURITY"

# Errors only
docker logs ddc 2>&1 | grep -i "error\|exception\|failed\|fatal"
```

---

## 16. Emergency Recovery

### Backup and Reset Configuration

```bash
# 1. Stop the container
docker stop ddc

# 2. Backup everything
cp -r /path/to/ddc/config /path/to/ddc/config.backup.$(date +%Y%m%d)

# 3. Remove main config only (keeps containers/, channels/, tasks.json)
rm /path/to/ddc/config/config.json

# 4. Or complete reset (removes all config, including tasks.json, the 2FA state and the TLS certificate;
#    keeps the Mech and the donation history in mech/ and progress/)
rm -rf /path/to/ddc/config/*.json /path/to/ddc/config/containers /path/to/ddc/config/channels /path/to/ddc/config/tls

# 5. Restart and reconfigure (first login: username admin, password setup)
docker start ddc
# Visit http://your-server:PORT/setup
```

Going back to v2.4.1 after v3.0 is not supported. Keep a copy of `config/` before upgrading.

### Validate JSON Files

```bash
# Check all JSON files for syntax errors
docker exec -u ddc ddc sh -c 'for f in /app/config/*.json /app/config/*/*.json; do python3 -m json.tool "$f" > /dev/null 2>&1 || echo "INVALID: $f"; done'
```

### Fresh Install

```bash
# Stop and remove container
docker stop ddc && docker rm ddc

# Pull latest image
docker pull dockerdiscordcontrol/dockerdiscordcontrol:latest

# Create fresh directories
mkdir -p /path/to/ddc/config /path/to/ddc/logs

# Start fresh (no --user: use PUID/PGID so the Docker allowlist proxy can run)
docker run -d \
  --name ddc \
  --restart unless-stopped \
  --log-opt max-size=10m \
  --log-opt max-file=3 \
  -p 9374:9374 \
  -e PUID=1000 \
  -e PGID=1000 \
  -v /path/to/ddc/config:/app/config \
  -v /path/to/ddc/logs:/app/logs \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  dockerdiscordcontrol/dockerdiscordcontrol:latest

# Visit http://your-server:9374 and log in with username admin, password setup
```

Keep the two `--log-opt` lines: without them Docker keeps the container log forever.

---

## Getting Help

When reporting issues, include:

1. **System:** Platform (Unraid, Synology, Linux, etc.) and Docker version
2. **DDC version:** shown in the container startup banner (`Version: X.Y.Z`)
3. **Logs:** `docker logs ddc --tail 100` (remove any tokens!) and `/app/logs/bot_error.log`
4. **Health:** `curl -skL http://localhost:9374/health` (logged in with `-u admin`, the answer also names the version)
5. **Config permissions:** `docker exec -u ddc ddc ls -la /app/config/`
6. **Steps to reproduce:** What you did and what you expected

**Support channels:**
- [GitHub Issues](https://github.com/DockerDiscordControl/DockerDiscordControl/issues) for bug reports
- [GitHub Discussions](https://github.com/DockerDiscordControl/DockerDiscordControl/discussions) for questions
