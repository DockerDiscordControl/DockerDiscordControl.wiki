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
| **Server Members Intent** | Yes | DDC counts the unique members of your status channels (bots excluded) for the mech's evolution costs. |
| **Message Content Intent** | Yes | DDC reads messages via `on_message` to track channel activity (for "Recreate after inactivity"), for auto-action rules that react to messages, and for channel translation. |
| **Presence Intent** | No | DDC does not request it (`intents.presences = False`), so it is not needed. |

These intents are set in `app/bot/factory.py`:

```python
intents = discord.Intents.default()
intents.members = True
intents.presences = False
intents.typing = False
intents.message_content = True
```

If Server Members or Message Content is missing, the log says `FATAL: Required privileged intents (Server Members Intent, Message Content Intent) are not enabled for this bot in the Discord Developer Portal.` DDC keeps the Web UI running and retries the login by itself after about 90 seconds (the wait doubles up to 15 minutes), or when you restart the container.

## Step 4: Get the Bot Token

1. In the **Bot** section, click **Reset Token** (or **Copy** if the token is still visible).
2. Copy the token immediately -- it is only shown once.
3. **Keep this token secret.** If you accidentally expose it, click **Reset Token** to invalidate the old one.

## Step 5: Get Your Guild (Server) ID

1. In Discord, go to **User Settings** > **Advanced** and enable **Developer Mode**.
2. Right-click your server name in the sidebar and select **Copy Server ID**.
3. Save this ID -- you will enter it in the DDC Web UI.

With a valid Guild ID, DDC registers its slash commands for that server only (they show up quickly). Without one, they are registered globally, which Discord can take up to an hour to show.

## Step 6: Generate the Bot Invite URL

1. In the Developer Portal, go to **OAuth2** > **URL Generator**.
2. Under **Scopes**, select:
   - `bot`
   - `applications.commands`
3. Under **Bot Permissions**, select:

| Permission | Why |
|---|---|
| View Channels | The bot must see the channels it posts in and reads. |
| Send Messages | Status overviews, admin overviews, command answers; also in the target channels of channel translation. |
| Embed Links | All status displays and answers are embeds. |
| Attach Files | The `/serverstatus` overview attaches the animated mech image. |
| Read Message History | The bot reads recent messages of its channels (activity checks and cleaning up its own old messages). |
| Use Slash Commands | All DDC commands are slash commands. |
| Manage Messages *(optional)* | Lets DDC clear its own old messages in one bulk request. Without it, DDC deletes them one by one - its own messages never need this permission. |

You do **not** need Administrator permission.

4. Copy the generated URL, paste it into your browser, select your server, and authorize the bot.

## Step 7: Configure DDC

### Option A: First-Time Setup (No Password Set Yet)

If no admin password exists yet:

1. Open `http://<your-server-ip>:9374` in your browser (`https://` when DDC runs with `DDC_TLS_MODE=self-signed`; your browser warns once about the certificate).
2. Log in with the temporary first-time credentials:
   - **Username:** `admin`
   - **Password:** `setup`
3. On the `/setup` page, set a new admin password: **at least 12 characters, with at least three of: lowercase letter, uppercase letter, digit, symbol.**
4. Log in with `admin` and your new password.
5. On the configuration page (**Discord** tab) enter:
   - **Bot Token** -- the token from Step 4
   - **Discord Server (Guild) ID** -- the ID from Step 5
   - Add your **Status Channels** and **Control Channels** (see [Web UI Settings](WebUI_Settings))
6. On the **System** tab choose **Bot Language** and **Timezone**, then click **Save Configuration**.

The `/setup` page only works while no admin password is configured.

### Option B: Initial Password via Environment Variable

Set `DDC_ADMIN_PASSWORD` (12 characters or more; a shorter one is used anyway, with a warning in the log) and DDC uses it as the initial panel password, so the first login with username `admin` and password `setup` is not needed.

### Option C: Bot Token via Environment Variable

You can pass the bot token as an environment variable instead of entering it in the Web UI:

```yaml
environment:
  DISCORD_BOT_TOKEN: "your_bot_token_here"
```

The environment variable takes priority over any token stored in the configuration. You still configure the Guild ID and the channels in the Web UI.

### How the Bot Token Is Stored

- **Environment variable (`DISCORD_BOT_TOKEN`):** used as-is (no decryption).
- **Web UI:** the token is encrypted with Fernet, using a key derived (PBKDF2-SHA256) from the admin password hash, and saved in `config/config.json`.
- **Lookup order:** environment variable -> token decrypted when the configuration was loaded -> ConfigService decryption of `config.json` -> legacy plaintext token in `bot_config.json` -> manual decryption of the legacy `bot_config.json` + `web_config.json`.

If no token can be resolved, the log says `FATAL: Bot token not found or could not be decrypted.` and DDC checks again every 60 seconds (`DDC_TOKEN_RETRY_INTERVAL`; `DDC_TOKEN_MAX_RETRIES`, default 0 = forever), so you can configure it in the Web UI while the container keeps running.

## Step 8: Verify the Bot Is Working

1. **Check the container logs:**
   ```bash
   docker logs ddc --tail 50
   ```
   Look for:
   - `Using bot token from environment variable DISCORD_BOT_TOKEN (secure)` or `Using bot token from initial config loading` -- token found
   - `Successfully created bot with discord.Bot` -- PyCord client created
   - `Starting bot`, then the bot connecting and loading its cogs

2. **Test in Discord:**
   - Type `/` in your server: the DDC commands appear.
   - `/ping` works in any channel.
   - `/serverstatus` works in a configured **status** channel.
   - `/control` works in a configured **control** channel.

3. **Bot status:** the bot appears online in the member list.

## Available Slash Commands

DDC registers exactly these eight commands (guild-scoped when a valid Guild ID is configured):

| Command | Where | Description |
|---|---|---|
| `/serverstatus` | Status channels only (refused in control channels) | Posts the Server Overview panel (replaces the previous one) with the mech animation and the buttons Mech (when donations are on), ℹ️ Info, 🛠️ Admin, ❔ Help. |
| `/ss` | Same as `/serverstatus` | Shortcut for `/serverstatus`. |
| `/control` | Control channels only | Posts the Admin Overview (replaces the previous one): 🛠️ pick a container or group and open its admin panel, 🔄 Restart All, ⏹️ Stop All, 💖 Support DDC. |
| `/info <container>` | Channels with the info permission (control channels) | Container information with autocomplete; in a control channel with the admin buttons and protected info. |
| `/addadmin` | Control channels (anyone), status channels (only admins without a container assignment) | Opens a dialog to add a Discord user to the admin list. |
| `/help` | Any channel | Help text, shown only to you. |
| `/ping` | Any channel | The bot's latency. |
| `/donate` | DDC's own (configured) channels | Donation information. |

### Buttons

- **Container panels**: ▶️ Start (when stopped), ⏹️ Stop and 🔄 Restart (when running) - only in control channels and only if the action is allowed for the container - and ℹ️ Info.
- **🛠️ Admin** (on the `/ss` overview, admin list only): choose a container or group; its private admin panel has ▶️/⏹️/🔄, ℹ️, 🔧 watchdog maintenance (shown when an auto-action watchdog rule watches the container, or while a pause runs) and ✕ to close. An admin with a container assignment only sees their containers in a status channel.
- **ℹ️ on an admin panel / in a control channel**: 📝 edit info, 🔒 protected info, ⏰ scheduled tasks, 📋 logs (the container's latest log lines, only for you, with 🔄 refresh and ▶️ live updates; from v3.1.1 also 📥, the last 5000 lines as a file).
- **Private panels** close with ✕; a panel that would show ✕ alone closes itself after a minute, and a timed-out private panel is removed. *(v3.1)* An unused panel times out after at most ten minutes (the admin panel after five), and panels left open when DDC restarted are removed at the next start (see [Message Lifetimes](Configuration#message-lifetimes)).

Task scheduling (daily, weekly, monthly, yearly, once) is done with the ⏰ button on the container's info panel, not with slash commands. See [Task System](Task-System).

## Troubleshooting

### Bot Not Responding

- **Check token:** `FATAL: Discord rejected the bot token (invalid or reset token).` means the token is wrong. DDC keeps the Web UI up and restarts itself as soon as you save a new token. If the token comes from `DISCORD_BOT_TOKEN`, fix the variable and recreate the container.
- **Check intents:** see Step 3.
- **Check Guild ID:** if commands do not appear, verify the Guild ID. Without a valid one, commands are registered globally.
- **Check the channel type:** `/serverstatus` is refused in control channels and `/control` in status channels ("Permission Denied").

### Bot Token Not Found

If the logs show `FATAL: Bot token not found or could not be decrypted.`:

1. DDC checks again every 60 seconds -- you can configure the token meanwhile.
2. Set the token in the Web UI at `http://<your-server-ip>:9374` (Discord tab).
3. Or set `DISCORD_BOT_TOKEN` and restart the container.
4. The encryption key comes from the admin password hash: if the stored token and the password hash do not belong together (e.g. a hand-edited config), the token cannot be decrypted - enter it again in the Web UI.

### Slash Commands Not Appearing

- **With Guild ID configured:** commands should appear quickly. Try restarting your Discord client.
- **Without Guild ID (global):** can take up to an hour.
- **Re-invite:** if commands still do not appear, re-invite the bot with the URL from Step 6, making sure the `applications.commands` scope is selected.

### Permission Denied in Channels

- **Channel permissions in DDC:** in the Web UI (Discord tab), add the channel as a Status Channel (everyone sees status; admins control) or a Control Channel (everyone in it has full control).
- **Admins in status channels:** add them in the Admin Users dialog or with `/addadmin`. An admin with a container assignment can only act on those containers.

## Next Steps

- [Installation Guide](Installation-Guide) -- Install DDC if you have not already
- [Configuration](Configuration) -- Detailed configuration options
- [Web UI Settings](WebUI_Settings) -- Explore all Web UI features
- [Troubleshooting](Troubleshooting) -- Additional troubleshooting scenarios
