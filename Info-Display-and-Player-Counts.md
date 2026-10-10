# Info Display and Player Counts

Since v3.1.0 every container has an info display in Discord, and a game server with the player count switched on also says who is playing. This page covers the display, the player count behind it, and the join notices.

## Opening the Info Display

The display opens for **every** active container, not only for those with an info text:

- the ℹ️ button in the status and control channels
- the container dropdown under the `/ss` overview
- `/info <container>`

Everything on it is asked for when someone opens it, never by the status loop. The game query and Docker are asked side by side within a short time budget, because Discord waits only three seconds for an answer.

## What It Shows

In this order, each group set apart by a blank line:

1. **Your own text and address**, when they are switched on in the container's info dialog (`info.enabled`, `info.show_ip`, `info.custom_ip`, `info.custom_port`, `info.custom_text`). An address without a port of its own gets the game server's port, ready to paste, for example `185.137.173.157:2456`. IPv6 addresses and URLs are shown as entered.
2. **The game server** (only with the player count switched on, see below): its name in the server browser, the game and its version, whether it asks for a password, and the port to connect to. Example: `🎯 BachelorLaming · Valheim 1.0.16 · 🔒 Password · Port 2456`. The port is shown only where a player can reach it: the published port, or the same port on the host network or an Unraid network like `br0`.
3. **Who is playing**: `👥 Players online: 3/10 · Anna · 1 h 20 min`. The time on the server appears where the game sends it (Source games such as Valheim). Minecraft sends at most twelve names; the rest is counted as "+k more". Some games count players without naming them (Icarus, Satisfactory), and the display says so.
4. **What Docker knows**: running since or stopped since, as Discord timestamps in each viewer's own time zone, with the reason when it was not an ordinary stop ("out of memory", "exit code 1"); the restart count and the health check.
5. **With "details" allowed for the container** (the same switch that shows CPU and RAM): the version, the image date, the restart policy, the memory limit, and `⬆️ A newer image is in the registry` when there is one.

The version is taken from the image labels only when it is the app's own version (an image built on ubuntu inherits "22.04"), then from the tag; otherwise only the image date is shown.

### Newer Image Check

The info display asks Docker Hub, ghcr.io and lscr.io for the image's current digest and compares it with the image that actually runs. Answers are cached for six hours (an unknown answer is asked again after 30 minutes). DDC never pulls an image, and never says "up to date" on an answer it did not get.

## The Player Count

The player count is opt-in per container: tick **Players** in the container table on the **Containers** tab. Host, port, protocol and token are set in the container's info dialog (the Info button in the same row). The global switch is the environment variable `DDC_ENABLE_OPENGSQ` (default on; it has no field in the Advanced Settings dialog).

### Which Containers Answer

DDC finds out by itself whether a container answers a player query (`config/query_support.json`):

- **Probing:** a running container that has not answered yet is asked every minute for up to **15 minutes**. The window starts again when the container goes offline in between.
- **Supported:** a container that answered once is supported for good.
- **Unsupported:** a container that stayed online for 15 minutes without an answer is not asked again.
- **Silent:** a server that answered before and then stopped answering is asked again every **30 minutes**, so a game that comes back is counted again.

### A Dead Game Server Is Not Shown Green

A game server whose container runs but whose game does not answer its player query is drawn ⚠️ instead of 🟢, in the admin overview, the server overview and its status message ("Game not answering"). The info display says: *"The game server does not answer - the container runs, the game in it may not."* The mark comes from the check the status loop already makes, so it costs nothing extra.

### Games That Need a Token

Satisfactory and Palworld deliver the player count only through their own API:

| Game | Field in the info dialog | Where to get it |
| :--- | :--- | :--- |
| Satisfactory | **Satisfactory App Token** | In-game: Server Manager → Server Settings → API Token |
| Palworld | **Palworld Admin Password** | `AdminPassword` in `PalWorldSettings.ini`, with `RESTAPIEnabled` on (REST API port 8212 by default) |

While such a container has **Players** ticked but no token yet, its Info button in the container table glows. Opening the dialog shows `The player count still needs: <field>` at the top, and the token field glows as well. Typing the token clears both.

## Player Join Notices

DDC can announce who joins a game server: `👋 Anna joined Valheim (2/10)`.

- **Where:** in the channels whose **Player joins** box is ticked in the status or control channel table on the **Discord** tab. Off by default.
- **Which servers:** every container with **Players** ticked, unless **Announce player joins** is switched off in its info dialog (on by default, stored as `announce_joins` in the container's file).
- **How it compares:** games that name everyone are compared by name. Games that only count (Icarus, Satisfactory) or send a sample (Minecraft) are compared by count: `👋 A player joined Icarus (3/8)`.
- Nobody is announced for being online when the bot starts, and a failed query forgets nothing.
- A join notice disappears after **30 minutes** and leaves the status overview where it is (see [Message Lifetimes](Configuration#message-lifetimes)). Each notice is also written to the log.

## What the Player Count Drives

Besides the display, the count is used by:

- **Only when nobody plays** for restarts and stops, in [scheduled tasks](Task-System#only-when-nobody-plays) and [auto-action rules](Auto-Action-System#only-when-nobody-plays).
- **Stopping an empty game server** *(v3.1.1)*: a watchdog rule that stops (or reports) a server nobody has played on for a set number of minutes. See [Container Watchdog](Container-Watchdog#empty-game-servers-v311).
- **Join notices** (above).

A count whose set-up cannot deliver one counts as empty for both, and the panel says so when you save. They differ for a count that is set up but fails right now: *only when nobody plays* then waits (it counts as occupied), the idle stop counts it as empty.

## Key Source Files

| File | Description |
|------|-------------|
| `cogs/info_extras.py` | Game server, players and Docker facts on the info display |
| `cogs/player_joins.py` | Join notices |
| `services/infrastructure/game_query_service.py` | Player queries (opengsq, Satisfactory and Palworld APIs) |
| `services/infrastructure/game_query_support_service.py` | Probing and the verdict per container |
| `services/infrastructure/container_facts_service.py` | What Docker knows about a container |
| `services/automation/image_updates.py` | Registry check for a newer image |

---
*See also: [Configuration](Configuration), [Task System](Task-System) (restart only when nobody plays), [Container Watchdog](Container-Watchdog) (stop an empty game server)*
