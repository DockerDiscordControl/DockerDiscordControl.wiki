# Troubleshooting Guide

This guide covers common issues with DockerDiscordControl (DDC), using actual error messages from the codebase and their solutions.

## Quick Diagnostics

```bash
# Check container status
docker ps | grep ddc

# View last 50 log lines
docker logs ddc --tail 50

# Follow logs in real-time
docker logs ddc -f

# Check config file permissions
docker exec ddc ls -la /app/config/

# Check container user identity
docker exec ddc id
```

---

## 1. Permission Errors (PUID/PGID)

DDC's entrypoint creates a `ddc` user with the UID/GID specified by the `PUID` and `PGID` environment variables (default: 1000/1000). It then fixes ownership of `/app/config`, `/app/logs`, and `/app/cached_displays`, and verifies write access before starting the application. If any of this fails, the container will not start.

### Error: `PERMISSION ERROR - CANNOT WRITE TO CONFIG`

**Full message from entrypoint.sh:**
```
===============================================================
   PERMISSION ERROR - CANNOT WRITE TO CONFIG
===============================================================

User ddc (UID 1000) cannot write to /app/config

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
===============================================================
```

**Cause:** The container user cannot write to the mounted config volume. This is the most common issue on NAS systems.

**Solution:** Set `PUID` and `PGID` to match the owner of your appdata directory:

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

### Error: `PUID must be a positive integer, got: '<value>'`

**Cause:** The `PUID` or `PGID` environment variable contains non-numeric characters or whitespace.

**Solution:** Ensure values are plain integers with no spaces or quotes:
```yaml
environment:
  - PUID=99     # Correct
  # - PUID="99" # Avoid quoting in some Docker UIs
  # - PUID= 99  # No leading spaces
```

### Error: `PUID/PGID too large (max 65534)`

**Cause:** The UID or GID value exceeds the maximum allowed (65534).

**Solution:** Use a valid UID/GID within the range 1-65534.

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

**Cause:** The container was started with `--user` flag, which skips the entrypoint's permission setup.

**Solution:** Either remove the `--user` flag and use `PUID`/`PGID` instead, or fix permissions on the host to match the `--user` UID:GID.

### Warning: `PUID=0 detected - running as ROOT user!`

**Cause:** `PUID` was set to 0, meaning the application runs as root inside the container.

**Solution:** This is a security risk. Use a non-root user unless absolutely necessary:
```yaml
environment:
  - PUID=1000
  - PGID=1000
```

### Warning: `chown failed for /app/config (NFS/SMB restrictions?)`

**Cause:** The mounted volume is on a network filesystem (NFS, SMB/CIFS) that does not allow `chown` operations.

**Solution:** Set `PUID`/`PGID` to match the volume owner instead of relying on `chown`. The entrypoint will verify write access regardless.

### Built-in Fix Script

DDC includes a permission fix script that can be run from inside the container:
```bash
docker exec ddc /app/scripts/fix_permissions.sh
```

This script creates missing directories (`config/info`, `config/tasks`, `logs`), sets ownership to the container user, sets directory permissions to 755, and makes JSON files writable (666).

---

## 2. Docker Socket Issues

DDC needs access to the Docker socket to manage containers.

### Warning: `Docker socket not found at /var/run/docker.sock`

**Full message from entrypoint.sh:**
```
[DDC] WARNING: Docker socket not found at /var/run/docker.sock
[DDC] WARNING: Docker operations will not work!
[DDC] WARNING: Mount the socket with: -v /var/run/docker.sock:/var/run/docker.sock
```

**Cause:** The Docker socket is not mounted into the container.

**Solution:** Add the socket mount to your container configuration:
```yaml
volumes:
  - /var/run/docker.sock:/var/run/docker.sock
```

Or with `docker run`:
```bash
docker run -d --name ddc \
  -v /var/run/docker.sock:/var/run/docker.sock \
  ...
```

### Error: `Docker socket: NO ACCESS`

**Full message:**
```
[DDC] ERROR: Docker socket: NO ACCESS
[DDC] ERROR: Container control will not work!
[DDC] ERROR: Check socket permissions or add user to docker group
```

**Cause:** The container user does not have permission to read/write the Docker socket.

**Solution:** The entrypoint automatically detects the socket's group ID and adds the `ddc` user to that group. If this fails:

1. Check socket permissions on the host:
   ```bash
   ls -la /var/run/docker.sock
   ```
2. If the socket has restrictive permissions, you may need to ensure the socket is accessible. On some systems, adding `:rw` to the mount helps:
   ```yaml
   volumes:
     - /var/run/docker.sock:/var/run/docker.sock:rw
   ```

### Warning: `Docker socket: read-only (some operations may fail)`

**Cause:** The socket was mounted with `:ro` (read-only), or the user only has read permission.

**Solution:** Remove the `:ro` flag from the volume mount. DDC needs read-write access to manage containers:
```yaml
volumes:
  - /var/run/docker.sock:/var/run/docker.sock  # Not :ro
```

### Warning: `Could not determine Docker socket GID`

**Cause:** The entrypoint could not read the group ownership of the socket file using `stat` or `ls`.

**Solution:** This is unusual. The container may still work if the socket has permissive mode bits. Check logs after startup to confirm Docker operations work.

---

## 3. Discord Bot Connection Issues

### Error: `FATAL: Bot token not found or could not be decrypted.`

**Full log message:**
```
FATAL: Bot token not found or could not be decrypted.
Please configure the bot token in the Web UI or check the configuration files.
```

**Cause:** No valid bot token was found. DDC checks the following sources in order:
1. `DISCORD_BOT_TOKEN` environment variable
2. Plaintext `bot_token` in `config/bot_config.json`
3. Pre-decrypted token from ConfigService
4. Encrypted token decrypted via ConfigService
5. Manual decryption from `bot_config.json` + `web_config.json`

**Solutions:**

1. **Set the token via environment variable (recommended):**
   ```yaml
   environment:
     - DISCORD_BOT_TOKEN=MTIzNDU2Nzg5MDEyMzQ1Njc4OTA.ABC123.xyz789
   ```

2. **Set the token via the Web UI:**
   - Access `http://your-server:9374/setup` or the settings page
   - Enter the bot token and save

3. **Check if the token was regenerated:** If you regenerated the token in the Discord Developer Portal, the old encrypted token in the config files will no longer be valid. Set the new token via environment variable or Web UI.

**Note:** DDC retries token loading every 60 seconds by default (configurable via `DDC_TOKEN_RETRY_INTERVAL`). You can set the token in the Web UI while the bot waits.

### Error: `FATAL: Invalid Discord Bot Token provided.`

**Cause:** The token format is incorrect or the token was revoked by Discord. This error comes from Discord's login API rejecting the token (`discord.LoginFailure`).

**Solutions:**
- Verify the token in the [Discord Developer Portal](https://discord.com/developers/applications)
- Regenerate the token if it has been compromised
- Ensure the full token is provided (tokens are typically 70+ characters with dots)

### Error: `FATAL: Necessary Privileged Intents are missing in the Discord Developer Portal!`

**Cause:** DDC requires the **Server Members** and **Message Content** privileged intents, but they are not enabled in the Discord Developer Portal.

**Solution:**
1. Go to [Discord Developer Portal](https://discord.com/developers/applications)
2. Select your bot application
3. Navigate to "Bot" in the sidebar
4. Under "Privileged Gateway Intents", enable:
   - **Server Members Intent** (required)
   - **Message Content Intent** (required)
5. Save changes and restart DDC

### Warning: `Environment variable DISCORD_BOT_TOKEN not found, falling back to config file`

**Cause:** This is informational. The `DISCORD_BOT_TOKEN` environment variable is not set, so DDC will attempt to read the token from config files.

**Solution:** No action needed unless token loading subsequently fails. Setting the environment variable is the recommended approach for security.

### Error: `All token decryption methods failed`

**Cause:** DDC could not find or decrypt the bot token from any source.

**Solutions:**
- Set the `DISCORD_BOT_TOKEN` environment variable directly
- If using encrypted storage, ensure the `web_ui_password_hash` in the config matches the password used to encrypt the token
- Re-enter the token via the Web UI setup page

---

## 4. Web UI Issues

### Cannot Access Web UI

**Check the Web UI is running:**
```bash
# Check logs for startup message
docker logs ddc | grep "Starting Web UI"

# Expected:
# Starting Web UI via Waitress on port 9374...
```

**Internal port:** DDC always listens on port **9374** inside the container. The external port depends on your Docker port mapping.

**Common port mappings:**
- Unraid Community Apps: Host `8374` -> Container `9374`
- Default docker-compose: Host `9374` -> Container `9374`

```bash
# Verify port mapping
docker port ddc

# Test from the Docker host
curl -I http://localhost:9374   # or whatever your mapped port is
# Expected: HTTP/1.1 302 Found (redirect to login)
```

### Port Diagnostics

DDC includes built-in port diagnostics that run at startup. Look for this in the logs:
```bash
docker logs ddc | grep -A 10 "DDC Port Diagnostics"
```

If the Web UI port is not listening, you will see:
```
Web UI service not listening on internal port 9374
```

This indicates the Waitress web server failed to start. Check the full logs for Python errors.

### Login Issues

**Default credentials:**
- Username: `admin`
- Password: Set during first-time setup at `/setup`

**Error: `Too many login attempts. Please try again later.` (HTTP 429)**

**Cause:** The authentication rate limiter has been triggered. It allows 100 requests per minute per IP address.

**Solution:** Wait 60 seconds and try again.

**Password Reset Methods:**

1. **Environment variable (easiest):**
   ```yaml
   environment:
     - DDC_ADMIN_PASSWORD=your-new-password
   ```
   Restart the container. The password will be set on startup if the current hash is default or unset.

2. **Reset script:**
   ```bash
   docker exec -it ddc python /app/scripts/reset_password.py
   ```

3. **First-time setup:** If no password hash is configured, visit `http://your-server:PORT/setup`

### Session Expiry

Sessions last **7 days** by default (`PERMANENT_SESSION_LIFETIME`). Session cookies use `HttpOnly` and `SameSite=Lax`. The `Secure` flag is only set when the connection uses HTTPS. If sessions seem to expire unexpectedly, clear your browser cookies and log in again.

---

## 5. Configuration Issues

### JSON Parse Errors

**Log message:**
```
Invalid JSON in /app/config/<filename>.json: <json error details>
```

**Cause:** A configuration file contains invalid JSON (syntax error, truncation, corruption).

**Solution:**
1. Validate the file:
   ```bash
   docker exec ddc python -m json.tool /app/config/config.json
   ```
2. If corrupted, check for backup files:
   ```bash
   docker exec ddc find /app/config -name "*.backup" -o -name "*.json.old"
   ```
3. Restore from backup or delete the file and restart (DDC will create defaults).

### File Access Errors

**Log message:**
```
File access error loading /app/config/<filename>.json: [Errno 13] Permission denied
```

**Cause:** The container user cannot read the config file.

**Solution:** Fix permissions using the built-in script:
```bash
docker exec ddc /app/scripts/fix_permissions.sh
```

### Missing Config Directories

DDC expects these directories to exist under `/app/config/`:
- `channels/` - Individual channel configuration files
- `info/` - Information storage
- `tasks/` - Scheduled task files

The entrypoint creates these automatically. If they are missing, it means directory creation failed (check permissions) or volumes are misconfigured.

### Configuration Not Saving

**Cause:** Usually a permission issue. DDC writes config files atomically (write to temp file, then rename), which requires write permission on the config directory.

**Solutions:**
1. Check if the volume is mounted correctly:
   ```yaml
   volumes:
     - ./config:/app/config
   ```
2. Fix permissions (see section 1)
3. Verify from inside the container:
   ```bash
   docker exec ddc touch /app/config/test.txt && \
   docker exec ddc rm /app/config/test.txt && \
   echo "Write OK"
   ```

---

## 6. Container Actions Not Working

### Start/Stop/Restart Buttons Do Not Work

1. **Check Docker socket access** (see section 2)

2. **Verify allowed actions:** Each container must have its permitted actions configured. Check in Web UI under Container Management, or inspect the container config file:
   ```bash
   docker exec ddc cat /app/config/containers/<container_name>.json
   # Look for: "allowed_actions": ["start", "stop", "restart"]
   ```

3. **Check channel permissions:** Container actions are restricted by both container-level AND channel-level permissions. Verify the Discord channel has the `control` command enabled in Web UI -> Channel Configuration.

### Discord Interaction Timeouts

**Symptom:** "This interaction failed" in Discord.

**Cause:** Discord requires a response within 3 seconds. If the Docker API is slow, the interaction may time out.

**Solutions:**
1. Check Docker daemon responsiveness:
   ```bash
   time docker ps
   # Should complete in < 2 seconds
   ```
2. Increase Docker API timeout in Web UI -> Advanced Settings (default: 30 seconds)

---

## 7. Slash Commands Not Appearing

**Cause:** DDC registers slash commands as guild-specific commands when a `guild_id` is configured.

**Diagnostic steps:**

1. **Check guild_id is configured:**
   ```bash
   docker logs ddc | grep -i "guild"
   ```
   If you see `No guild ID configured, skipping command synchronization`, set the guild ID in the Web UI.

2. **Verify bot permissions in Discord:**
   - The bot needs the `applications.commands` scope
   - The bot needs "Use Application Commands" permission in the server

3. **Check for sync errors:**
   ```bash
   docker logs ddc | grep -i "sync.*command\|command.*error"
   ```

4. **Force re-registration:** Restart the container:
   ```bash
   docker restart ddc
   ```
   Guild commands typically appear within seconds. If not, check the logs for errors.

---

## 8. Scheduled Tasks Not Running

1. **Verify the task is active:** Check in Web UI -> Task Management, or inspect the task file:
   ```bash
   docker exec ddc ls -la /app/config/tasks/
   docker exec ddc cat /app/config/tasks/<task_id>.json
   # Check: "is_active": true
   ```

2. **Check cron expression:** Ensure the schedule is a valid cron expression. Test at [crontab.guru](https://crontab.guru).

3. **Check container and channel permissions:** Task actions are limited by both the container's `allowed_actions` AND the channel's enabled commands.

4. **Check timezone:** Task schedules use the configured timezone. Verify it matches your expectation:
   ```bash
   docker exec ddc python -c "import os; print(os.environ.get('TZ', 'Not set'))"
   ```

5. **Enable scheduler debug mode:** In the Web UI, enable "Scheduler Debug Mode" and watch the logs:
   ```bash
   docker logs ddc -f | grep -i "scheduler\|task"
   ```

---

## 9. Unraid-Specific Issues

### Port Mapping

The Unraid Community Apps template maps host port **8374** to container port **9374**. If you cannot access the Web UI:

1. Go to Unraid Web UI -> Docker tab
2. Click on your DDC container
3. Verify the port mapping shows `8374:9374`
4. Access the Web UI at `http://<UNRAID-IP>:8374`

If the port is already in use, change the host port to any free port (e.g., 8375) while keeping container port 9374.

### Permissions on Unraid

Unraid uses `nobody:users` (UID 99, GID 100) for its Docker containers. Set:
```
PUID=99
PGID=100
```

Or fix on the Unraid console:
```bash
chown -R nobody:users /mnt/user/appdata/dockerdiscordcontrol
```

---

## 10. Startup Errors

### Error: `su-exec not found`

**Full message:**
```
FATAL ERROR
su-exec not found - cannot drop privileges safely.

The container image appears to be corrupted or modified.
Please pull a fresh image:
  docker pull dockerdiscordcontrol/dockerdiscordcontrol

Workaround: Run container with --user <uid>:<gid>
(Note: This skips permission setup and may cause issues)
```

**Cause:** The container image is corrupt or was modified.

**Solution:** Pull a fresh image:
```bash
docker pull dockerdiscordcontrol/dockerdiscordcontrol:latest
```

### Error: `Web Server failed to start`

**Log message:**
```
Web Server failed to start: <error details>
```

**Cause:** The Waitress WSGI server could not bind to port 9374, typically because the port is already in use inside the container (should not happen in normal operation) or a Python import error occurred.

**Solution:** Check the full error in the logs. If it is an import error, the image may be corrupt. Pull a fresh image.

### Error: `Bot crashed: <error>`

**Log message:**
```
Bot crashed: <error details>
```

**Cause:** An unhandled exception in the Discord bot thread.

**Solution:** Check the full traceback in the logs. Common causes include network issues, invalid configuration, or Discord API changes.

---

## Log File Locations

DDC logs are available both via `docker logs` and as files inside the container:

| Location | Content |
|----------|---------|
| `docker logs ddc` | Combined stdout/stderr from both Web UI and Bot |
| `/app/logs/bot_error.log` | Bot errors (ERROR level) |
| `/app/logs/discord.log` | Discord API logs |
| `/app/logs/webui.log` | Web UI logs |

Access log files directly:
```bash
docker exec ddc cat /app/logs/bot_error.log
```

Or from the host if logs are volume-mounted:
```bash
# Unraid
cat /mnt/user/appdata/dockerdiscordcontrol/logs/bot_error.log
```

---

## Debug Mode

### Temporary Debug Logging

In the Web UI, enable "Scheduler Debug Mode" under Settings -> Advanced. This provides detailed logging including:
- Docker API calls and responses
- Task scheduling and execution details
- Cache hit/miss information
- Configuration loading and validation

### Filtering Logs

```bash
# Bot connection issues
docker logs ddc | grep -i "discord\|bot\|guild\|token"

# Configuration issues
docker logs ddc | grep -i "config\|permission\|save\|json"

# Task scheduler issues
docker logs ddc | grep -i "scheduler\|task\|cron"

# Docker operations
docker logs ddc | grep -i "docker\|container\|socket"

# Errors only
docker logs ddc 2>&1 | grep -i "error\|exception\|failed\|fatal"
```

---

## Emergency Recovery

### Backup and Reset Configuration

```bash
# 1. Stop the container
docker stop ddc

# 2. Backup everything
cp -r /path/to/ddc/config /path/to/ddc/config.backup.$(date +%Y%m%d)

# 3. Remove main config (keeps containers/tasks/channels)
rm /path/to/ddc/config/config.json

# 4. Or complete reset (removes all config)
rm -rf /path/to/ddc/config/*.json /path/to/ddc/config/containers /path/to/ddc/config/channels /path/to/ddc/config/tasks

# 5. Restart and reconfigure via setup wizard
docker start ddc
# Visit http://your-server:PORT/setup
```

### Validate JSON Files

```bash
# Check all JSON files for syntax errors
docker exec ddc sh -c 'for f in /app/config/*.json /app/config/*/*.json; do python -m json.tool "$f" > /dev/null 2>&1 || echo "INVALID: $f"; done'
```

### Fresh Install

```bash
# Stop and remove container
docker stop ddc && docker rm ddc

# Pull latest image
docker pull dockerdiscordcontrol/dockerdiscordcontrol:latest

# Create fresh directories
mkdir -p /path/to/ddc/config /path/to/ddc/logs

# Start fresh
docker run -d \
  --name ddc \
  -p 9374:9374 \
  -e PUID=1000 \
  -e PGID=1000 \
  -v /path/to/ddc/config:/app/config \
  -v /path/to/ddc/logs:/app/logs \
  -v /var/run/docker.sock:/var/run/docker.sock \
  dockerdiscordcontrol/dockerdiscordcontrol:latest

# Visit http://your-server:9374/setup
```

---

## Getting Help

When reporting issues, include:

1. **System:** Platform (Unraid, Synology, Linux, etc.) and Docker version
2. **DDC version:** Shown in container startup banner (`Version: X.Y.Z`)
3. **Logs:** `docker logs ddc --tail 100` (remove any tokens!)
4. **Config permissions:** `docker exec ddc ls -la /app/config/`
5. **Steps to reproduce:** What you did and what you expected

**Support channels:**
- [GitHub Issues](https://github.com/DockerDiscordControl/DockerDiscordControl/issues) for bug reports
- [GitHub Discussions](https://github.com/DockerDiscordControl/DockerDiscordControl/discussions) for questions
