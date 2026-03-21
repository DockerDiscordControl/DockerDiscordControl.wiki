# Discord Bot Setup Guide

This guide walks you through creating and configuring a Discord bot for DockerDiscordControl (DDC).

## Step 1: Create a Discord Application

1. Go to the [Discord Developer Portal](https://discord.com/developers/applications) and log in with your Discord account.
2. Click **New Application**.
3. Enter a name (e.g., "Docker Control Bot") and click **Create**.

## Step 2: Create the Bot User

1. In the left sidebar, click **Bot**.
2. Click **Add Bot** (or **Reset Token** if a bot user already exists).
3. Configure the bot settings:
   - **Public Bot**: Disable this unless you want others to invite your bot.
   - **Username / Avatar**: Optional cosmetic settings.

## Step 3: Enable Required Privileged Gateway Intents

In the **Bot** section of the Developer Portal, enable these privileged intents:

| Intent | Required | Why |
|---|---|---|
| **Server Members Intent** | Yes | DDC uses the members intent to count unique members across status channels and resolve guild membership. |
| **Message Content Intent** | Yes | DDC listens for messages via `on_message` to track channel activity and monitor auto-action triggers. |
| **Presence Intent** | No | Explicitly disabled by DDC (`intents.presences = False`). Do **not** enable this. |

These intents are configured in `app/bot/factory.py`:

```python
intents = discord.Intents.default()
intents.members = True
intents.presences = False
intents.typing = False
intents.message_content = True
```

## Step 4: Get the Bot Token

1. In the **Bot** section, click **Reset Token** (or **Copy** if the token is still visible).
2. Copy the token immediately -- it is only shown once.
3. **Keep this token secret.** If you accidentally expose it, click **Reset Token** to invalidate the old one.

## Step 5: Get Your Guild (Server) ID

1. In Discord, go to **User Settings** > **Advanced** and enable **Developer Mode**.
2. Right-click your server name in the sidebar and select **Copy Server ID**.
3. Save this ID -- you will enter it in the DDC Web UI.

DDC uses the guild ID to register slash commands as guild-scoped commands (instant availability). If no valid guild ID is configured, commands fall back to global registration, which can take up to one hour to propagate.

## Step 6: Generate the Bot Invite URL

1. In the Developer Portal, go to **OAuth2** > **URL Generator**.
2. Under **Scopes**, select:
   - `bot`
   - `applications.commands`
3. Under **Bot Permissions**, select the following:

**Required permissions:**

| Permission | Why |
|---|---|
| View Channels | The bot must see channels to post status messages and respond to commands. |
| Send Messages | The bot sends status overviews, command responses, and control panels. |
| Embed Links | All status displays and command responses use Discord embeds. |
| Attach Files | The bot attaches animated status images (WebP) to status overview messages. |
| Read Message History | Required to edit its own previous status messages and track channel activity. |
| Use Slash Commands | All DDC commands are slash commands. |
| Manage Messages | The bot deletes its own old status messages when regenerating control panels. |

You do **not** need Administrator permission. The specific permissions above are sufficient.

4. Copy the generated URL, paste it into your browser, select your server, and authorize the bot.

## Step 7: Configure DDC

### Option A: First-Time Setup (No Password Set Yet)

If DDC has never been configured (no admin password exists):

1. Open `http://<your-server-ip>:9374` in your browser.
2. You will be prompted for credentials. Use the temporary first-time credentials:
   - **Username:** `admin`
   - **Password:** `setup`
3. You will be redirected to the `/setup` page where you must set a new admin password (minimum 6 characters).
4. After setting your password, log in with username `admin` and your new password.
5. Navigate to the **Configuration** page to enter:
   - **Discord Bot Token** -- paste the token from Step 4
   - **Guild ID** -- paste the server ID from Step 5
   - **Language** -- English, German, or French
   - **Timezone** -- your local timezone (e.g., `Europe/Berlin`, `America/New_York`)
6. Click **Save**.

The `/setup` page is only accessible when no admin password has been configured yet. Once a password is set, it is permanently disabled.

### Option B: Via Environment Variable (Bot Token Only)

You can pass the bot token as an environment variable instead of entering it in the Web UI. In your `.env` file or `docker-compose.yml`:

```yaml
environment:
  DISCORD_BOT_TOKEN: "your_bot_token_here"
```

The environment variable takes priority over any token stored in the config file. You still need to configure the Guild ID and other settings through the Web UI.

### How the Bot Token Is Stored

- **Environment variable (`DISCORD_BOT_TOKEN`):** Used as-is, no encryption. This is the recommended method.
- **Web UI configuration:** The token is encrypted using Fernet symmetric encryption, with a key derived from the admin password hash. It is stored in `config/bot_config.json` as an encrypted string.
- **Fallback chain:** DDC tries these sources in order: environment variable, plaintext token in `bot_config.json`, pre-decrypted token from config loading, ConfigService decryption, and finally manual Fernet decryption using `bot_config.json` + `web_config.json`.

If no token can be resolved, the bot retries every 60 seconds (configurable via `DDC_TOKEN_RETRY_INTERVAL`), giving you time to configure it through the Web UI while the container keeps running.

## Step 8: Verify the Bot Is Working

1. **Check the container logs:**
   ```bash
   docker logs ddc --tail 50
   ```
   Look for:
   - `Starting bot with token ending in: ...XXXX` -- token was found
   - `Successfully created bot with discord.Bot` -- PyCord client created
   - The bot connecting to Discord and loading cogs

2. **Test in Discord:**
   - Type `/` in any channel on your server.
   - You should see DDC commands appear in the autocomplete menu.
   - Try `/ping` to verify the bot responds.
   - Try `/serverstatus` to see your configured containers.

3. **Bot status:**
   - The bot should appear online in your server's member list.

## Available Slash Commands

All commands are registered as guild-scoped commands when a valid Guild ID is configured.

| Command | Description |
|---|---|
| `/serverstatus` | Shows a status overview of all configured containers with an animated display. |
| `/ss` | Shortcut alias for `/serverstatus`. |
| `/control` | Shows the admin control overview with start/stop/restart buttons for all containers. |
| `/info <container_name>` | Shows detailed information for a specific container (with autocomplete). |
| `/addadmin` | Interactively add a Discord user to the admin list. |
| `/help` | Displays help text explaining all available commands and features. |
| `/ping` | Shows the bot's current latency to Discord. |
| `/donate` | Shows donation information to support the DDC project. |

Task scheduling (daily, weekly, monthly, yearly, one-time) is managed through buttons on the control panel (the clock icon under each container), not through separate slash commands.

## Troubleshooting

### Bot Not Responding

- **Check token:** Verify the bot token is correct. Look for `FATAL: Invalid Discord Bot Token provided` in the logs.
- **Check intents:** Ensure both **Server Members Intent** and **Message Content Intent** are enabled in the Developer Portal. The error `FATAL: Necessary Privileged Intents are missing in the Discord Developer Portal!` indicates missing intents.
- **Check Guild ID:** If commands do not appear, verify the Guild ID is correct. An invalid ID causes commands to register globally (up to 1 hour delay).
- **Check permissions:** The bot needs **Use Slash Commands** and **Send Messages** permissions in the channels where you want to use it.

### Bot Token Not Found

If the logs show `FATAL: Bot token not found or could not be decrypted`:

1. The bot will automatically retry every 60 seconds -- you can configure the token while it waits.
2. Set the token via the Web UI at `http://<your-server-ip>:9374` (Configuration page).
3. Or set the `DISCORD_BOT_TOKEN` environment variable and restart the container.
4. If using the encrypted config method, ensure the admin password has not changed since the token was saved (the encryption key is derived from the password hash).

### Slash Commands Not Appearing

- **With Guild ID configured:** Commands should appear within seconds. Try restarting your Discord client (Ctrl+R on desktop).
- **Without Guild ID (global):** Commands can take up to 1 hour to propagate.
- **Check bot permissions:** The bot needs the **Use Slash Commands** permission in the channel.
- **Re-invite:** If commands still do not appear, remove the bot from your server and re-invite it using the URL from Step 6, ensuring the `applications.commands` scope is selected.

### Permission Denied in Channels

- **Channel permissions in DDC:** In the Web UI, configure which channels the bot should respond in and what permissions each channel has (status only vs. full control).
- **Discord role hierarchy:** Ensure the bot's role is positioned above member roles in the server settings if it needs to manage messages.

## Next Steps

- [Installation Guide](Installation-Guide) -- Install DDC if you have not already
- [Configuration](Configuration) -- Detailed configuration options
- [Web UI Settings](WebUI_Settings) -- Explore all Web UI features
- [Troubleshooting](Troubleshooting) -- Additional troubleshooting scenarios
