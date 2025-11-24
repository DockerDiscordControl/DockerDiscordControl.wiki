# Discord Bot Setup Guide

This guide walks you through creating and configuring a Discord bot for DockerDiscordControl.

## Step 1: Create Discord Application

1. **Go to Discord Developer Portal**
   - Visit [https://discord.com/developers/applications](https://discord.com/developers/applications)
   - Log in with your Discord account

2. **Create New Application**
   - Click "New Application"
   - Enter a name for your bot (e.g., "Docker Control Bot")
   - Click "Create"

## Step 2: Create Bot User

1. **Navigate to Bot Section**
   - In the left sidebar, click "Bot"
   - Click "Add Bot" (or "Create a Bot" on newer versions)
   - Confirm by clicking "Yes, do it!"

2. **Configure Bot Settings**
   - **Username**: Set a memorable bot username
   - **Avatar**: Upload a custom avatar (optional)
   - **Public Bot**: Disable this unless you want others to add your bot to their servers

## Step 3: Configure Bot Permissions

### Privileged Gateway Intents

**Important**: Enable these intents for full functionality:

1. **Server Members Intent**
   - Required for member management features
   - Toggle "Server Members Intent" to ON

2. **Message Content Intent** 
   - Required for message processing
   - Toggle "Message Content Intent" to ON

### Bot Permissions

When generating the invite URL, select these permissions:

**Essential Permissions:**
- ✅ View Channels
- ✅ Send Messages
- ✅ Embed Links
- ✅ Attach Files
- ✅ Read Message History
- ✅ Use Slash Commands
- ✅ Manage Messages (for editing status messages)

**Optional (for enhanced functionality):**
- Add Reactions (for interactive buttons)
- Manage Webhooks (for advanced integrations)

## Step 4: Get Bot Token

1. **Copy Bot Token**
   - In the "Bot" section, find "Token"
   - Click "Copy" to copy your bot token
   - **⚠️ Keep this token secure! Never share it publicly**

2. **Reset Token (if needed)**
   - If you accidentally expose your token, click "Regenerate"
   - This will invalidate the old token

## Step 5: Get Guild (Server) ID

1. **Enable Developer Mode**
   - In Discord, go to User Settings (gear icon)
   - Navigate to "Advanced"
   - Enable "Developer Mode"

2. **Copy Server ID**
   - Right-click on your server name
   - Select "Copy Server ID"
   - This is your Guild ID for DDC configuration

## Step 6: Generate Invite URL

1. **Go to OAuth2 Section**
   - In Discord Developer Portal, click "OAuth2" → "URL Generator"

2. **Select Scopes**
   - ✅ `bot`
   - ✅ `applications.commands`

3. **Select Bot Permissions**
   - Choose the permissions listed in Step 3
   - Or simply select "Administrator" for full access (less secure)

4. **Copy and Use Invite URL**
   - Copy the generated URL
   - Paste it in your browser
   - Select your server and authorize the bot

## Step 7: Configure DDC

### Option 1: Via Web UI (Recommended)

Access the DDC Web UI at `http://your-server:9374`:

1. **Login with first-time credentials:**
   - Username: `admin`
   - Password: `setup`
   - Or visit `/setup` for guided configuration

2. **Configure Bot Settings:**
   - Navigate to Configuration section
   - **Discord Bot Token**: Paste your bot token (from Step 4)
   - **Guild ID**: Paste your Discord server ID (from Step 5)
   - **Language**: Select your preferred language (English, German, or French)
   - **Timezone**: Set your timezone for scheduling features

3. **Configure Container Management:**
   - Go to Container Management section
   - Select which Docker containers should be controllable from Discord
   - Mark containers as "Active" to show them in Discord
   - Configure allowed actions (start, stop, restart)

4. **Configure Channel Permissions:**
   - Go to Channel Configuration section
   - Add Discord channel IDs where the bot should respond
   - Set permissions for each channel (status only, or full control)
   - Configure auto-refresh settings if desired

5. **Save Configuration:**
   - Click "Save" to apply all settings
   - The bot will automatically connect to Discord
   - No container restart needed - changes apply immediately

### Option 2: Via Environment Variables

Alternatively, set the bot token via environment variable in `docker-compose.yml`:

```yaml
environment:
  DISCORD_BOT_TOKEN: "your_bot_token_here"
```

Then configure the Guild ID and other settings via the Web UI.

**Note:** You can configure the bot token in either location. The Web UI method is recommended as it encrypts the token automatically.

## Step 8: Verify Bot Connection

After configuration, verify the bot is working:

1. **Check Container Logs:**
   ```bash
   docker logs ddc --tail 50
   ```
   Look for messages like:
   - "Bot token ending in: ...XXXX"
   - "Successfully connected to Discord"
   - "Bot is ready and online"

2. **Test in Discord:**
   - Go to your Discord server
   - Type `/` in any channel
   - You should see DDC commands like `/serverstatus`, `/control`, etc.
   - Try `/serverstatus` to view your containers

3. **Check Bot Status:**
   - The bot should appear online in your Discord server's member list
   - Its status will show as "Online" with a green indicator

## Common Issues

### Bot Not Responding

**Symptoms:** Bot appears offline or doesn't respond to commands

**Solutions:**
- **Check Token**: Verify bot token is correct in Web UI or environment variable
- **Check Guild ID**: Ensure Discord server ID is correct
- **Check Intents**: Verify both "Server Members Intent" and "Message Content Intent" are enabled in Discord Developer Portal
- **Check Permissions**: Bot needs "Use Slash Commands" and "Send Messages" permissions
- **Check Logs**: Run `docker logs ddc` to see connection errors

### Bot Shows "Invalid Token" Error

**Symptoms:** Logs show "FATAL: Invalid Discord Bot Token provided"

**Solutions:**
1. Regenerate bot token in Discord Developer Portal
2. Update token in DDC Web UI
3. Ensure no extra spaces or characters in the token
4. If using environment variable, verify `.env` file format

### Missing Slash Commands

**Symptoms:** Bot is online but commands don't appear when typing `/`

**Solutions:**
- **Wait for Registration**: Commands can take up to 1 hour to appear globally
- **Force Refresh**: Restart Discord client (Ctrl+R on desktop)
- **Check Permissions**: Bot needs "Use Slash Commands" permission in the channel
- **Kick and Re-invite**: Remove bot from server and re-add using the invite URL

### Permission Denied Errors

**Symptoms:** Bot responds but says "You don't have permission" or similar

**Solutions:**
- **Check Channel Configuration**: In DDC Web UI, ensure the channel is configured with proper permissions
- **Bot Role Position**: In Discord server settings, move bot role higher than member roles
- **Channel Overrides**: Check channel-specific permission overrides in Discord
- **Admin Users**: In DDC Web UI, add user IDs to admin list if using status channels

### Bot Token Not Found

**Symptoms:** Bot won't start, logs show "Bot token not found or could not be decrypted"

**Solutions:**
1. **Via Web UI**: Configure token at `http://your-server:9374`
2. **Via Environment Variable**: Set `DISCORD_BOT_TOKEN` in docker-compose.yml
3. **Check Configuration File**: Verify `/app/config/config.json` exists and is readable
4. Wait 60 seconds - the bot retries token loading automatically

## Security Best Practices

1. **Keep Token Secure**
   - Never share your bot token
   - Use environment variables or secure configuration
   - Regenerate if accidentally exposed

2. **Limit Permissions**
   - Only grant necessary permissions
   - Use channel-specific permissions
   - Regularly audit bot access

3. **Monitor Activity**
   - Check DDC action logs regularly
   - Monitor unusual bot activity
   - Set up appropriate logging

## Next Steps

- [Installation Guide](Installation-Guide.md) - Install DDC if you haven't already
- [Configuration](Configuration.md) - Detailed configuration options
- [Web UI Settings](WebUI_Settings.md) - Explore all Web UI features
- [Troubleshooting](Troubleshooting.md) - Common issues and solutions 