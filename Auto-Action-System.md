# Auto-Action System (AAS)

The Auto-Action System runs container actions automatically. A rule has one of two trigger types:

- **Discord message.** A message in a watched channel matches the rule's keywords or pattern. Typical use: a game's update announcement restarts the game server. This page covers this type.
- **Container state (watchdog).** A container stops, turns unhealthy, restarts in a loop or stays above a CPU or memory threshold. See [Container Watchdog](Container-Watchdog).

Rules and global settings are stored in `config/auto_actions.json`. Runtime state (cooldowns and history) is stored in `config/auto_actions_state.json`.

## Opening the Editor

Web panel -> **Automation** tab -> card **Auto-Action System (AAS)** -> **Manage Auto-Actions**. The dialog has:

- a header switch **System Enabled**, which turns all auto-actions on or off
- four tabs: **Rules**, **Execution History**, **Global Settings** and **Maintenance** (see [Container Watchdog](Container-Watchdog#maintenance))

## Creating a Message Rule

Click **Add New Rule** on the Rules tab.

### Basic Info

| Field | Default | Limits |
| :--- | :--- | :--- |
| **Rule Name** | - | Required, up to 100 characters |
| **Priority** | 10 | 1-100. Higher runs first. |
| **Trigger** | Discord message | or *Container state (watchdog)* |

### Trigger Conditions

| Field | Meaning |
| :--- | :--- |
| **Monitored Channel ID(s)** | Required. Discord channel IDs (17-19 digits each). |
| **Allowed User IDs (Whitelist)** | Optional. Only messages from these user, bot or webhook IDs count. IDs only, not usernames. |
| **Required Keyword(s)** | **All** of them must appear (AND), for example the game's name |
| **Trigger Keywords** | At least **one** must appear (OR), for example `update, released, patch`. Up to 50 keywords, 100 characters each. |

A message rule needs at least one of: required keywords, trigger keywords or a regex.

**Advanced Trigger Options:**

| Option | Meaning |
| :--- | :--- |
| **Match Mode** | *Any Keyword (OR)* (default) or *All Keywords (AND)*, for the trigger keywords |
| **Ignore Keywords (Blacklist)** | A message containing one of these never triggers the rule, even if the regex matched |
| **Regex Pattern (Python)** | Up to 500 characters. Patterns prone to catastrophic backtracking, such as `(a+)+`, are refused at save. Matching ignores case. |
| **Only trigger on webhook messages** | Only webhook messages count (see below) |

### How Matching Works

- The message text **and its embeds** (title, description, fields) are searched, in lower case, as substrings.
- **Fuzzy matching:** a trigger keyword longer than 4 characters also matches a word that is more than 85% similar (for example a typo). This is fixed in code and cannot be switched off.
- **Regex safety:** each regex search runs in a separate process that is stopped after 0.5 seconds. Only the first 10,000 characters of a message are searched.
- DDC ignores its own messages and direct messages. Other bots and webhooks **can** trigger rules, and that is what the webhook option is for.

### Webhook-Only Rules Need the Webhook's ID

A rule with **Only trigger on webhook messages** that is active **must name the webhook's ID** under **Allowed User IDs**. Otherwise saving fails with:

> A webhook-only rule needs the webhook's ID in 'Allowed User IDs' - otherwise any webhook in the channel triggers it

A webhook message carries the webhook's ID as its author ID. Older rules without an ID keep running and carry a yellow **Any webhook** badge in the rule list. Switching such a rule off is always possible, but saving it as active needs the ID.

### Action & Execution

| Field | Default | Limits / Notes |
| :--- | :--- | :--- |
| **Action Type** | Notification Only | *RESTART Container*, *STOP Container*, *START Container*, *Notification Only*. *Recreate* is shown as "Coming Soon" and cannot be selected. |
| **Target Container(s)** | - | Containers and [container groups](Container-Groups). Required for every action except Notification Only. |
| **Delay (Seconds)** | 0 | 0-3600 |
| **Feedback Channel** | Reply in source channel | or one of DDC's status/control channels (one channel) |

A group target acts only on members that are active and allowed that action in the container table.

### Safety Settings

| Field | Default | Limits / Notes |
| :--- | :--- | :--- |
| **Cooldown (Minutes)** | 1440 (24 h) | 1-10080 (7 days) |
| **Cooldown scope** | Per container | or *Per rule (all containers)*, which blocks the whole rule after one run |
| **Only run if the container is RUNNING** | On | Applies to RESTART and STOP, not START. Only a confirmed "not running" skips the action; if the state is unknown, the action runs. |

A skipped action posts: `⏭️ Auto-Action '<rule>' skipped: <containers> not running (option 'only if running').`

### Test Match Logic (Dry Run)

Paste an example message into the rule editor to see whether the rule would match, without running any action. The dry run uses the unsaved form values and runs in the browser. It does not include fuzzy matching, and it limits the regex to 200 characters.

## Global Settings Tab

| Setting | Default | Meaning |
| :--- | :--- | :--- |
| **Global Cooldown (Seconds)** | 30 | Minimum time between any two message-triggered actions. Watchdog events are not affected. |
| **Protected Containers** | `ddc, portainer` | Auto-actions never touch these. A protected target warns on save and is blocked when the rule runs. DDC's own container is always protected, whatever it is called. |
| **Alert Webhook (optional)** | - | ntfy, Gotify or generic JSON, for watchdog alarms. See [Container Watchdog](Container-Watchdog#alert-webhook). |


## Execution History Tab

Columns: **Time**, **Rule**, **Container**, **Action**, **Result** (`SUCCESS`, `SKIPPED` or `FAILED`). The panel shows the latest 50 entries, and DDC keeps up to 100 per container.

## What a Triggered Rule Posts

In the feedback channel: `⚡ ACTION <containers> (Ns delay) — <rule> · [Trigger]`, with a link to the triggering message.

---
*See also: [Container Watchdog](Container-Watchdog), [Container Groups](Container-Groups), [Web UI Settings](WebUI_Settings)*
