# Channel Translation

DDC can translate messages from one Discord channel into another automatically. It uses DeepL, Google Translate or Microsoft Translator with your own API key.

## Reading Other Servers' Channels, Translated

Many Discord servers have announcement channels you can follow. Every new post there then also arrives in a channel on your server, and DDC translates it into a channel of your choice.

1. On the other server, click **Follow** on the announcement channel and pick a channel on your server (you need the *Manage Webhooks* permission there).
2. In DDC, **Add Pair**: source = the channel the followed posts arrive in, target = the channel for the translation.
3. Choose the target language.

Discord delivers followed posts through a webhook and marks them as crossposts (`IS_CROSSPOST`). Only Discord can set that mark, so DDC translates these posts while still ignoring other bots and webhooks (`cogs/translation_monitor.py`).

## Where to Set It Up

Web panel -> **Discord** tab -> card **Channel Translation**. It is off by default. Settings are stored in `config/channel_translations.json`.

## Provider Settings

| Setting | Default | Notes |
| :--- | :--- | :--- |
| **Enabled** | Off | Master switch |
| **Provider** | DeepL | *DeepL*, *Google Translate* or *Microsoft Translator* |
| **API key** | - | Encrypted at rest (see below). An empty field keeps the stored key. |
| **DeepL API Tier** | Free API | *Free API* or *Pro API*. Pick the one that matches your key; it is not detected. Shown only for DeepL. |
| **Azure region (Microsoft)** | `global` | The region of your Azure Translator resource, e.g. `westeurope`. A regional key needs its region. |
| **Rate Limit (per minute)** | 60 | 1-600, shared by all pairs. A message over the limit is skipped, not queued. |
| **Max Text Length** | 5000 | 100-50000 characters. Longer text is cut and ends in `…`. |
| **Show "Original" link** | On | Adds `🔗 Original` linking to the source message |
| **Show "Translated from ... via ..." footer** | On | `Translated from <lang> to <lang> via <provider>` |

A **Test Translation** field lets you try the provider with up to 1000 characters.

### The API Key

- Order of lookup: the environment variable `TRANSLATION_API_KEY`, then the encrypted key saved in the panel. The variable's name can be changed with `api_key_env` in `channel_translations.json`.
- The saved key is encrypted with its own key file `config/.translation_key` (mode 600), independent of the panel password.
- The panel never shows the key again. It only shows whether one is configured and where it comes from.

## Translation Pairs

A pair translates one channel into another.

| Field | Notes |
| :--- | :--- |
| **Pair Name** | Required, up to 100 characters |
| **Source Channel ID** | 17-19 digits |
| **Target Channel ID** | 17-19 digits, different from the source |
| **Target Language** | Required (default `DE`) |
| **Source Language** | *Auto-Detect (Recommended)* by default |
| **Translate Embed Content** | On by default (titles, descriptions) |

One list of 33 languages is offered for all providers. DDC converts the codes for each provider, for example Chinese for Microsoft, European Portuguese and Norwegian.

**Two-way pairs and chains work.** A->B together with B->A, and chains such as A->B->C, are allowed. DDC remembers the messages it posted itself, so it does not translate its own translations back.

## What Gets Translated

- Messages from people, and **posts from an announcement channel your server follows** (see above).
- **Other bots and ordinary webhooks are ignored**, so two translation bots cannot translate each other in a loop. Direct messages are ignored too.
- Embed content, if enabled for the pair - for example the embeds of followed posts, or link previews.
- **Attachments:** images and videos are re-posted as long as they fit the target server's upload limit (25 MB if the limit cannot be read). Larger files, and all other file types, are posted as a `📎` link. A message that has only attachments is forwarded without using the translation API.

The target channel is checked first. If it is gone, or the bot may not send messages there, the message is skipped and the provider is not charged.

## When a Pair Stops Itself

After **5 failures in a row**, DDC stops the pair. The panel shows the badge **Stopped after 5 errors**. Saving or toggling the pair gives it another chance, and so does a DDC restart, because this state is kept only in memory.

Requests time out after 15 seconds and are retried twice on timeouts, connection errors and HTTP 429.

## Statistics

Each pair counts its posted translations (*"N translations"*) and records the time of the last one. Only a translation that was actually posted counts.

---
*See also: [Web UI Settings](WebUI_Settings), [Discord Bot Setup](Discord-Bot-Setup)*
