# Troubleshooting Guide

This guide helps you diagnose and resolve common issues with DockerDiscordControl.

## Common Issues and Solutions

### 1. Configuration Changes Not Saving

**Symptoms:**
- Changes made in the Web UI are not saved
- Container permissions always show as empty `[]`
- Error messages about file permissions or "cannot write"
- Configuration reverts after browser refresh
- "Service error saving configuration files" messages

**Cause:**
File permission issues preventing the application from writing to configuration files. This is common on NAS systems (Unraid, Synology) where Docker container user IDs don't match host permissions.

**Solutions:**

**Method 1: Automatic Fix (Recommended)**
```bash
# Run the built-in permission fix script
docker exec ddc /app/scripts/fix_permissions.sh

# This script will:
# - Create missing directories (config/info, config/tasks, logs)
# - Set ownership to container user (99:100 on Unraid)
# - Set permissions: 755 for directories, 666 for JSON files
# - Show verification output
```

**Method 2: Manual Fix on Host**
```bash
# Navigate to your DDC config directory
cd /mnt/user/appdata/dockerdiscordcontrol/config  # Unraid
cd /path/to/dockerdiscordcontrol/config          # Other systems

# Fix permissions recursively
chmod -R 755 .
find . -name "*.json" -exec chmod 666 {} \;

# Fix ownership (Unraid specific)
chown -R nobody:users .

# Fix ownership (generic - use your container's UID:GID)
chown -R 99:100 .  # Common Docker user ID
```

**Method 3: Fix from Container**
```bash
# Fix JSON files only
docker exec ddc chmod -R 666 /app/config/*.json

# Fix directories
docker exec ddc chmod -R 755 /app/config
```

**Verification:**
```bash
# Check if permissions are correct
docker exec ddc ls -la /app/config/

# Should show something like:
# drwxr-xr-x  5 nobody users  4096 Nov 24 19:46 .
# -rw-rw-rw-  1 nobody users   324 Nov 24 19:46 config.json
# drwxr-xr-x  2 nobody users  4096 Nov 24 19:46 containers
# drwxr-xr-x  2 nobody users  4096 Nov 24 19:46 tasks

# Test write access
docker exec ddc touch /app/config/test.txt && docker exec ddc rm /app/config/test.txt && echo "Write access OK"
```

**Advanced Troubleshooting:**
```bash
# Check container user ID
docker exec ddc id

# Check actual file ownership on host
ls -n /path/to/config/  # Shows numeric UID/GID

# If UIDs don't match, adjust container PUID/PGID environment variables
# Add to docker-compose.yml or run command:
environment:
  - PUID=1000  # Your host user ID
  - PGID=1000  # Your host group ID
```

### 2. Discord Bot Not Responding

**Symptoms:**
- Bot appears online but doesn't respond to commands
- Slash commands don't appear in Discord
- Bot doesn't post status messages

**Diagnostic Steps:**

**Check Basic Configuration:**
1. **Verify Bot Token**
   - Check if token is correct in Web UI
   - Ensure token wasn't regenerated in Discord Developer Portal
   - Look for authentication errors in logs

2. **Verify Guild ID**
   - Confirm server ID matches your Discord server
   - Enable Developer Mode in Discord to copy correct ID

3. **Check Bot Permissions**
   - Ensure bot has required Discord permissions
   - Verify bot role position in server hierarchy
   - Check channel-specific permission overrides

**Check DDC Configuration:**
```bash
# Check logs for errors
docker logs ddc | grep -i "error\|guild\|token"

# Check if bot is connecting
docker logs ddc | grep -i "ready\|logged in"
```

**Common Error Messages:**
- `FATAL: Bot token not found or could not be decrypted.`: Token encryption error or missing token
- `FATAL: Invalid Discord Bot Token provided.`: Bot token format is incorrect
- `Invalid guild id provided`: Guild ID is incorrect or not found
- `Rate limited`: Too many API requests (temporary, automatic retry)

### 3. Container Actions Not Working

**Symptoms:**
- Start/Stop/Restart buttons don't work
- Commands execute but containers don't change state
- "Permission denied" errors

**Solutions:**

**Check Docker Socket Access:**
```bash
# Verify socket is mounted correctly
docker exec ddc ls -la /var/run/docker.sock

# Should show socket file with proper permissions
```

**Verify Container Configuration:**
1. **Check Allowed Actions**
   - In Web UI, verify container has required permissions
   - Ensure `allowed_actions` includes the action you're trying

2. **Check Container Selection**
   - Verify container is marked as "Active" in Web UI
   - Ensure container name matches exactly

**Test Docker Access:**
```bash
# Test if DDC can see containers
docker exec ddc docker ps

# Should list all containers
```

### 4. Permission Errors on Different Systems

**Unraid Systems:**
```bash
# Correct ownership for Unraid
chown nobody:users /mnt/user/appdata/dockerdiscordcontrol/config/*.json
chmod 644 /mnt/user/appdata/dockerdiscordcontrol/config/*.json
```

**Synology Systems:**
```bash
# Check current ownership
ls -la /volume1/docker/dockerdiscordcontrol/config/

# Adjust ownership (user/group may vary)
chown admin:users /volume1/docker/dockerdiscordcontrol/config/*.json
chmod 644 /volume1/docker/dockerdiscordcontrol/config/*.json
```

**Standard Linux:**
```bash
# Common ownership patterns
chown 1000:1000 /path/to/dockerdiscordcontrol/config/*.json  # User ID 1000
chown root:root /path/to/dockerdiscordcontrol/config/*.json   # Root
```

### 5. Slash Commands Not Appearing

**Symptoms:**
- `/serverstatus`, `/command`, etc. don't show in Discord
- Commands were working before but disappeared

**Solutions:**

**Wait for Discord Registration:**
- Slash commands can take up to 1 hour to register globally
- Server-specific commands update faster (usually minutes)

**Check Bot Permissions:**
- Verify bot has "Use Slash Commands" permission
- Ensure bot wasn't removed and re-added (resets permissions)

**Force Command Refresh:**
```bash
# Restart container to re-register commands
docker restart ddc

# Check logs for command registration
docker logs ddc | grep -i "command\|slash"
```

### 6. Web UI Authentication Issues

**Symptoms:**
- Cannot log into Web UI
- "Authentication Required" errors
- "Too many login attempts" (Rate Limited)
- Password not working

**Solutions:**

**First Time Setup:**
If no password is configured yet:
1. Visit `http://your-server:9374/setup` for guided setup
2. Or use temporary credentials: username `admin`, password `setup`
3. Set a permanent password through the Web UI

**Reset Password Using Script:**
```bash
# Use the built-in password reset script
docker exec -it ddc python /app/scripts/reset_password.py

# Follow the prompts to set a new password
```

**Manual Password Reset:**
```bash
# Stop container
docker stop ddc

# v2.0: Reset admin password via environment variable
# Edit docker-compose.yml or container config to set:
# DDC_ADMIN_PASSWORD=your_new_password

# Start container
docker start ddc

# Or use the Web UI /setup page to reconfigure
```

**Rate Limiting:**
- The Web UI has rate limiting: 100 requests per minute per IP
- If you see "Too many login attempts", wait 60 seconds
- Check logs: `docker logs ddc | grep "Rate limit"`

**Session Timeout:**
- Sessions last 30 days by default
- Session cookies are secure (HTTPS) and HttpOnly
- Clear browser cookies if experiencing session issues

### 7. Performance Issues

**Symptoms:**
- Slow response times
- High CPU/memory usage
- Timeouts in Discord
- Background refresh lag

**Optimization Steps:**

**Check Current Cache Settings:**
The application uses several cache mechanisms:
- Docker status cache (default: 30 seconds)
- Background refresh interval (default: 30 seconds)
- Configuration cache (automatic with invalidation)

**Monitor Resources:**
```bash
# Check container resource usage
docker stats ddc --no-stream

# Check memory usage inside container
docker exec ddc free -h

# Check system resources
htop  # or top
```

**Review Logs for Performance Issues:**
```bash
# Check for slow operations
docker logs ddc | grep -i "slow\|timeout\|performance"

# Monitor background refresh
docker logs ddc | grep -i "refresh\|cache"
```

**Enable Performance Monitoring:**
1. Access Web UI
2. Enable "Scheduler Debug Mode"
3. Monitor logs for performance metrics
4. Check action log for slow operations

### 8. Container Status Not Updating

**Symptoms:**
- Status shows old information
- CPU/RAM/Uptime not updating
- "Pending" status stuck

**Solutions:**

**Check Cache Settings:**
- Verify cache duration isn't too high
- Check if background refresh is working

**Manual Refresh:**
```bash
# Restart container to clear cache
docker restart ddc

# Check refresh logs
docker logs ddc | grep -i "refresh\|cache"
```

**Verify Container Access:**
```bash
# Test if DDC can access container stats
docker exec ddc docker stats --no-stream
```

### 9. Task Scheduler Issues

**Symptoms:**
- Scheduled tasks not executing
- Tasks show as "inactive"
- Timing issues with schedules
- Tasks execute at wrong times

**Solutions:**

**Check Container Permissions:**
```bash
# Verify container configuration
docker exec ddc cat /app/config/containers/<container_name>.json

# Should show allowed_actions including the scheduled action
# Example: "allowed_actions": ["start", "stop", "restart"]
```

**Check Channel Permissions:**
- Verify channel has "task" permissions enabled
- Tasks respect channel permission restrictions
- Task actions are limited by both container AND channel permissions

**Verify Task Configuration:**
```bash
# List all tasks
docker exec ddc ls -la /app/config/tasks/

# View specific task file
docker exec ddc cat /app/config/tasks/<task_id>.json

# Check for:
# - "is_active": true
# - Valid cron schedule
# - Valid container_name
# - Valid action
```

**Debug Task Execution:**
1. Enable "Scheduler Debug Mode" in Web UI
2. Monitor logs during task execution time
3. Check for error messages in logs

```bash
# Watch scheduler logs in real-time
docker logs ddc -f | grep -i "scheduler\|task"

# Check for specific task execution
docker logs ddc | grep "task_id:<task_id>"
```

**Verify System Time and Timezone:**
```bash
# Check container timezone
docker exec ddc date
docker exec ddc cat /etc/timezone

# Should match your configured timezone in Web UI

# Test timezone conversion
docker exec ddc python -c "from datetime import datetime; import pytz; print(datetime.now(pytz.timezone('Your/Timezone')))"
```

**Common Task Scheduler Errors:**
- `Task validation failed`: Missing required fields or invalid values
- `Container not found`: Container name doesn't match any active container
- `Permission denied`: Action not in allowed_actions list
- `Invalid cron expression`: Schedule format is incorrect

## Diagnostic Commands

### Log Analysis

**View Recent Logs:**
```bash
# Last 100 lines
docker logs ddc --tail 100

# Follow logs in real-time
docker logs ddc -f

# Filter for errors
docker logs ddc | grep -i "error\|exception\|failed"

# View logs with timestamps
docker logs ddc --timestamps
```

**Check Specific Components:**
```bash
# Bot connection issues
docker logs ddc | grep -i "discord\|bot\|guild"

# Configuration issues
docker logs ddc | grep -i "config\|permission\|save"

# Task scheduler issues
docker logs ddc | grep -i "task\|schedule\|cron"

# Docker operations
docker logs ddc | grep -i "docker\|container"

# Authentication issues
docker logs ddc | grep -i "auth\|login\|password"
```

**Log File Locations:**
```bash
# Container log files (inside container)
/app/logs/bot_error.log    # Bot errors (ERROR level)
/app/logs/discord.log      # Discord API logs (INFO level and above)
/app/logs/supervisord.log  # Supervisor process manager
/app/logs/webui.log        # Web UI logs

# Access log files directly
docker exec ddc cat /app/logs/bot_error.log | tail -50
docker exec ddc cat /app/logs/webui.log | tail -50

# On host (if volume mounted)
/mnt/user/appdata/dockerdiscordcontrol/logs/  # Unraid
/path/to/dockerdiscordcontrol/logs/           # Other systems
```

### System Information

**Container Health:**
```bash
# Check if container is running
docker ps | grep ddc

# Check container resources
docker stats ddc --no-stream

# Check container inspect
docker inspect ddc
```

**File System Check:**
```bash
# Check config file permissions
docker exec ddc ls -la /app/config/

# Check if config file is readable (v2.0 uses consolidated config.json)
docker exec ddc cat /app/config/config.json

# Check available disk space
docker exec ddc df -h
```

### Network Connectivity

**Test Discord API Access:**
```bash
# Test from container
docker exec ddc ping discord.com

# Test HTTPS connectivity
docker exec ddc wget -q --spider https://discord.com/api/v10/gateway
echo $?  # Should return 0 for success
```

**Test Local Network:**
```bash
# Test if web UI port is accessible
curl -I http://localhost:9374

# Check if port is listening
netstat -tlnp | grep 9374
```

## Debug Mode

Enable debug logging for detailed troubleshooting:

### Temporary Debug Mode

1. **Access Web UI**: `http://your-server:9374`
2. **Enable Temporary Debug**: Select duration (5-60 minutes)
3. **Monitor Logs**: Watch detailed debug output
4. **Auto-Disable**: Debug mode automatically turns off after timeout

### Permanent Debug Mode

1. **Access Web UI**: Navigate to configuration
2. **Enable Scheduler Debug Mode**: Check the box
3. **Save Configuration**: Changes persist until manually disabled

### Debug Information

**Debug logs include:**
- Detailed Discord API interactions
- Container operation step-by-step
- Configuration loading and validation
- Task scheduling and execution details
- Performance metrics and bottlenecks
- Docker API calls and responses
- Cache hit/miss information
- Service initialization sequence

### Debug Log Examples

```bash
# Enable debug and watch logs
docker logs ddc -f

# Common debug patterns:
# [DEBUG] ConfigService cache invalidated due to critical settings change
# [DEBUG] Task is valid, calculating next execution time...
# [DEBUG] Docker status cache hit for container: mycontainer
# [INFO] All loggers set to DEBUG level
# [DEBUG] Entered time: 14:30:00 in timezone America/New_York
```

## Getting Help

### Before Asking for Help

1. **Check Logs**: Review recent error messages
2. **Try Basic Solutions**: Restart container, check permissions
3. **Search Documentation**: Review relevant wiki pages
4. **Test Isolation**: Try with minimal configuration

### Information to Include

When reporting issues, include:

1. **System Information:**
   - Platform (Unraid, Synology, Linux distro)
   - Docker version
   - DDC version/commit hash

2. **Configuration:**
   - Number of containers managed
   - Channel setup (without sensitive tokens)
   - Environment variables used

3. **Error Details:**
   - Exact error messages
   - Steps to reproduce
   - Expected vs actual behavior
   - Relevant log excerpts (remove tokens!)

4. **Diagnostic Output:**
   ```bash
   # Include output of these commands
   docker logs ddc --tail 50
   docker exec ddc ls -la /app/config/
   docker ps | grep ddc
   ```

### Support Channels

- **GitHub Issues**: Bug reports and feature requests
- **GitHub Discussions**: Questions and community support
- **Wiki**: Comprehensive documentation and guides

## Emergency Recovery

### Complete Reset

If DDC is completely broken:

1. **Stop Container:**
   ```bash
   docker stop ddc
   ```

2. **Backup Configuration:**
   ```bash
   # Backup entire config directory
   cp -r /path/to/dockerdiscordcontrol/config /path/to/dockerdiscordcontrol/config.backup.$(date +%Y%m%d)

   # Or backup specific files
   cp config/config.json config/config.json.backup
   cp -r config/containers config/containers.backup
   cp -r config/tasks config/tasks.backup
   ```

3. **Reset Configuration:**
   ```bash
   # Option 1: Remove only main config (keeps containers/tasks)
   # v2.0 consolidated: only config.json needed
   rm config/config.json

   # Option 2: Complete reset (removes everything)
   rm -rf config/*.json config/containers config/channels config/tasks config/info
   ```

4. **Start Fresh:**
   ```bash
   docker start ddc
   # Visit http://your-server:9374/setup for first-time setup
   ```

5. **Restore Partial Configuration (if needed):**
   ```bash
   # Restore only container configurations
   cp -r config.backup/containers config/

   # Restore only tasks
   cp -r config.backup/tasks config/

   # Fix permissions after restore
   docker exec ddc /app/scripts/fix_permissions.sh
   ```

### Rollback Container

If update caused issues:

```bash
# Stop and remove current container
docker stop ddc && docker rm ddc

# Pull previous version (replace 'v1.x.x' with actual version)
docker pull ghcr.io/dockerdiscordcontrol/dockerdiscordcontrol:v1.x.x

# Start with previous version (adjust paths as needed)
docker run -d \
  --name=ddc \
  -p 9374:9374 \
  -v /path/to/config:/app/config \
  -v /var/run/docker.sock:/var/run/docker.sock \
  ghcr.io/dockerdiscordcontrol/dockerdiscordcontrol:v1.x.x
```

### Data Recovery

If configuration files are corrupted:

```bash
# Check for backup files (DDC creates backups on migration)
docker exec ddc ls -la /app/config/*.backup

# Find recent backups
docker exec ddc find /app/config -name "*.backup" -o -name "*.json.old"

# Restore from backup
docker exec ddc cp /app/config/config.json.backup /app/config/config.json

# Validate JSON syntax
docker exec ddc python -m json.tool /app/config/config.json > /dev/null && echo "Valid JSON"
```

### Nuclear Option - Fresh Install

If nothing else works:

```bash
# 1. Stop and remove container
docker stop ddc && docker rm ddc

# 2. Backup and remove all data
mv /path/to/dockerdiscordcontrol /path/to/dockerdiscordcontrol.broken.$(date +%Y%m%d)

# 3. Create fresh directory structure
mkdir -p /path/to/dockerdiscordcontrol/config
mkdir -p /path/to/dockerdiscordcontrol/logs

# 4. Pull latest image
docker pull ghcr.io/dockerdiscordcontrol/dockerdiscordcontrol:latest

# 5. Start fresh container
docker run -d \
  --name=ddc \
  -p 9374:9374 \
  -v /path/to/dockerdiscordcontrol/config:/app/config \
  -v /path/to/dockerdiscordcontrol/logs:/app/logs \
  -v /var/run/docker.sock:/var/run/docker.sock \
  ghcr.io/dockerdiscordcontrol/dockerdiscordcontrol:latest

# 6. Access setup page
# Visit http://your-server:9374/setup
```

## Additional Troubleshooting Resources

### Helper Scripts

DDC includes several helper scripts for common tasks:

```bash
# Fix permissions
docker exec ddc /app/scripts/fix_permissions.sh

# Reset password
docker exec -it ddc python /app/scripts/reset_password.py

# Verify all systems
docker exec ddc python /app/scripts/verify_all_systems.py

# Test environment
docker exec ddc /app/scripts/test_environment.sh
```

### Configuration Validation

```bash
# Validate configuration files
docker exec ddc python -c "
from services.config.config_service import load_config
try:
    config = load_config()
    print('Configuration loaded successfully')
    print(f'Bot configured: {bool(config.get(\"discord_bot_token\"))}')
    print(f'Containers: {len(config.get(\"servers\", []))}')
    print(f'Channels: {len(config.get(\"channels\", []))}')
except Exception as e:
    print(f'Configuration error: {e}')
"
```

This troubleshooting guide covers the most common issues. For additional help, check the other wiki pages or create an issue on GitHub. 