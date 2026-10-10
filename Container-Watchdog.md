# Container Watchdog

Since v3.0, DDC can tell you when a container dies, and act on it. The watchdog is a trigger type of the [Auto-Action System](Auto-Action-System) called **Container state (watchdog)**. It can react when a container:

- stops on its own
- turns unhealthy
- restarts in a loop
- stays above a CPU or memory threshold
- has a newer image in its registry
- is a game server nobody plays on *(v3.1.1)*

On each event it can notify, or restart, start or stop the container that changed.

It is not the same as the **Status Watchdog** (heartbeat) on the System tab. That one tells an outside service that DDC itself is still running.

## Setting Up a Watchdog Rule

1. Web panel -> **Automation** tab -> **Manage Auto-Actions** -> **Add New Rule**.
2. Set **Trigger** to **Container state (watchdog)**.
3. Under **React when a container**, tick one or more states (see below).
4. Tick the containers or [groups](Container-Groups) to watch. **None ticked means all containers.** The editor offers containers whose *Active* box is ticked.
5. Choose the **Action Type**: *Notification Only*, *RESTART Container*, *START Container* or *STOP Container*. The action always applies to **the container that changed**.
6. Optionally pick a **Feedback Channel**. Without one, notices go to the **control channel**.
7. Save. The watchdog runs only while **System Enabled** is on and at least one enabled container-state rule exists.

## Container States

| State (panel label) | Fires when | Settings (default, range) |
| :--- | :--- | :--- |
| **stops (it was running)** | A running container is no longer running. A paused or restarting container still counts as running. | - |
| **turns unhealthy (health check fails)** | A running container's Docker health check changes to *unhealthy*. Needs a `HEALTHCHECK` in the container. | - |
| **restarts repeatedly** | Docker's own restart counter goes up N times within M minutes | **Restarts** 3 (2-50), **within minutes** 10 (1-1440) |
| **uses more CPU than the threshold** | CPU stays at or above the threshold for the set minutes | **CPU Threshold (%)** 90; **CPU percent of**: *one core (like docker stats)* (default, 10-6400) or *the whole host* (10-100) |
| **uses more memory than the threshold** | Memory stays at or above the threshold for the set minutes | **Memory Threshold (%)** 90 (10-100) and **Memory Threshold (MB)** 4096 (128-1048576) |
| **has a newer image in the registry** | The registry has a newer image for the container's tag | Notify only (see below) |
| **is a game server nobody plays on** *(v3.1.1)* | A running game server has had 0 players for the set minutes | **nobody online for (minutes)** 30 (5-1440); Stop or Notify only (see below) |

CPU and memory share **for at least (minutes)**: default 5, range 1-1440.

### CPU: One Core or the Whole Host

- *One core* is what `docker stats` shows: 100% per core, so a 12-core host can reach 1200%. Rules made before this option existed use this basis.
- *The whole host* divides by the number of CPUs, so it is at most 100%.

### Memory: Percent or MB

DDC picks the yardstick per container:
- **With** a `--memory` limit: the percentage of that limit.
- **Without** a limit: the MB value. A percentage of the whole host's RAM would almost never be reached.

### Resource Alerts Fire Once per Episode

After an alert, the same container is reported again only once its value has dropped clearly below the threshold: 10 units below, at most half the threshold. This margin is fixed. A stopped container or a missing measurement resets the timer.

## Empty Game Servers *(v3.1.1)*

"Stop Valheim when nobody was online for 30 minutes": the idle stop, for servers that run empty all night.

1. Tick **is a game server nobody plays on** and set **nobody online for (minutes)** (default 30, 5-1440).
2. **Tick the game servers it watches.** Here "none ticked" is refused: it would stop every container that has no players because it is not a game server.
3. Choose **STOP Container** or **Notification Only**. Other actions are refused; a restart would bring the same empty server back.

How it counts:

- The player count is the one from the **Players** column (see [Info Display and Player Counts](Info-Display-and-Player-Counts)). **A count that cannot be read counts as empty.** When you save, the editor warns about every ticked server whose count DDC cannot read: it would be stopped that many minutes after every start.
- The minutes start when the server is first seen running and empty. They start again when somebody plays, when the server was down, and when DDC itself stopped or restarted it (a button, a task, a rule). So a freshly started server always gets the full time.
- A server is reported once per empty stretch. After the stop it is not reported again until it has been started and stood empty for the minutes once more.
- **Mind the cooldown.** It holds per rule and container: with the default of 1440 minutes, a server stopped tonight and started again tomorrow morning would not be stopped again until tonight. The editor warns when the cooldown is longer than the minutes; set it to the minutes or less.

Reason in the notice: `Nobody has played on 'Valheim' for 30 min.`

## What You See

| Case | Message |
| :--- | :--- |
| Notify | `🚨 <reason> — <rule>` |
| Action | `🚨 <reason> → ACTION — <rule>` |
| Recovered during the delay | `✅ <container> recovered - no ACTION — <rule>` |
| Action failed | `⚠️ ACTION <container> failed — <rule>` |
| Protected container | `… (protected: no ACTION)` |

Example reasons: `Container 'X' stopped (it was running).`, `restarted 5 times within 10 min.`, `CPU of 'X' at or above 90% for 5 min (now 97%).`, `Nobody has played on 'X' for 30 min.`

An action rule that waits for an empty server or warns the players first (*only when nobody plays*, see [Auto-Action System](Auto-Action-System#only-when-nobody-plays)) names those options after the action. A notice in a channel removes itself after one hour (see [Message Lifetimes](Configuration#message-lifetimes)).

## Behaviour Worth Knowing

- **DDC's own actions are not alarms.** A stop or restart that DDC was asked to do (a button, a scheduled task, a stack restart or another auto-action) stays quiet for a while. The quiet window is at least 5 minutes, and longer if the status poll is slow.
- **Poll interval:** the watchdog sees every fetch of the status loop, the one beat everything that asks Docker runs on *(v3.1)*. The beat is **Status update loop interval (s)** in Advanced Settings (`DDC_DOCKER_CACHE_DURATION`, default 30 s, 10-300 s, needs a restart), or the shortest update interval of a channel with auto-refresh if that is shorter. See [Performance and Architecture](Performance-and-Architecture#one-beat-for-everything-that-asks-docker).
- **Survives a DDC restart:** each container's running and health state is kept in `config/watchdog_state.json`. A container that went down while DDC was offline is reported once after the start, as *"stopped while DDC was offline"*. Restart counts and CPU/memory timers start fresh.
- **First sight is not an event.** A container seen for the first time only sets the starting point.
- **Switching rules off and on** raises no alarm about what happened in between. With no enabled container-state rule, the state file is deleted.
- **Cooldown:** **Cooldown (Minutes)**, default 1440, 1-10080. It applies per rule **and** container, so a notify rule and a restart rule on the same event both fire. The cooldowns persist across restarts. The **Global Cooldown** does not apply to watchdog events.
- **Delay:** with **Delay (Seconds)** (0-3600), DDC waits and then looks again. For *stopped* and *unhealthy*, a container that recovered in the meantime is left alone.
- **Protection:** containers in **Protected Containers**, and DDC's own container whatever it is called, are never restarted, started or stopped by a rule. You still get the notice.
- **Groups:** if a rule reaches a container only through a group, the action runs only when that group is active and allowed the action.
- **Only run if the container is RUNNING** has no effect on watchdog rules.
- **Removed containers** ("not found") are not reported as stopped.

## Image-Update Notices

- The check runs **every 6 hours**, and only while an enabled rule includes this state.
- DDC sends a **HEAD** request for the tag's manifest to the image's registry (Docker Hub by default, or the registry named in the image, such as ghcr.io or lscr.io). It uses an anonymous token. **No pull is made, and it does not count against Docker Hub's pull limit.**
- It compares the registry's digest with the image the container is **actually running**, not the one the tag points to locally.
- Images pinned to a digest (`@sha256:`) are skipped. Private registries that need credentials give "unknown", which never counts as an update.
- **Notify only.** DDC cannot pull images (the [Docker Socket Proxy](Docker-Socket-Proxy) refuses that), so a restart would run the old image. A rule that combines this state with an action is refused: *"An image-update rule can only notify ..."*
- Message: `A newer image for 'X' (image) is in the registry.`

## Maintenance

Pause the watchdog for one container while you work on it. During the pause there are no notices and no automatic actions, and a pending delayed action is cancelled. The pause ends by itself and survives a DDC restart (`config/watchdog_maintenance.json`). The server accepts 1 minute to 7 days.

### In the Web Panel

**Manage Auto-Actions** -> **Maintenance** tab: choose the **Container** and a **Duration** (*30 min*, *1 h* (default), *4 h*, *24 h*), then click **Pause watchdog**. **Containers in maintenance** lists the active pauses, each with an **End** button.

### In Discord (🔧)

- **🔧 on a container's admin panel.** It appears only while the watchdog actually watches that container (System Enabled is on and an enabled container-state rule covers it) or while a pause is running. Choose *30 min*, *1 h* or *4 h*, or **End maintenance**. The button is green while the container is paused.
- **🔧 on a group's panel** pauses every member the admin may control, and names the ones left out (*"Left out, not assigned to you"*).
- Only people on the **admin list** may use it. [Scoped admins](Admin-Users) may use it only for their assigned containers. Others get: *"❌ Only admins can put a container into maintenance."*

Confirmation: `🔧 <container> is in maintenance until <time> - the watchdog leaves it alone.`

## Alert Webhook

For alarms that must arrive even when Discord is down. **Manage Auto-Actions** -> **Global Settings**:

| Field | Values |
| :--- | :--- |
| **Alert Webhook (optional)** | An http(s) URL, up to 2048 characters. Empty means off. |
| **Send** | *only when Discord fails* (default; this also covers the case where there is no bot) or *always, alongside Discord* |

DDC recognises the service from the URL:

| Service | Recognised by | Sent |
| :--- | :--- | :--- |
| **ntfy** | the host contains `ntfy` (e.g. `https://ntfy.sh/my-topic`) | Text body, headers `Title`, `Tags: warning`, `Priority: high` |
| **Gotify** | the path ends in `/message` and the URL has `?token=` | JSON `{title, message, priority: 8}` |
| **Anything else** | - | JSON `{source: "DockerDiscordControl", title, message, container, kind}` |

- The title is `DDC: <container> - <kind>`.
- Authentication works only through the URL (the Gotify token, the ntfy topic). There is no separate header field.
- Timeout 10 seconds. Any 2xx answer counts as delivered.
- Only watchdog notices use the webhook, not message-triggered rules.

---
*See also: [Auto-Action System](Auto-Action-System), [Container Groups](Container-Groups), [Admin Users](Admin-Users)*
