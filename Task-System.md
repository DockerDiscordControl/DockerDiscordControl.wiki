# Task System

DDC includes a task scheduler that runs Docker container actions on a schedule. Tasks are managed in the Web UI (Automation tab) and through buttons in Discord.

## Overview

The task system provides:
- **Scheduled container actions**: start, stop or restart a container - or a whole **Container Group**
- **Six cycles**: once, daily, weekly, monthly, yearly, and cron (cron in the Web UI only)
- **Collision detection**: two tasks for the same container may not be scheduled within 10 minutes of each other
- **Management via Discord buttons**: list, create and delete a container's tasks from its info panel
- **Management via Web UI**: create, list, filter, edit, switch active/inactive, delete

## Supported Actions

| Action    | Description                 |
|-----------|-----------------------------|
| `start`   | Start a stopped container   |
| `stop`    | Stop a running container    |
| `restart` | Restart a running container |

Defined in `VALID_ACTIONS` in `services/scheduling/scheduled_task.py`.

## Cycles

| Cycle     | Required Fields          | Description |
|-----------|--------------------------|-------------|
| `once`    | year, month, day, time   | Runs exactly once, then is marked completed and deactivated |
| `daily`   | time                     | Every day at the given time |
| `weekly`  | weekday, time            | Every week on the given weekday |
| `monthly` | day (1-31), time         | Every month on that day. **Day 29, 30 or 31 falls on the last day of a shorter month** - the task still runs every month. |
| `yearly`  | month, day, time         | Every year on that date. 29 February falls back to 28 February in non-leap years. |
| `cron`    | cron string (5 fields)   | Any cron expression, e.g. `0 4 * * 0`. Validated on save; an unreadable expression is refused. Web UI only. |

If you relied on the old behaviour of a monthly task skipping short months, use a cron expression instead.

All times are in **HH:MM** (24-hour) format and are local times in the task's timezone (see below).

## Targets: Containers and Groups

A task targets either one container or one of your **Container Groups** (made on the Containers tab; they do not depend on Docker labels). A group task acts on the group's containers one after another, with the same pacing as the bulk buttons. It is reported as a **failure** - not as success - when the group no longer exists, is empty, or names a container DDC no longer has, or when the action failed for a member.

Group targets are chosen in the Web UI (the Container dropdown lists "Container Groups" below the containers). Discord's task buttons work per container.

## Only When Nobody Plays

*(v3.1)* A **restart** or **stop** task can wait for an empty game server and warn the players first. Start tasks have no such options.

| Option | Limits | Meaning |
| :--- | :--- | :--- |
| **Only when nobody plays** | on/off | The task waits until the player count of its container (every member, for a group) is 0. |
| **Wait at most (minutes)** | 1-720, default 120 | When this time is up, the task runs anyway, so a daily restart stays guaranteed: "restart daily at 4, but only once nobody plays, at the latest at 6". |
| **Warn in Discord before (minutes, 0 = off)** | 0-60 | Posts a warning such as `⚠️ **Valheim** will restart in 10 minutes. Players online: 2` in every status **and** control channel. |

**When the warning comes:**

- Without waiting: that many minutes before the scheduled time.
- With waiting: before the latest moment (the end of the wait), and only while someone still plays. An empty server needs no warning; the task then runs at once.
- If DDC could not warn in time (it was restarted, for example), it posts the warning when it can and waits the warning time before acting.

The warning stays in its channels until 15 minutes after the moment it announces (see [Message Lifetimes](Configuration#message-lifetimes)).

**The player count:** the options use the count from the **Players** column of the container table (see [Info Display and Player Counts](Info-Display-and-Player-Counts)).

- A count that **cannot be read by its set-up** counts as **empty**: the Players box is not ticked, player counts are switched off in Advanced Settings, or the game does not answer the player query. This is checked when the task is saved, and the panel (or Discord) says so.
- A count that is set up but **fails at the moment** counts as **occupied**: the task waits, at the latest until the end of the wait.

**Where to set it:** in the **Schedule New Task** form and the task edit dialog (the options appear for restart and stop), and in Discord in two dropdowns under the confirmation of a new restart or stop task: *Wait for an empty server?* (run at its time, or at most 1, 2 or 4 h) and *Warn the players before?* (no warning, or 5, 10, 15 or 30 minutes). The task list shows the options next to the schedule.

## Creating Tasks via Discord

There are no slash commands for tasks; scheduling in Discord is done with buttons.

### How to Access

The ⏰ button sits on a container's **info panel for admins**. You get that panel when you press ℹ️ for a container and you are allowed to control it:

- in a **control channel** (container panel ℹ️, or `/info <container>` there), or
- as a **registered admin** in a status channel: 🛠️ on the `/ss` overview -> pick the container -> ℹ️ on its admin panel.

The info panel shows 📝 (edit info), 🔒 (protected info), ⏰ (tasks) and 📋 (logs). Pressing ⏰ lists the container's tasks (first 10: active state, action, cycle, last run, next run, ID) with three buttons:

- **Add Task** (green) - dropdown-based creation
- **Delete Tasks** (red) - delete buttons for the container's tasks
- **Auto-Action** (blue) - the auto-actions affecting the container

### Task Creation Flow (Discord)

1. **Cycle** - daily, weekly, monthly, yearly or once
2. **Action** - only the actions this container allows (start/stop/restart ticked in the Web UI) are offered; if none are allowed, creation is refused
3. **Day / date** - depending on the cycle:
   - **Daily**: nothing
   - **Weekly**: weekday
   - **Monthly**: day of the month (1-31, in two pages)
   - **Yearly**: day and month
   - **Once**: day, month and year

   *(v3.1.1)* Only dates that exist are offered: after the day, the month dropdown lists only the months that have it (the 31st: seven months, the 30th: all but February), and for a one-time task the year dropdown lists only the years in which the date exists (29 February: leap years). 29 February stays possible for a yearly task and runs on the 28th in ordinary years, as in the Web UI.
4. **Time** - full hours, 00:00 to 23:00
5. **Create Task** (enabled once everything is chosen)
6. For a restart or stop: optionally the two dropdowns for [only when nobody plays](#only-when-nobody-plays) and the warning, under the confirmation

The task gets the configured timezone and the Discord user as creator. It is checked again on creation: the channel must have the `schedule` permission (control channels) **or** you must be an admin allowed to control this container (an admin with a container assignment only for their own containers), and the action must still be allowed.

Errors shown: a time conflict (another task for this container within 10 minutes), a time in the past, or *(v3.1.1)* a date that does not exist, from a panel opened before the dropdowns filtered: `There is no day 31 in February.` No task is created then. Until v3.1.0 a yearly task for 31 February was saved and ran on 28 February without a word.

### Task Deletion (Discord)

**Delete Tasks** shows one button per task of the container (up to 24; the 25th place is the ✕). Each label is the cycle letter, the next run and the action emoji:

- **O** = Once, **D** = Daily, **W** = Weekly, **M** = Monthly, **Y** = Yearly (a cron task shows `?`)

## Managing Tasks via Web UI

On the **Automation** tab: the **Schedule New Task** form and the **Scheduled Tasks** list (filter: All Statuses / Active Only / Deactivated / Expired; edit dialog with "Task is active"). All routes are under `/tasks/` and require login.

### Web UI Endpoints

| Method   | Route                      | Description                              |
|----------|----------------------------|------------------------------------------|
| `GET`    | `/tasks/list`              | Returns all tasks as JSON                |
| `POST`   | `/tasks/add`               | Creates a new task                       |
| `GET`    | `/tasks/form`              | Displays the task creation form          |
| `POST`   | `/tasks/update_status`     | Switches a task active/inactive          |
| `DELETE` | `/tasks/delete/<task_id>`  | Deletes a task                           |
| `GET`    | `/tasks/edit/<task_id>`    | Gets task details for editing            |
| `PUT`    | `/tasks/edit/<task_id>`    | Updates a task                           |
| `POST`   | `/tasks/retime`            | Moves tasks to the new panel timezone (keeping their clock time) |

Business logic lives in `TaskManagementService` (`services/web/task_management_service.py`).

### Web UI Task Creation

`POST /tasks/add` takes JSON:

```json
{
  "container": "my-container",
  "action": "restart",
  "cycle": "daily",
  "schedule_details": {
    "time": "03:00"
  },
  "timezone_str": "Europe/Berlin",
  "status": "pending",
  "description": "Optional description",
  "target_is_group": false
}
```

With `"target_is_group": true`, `container` is the name of a Container Group.

For a restart or stop, `schedule_details` can also carry `"options": {"wait_for_empty": true, "max_wait_minutes": 120, "warn_minutes": 10}` ([only when nobody plays](#only-when-nobody-plays)). Values outside the limits are refused.

`schedule_details` by cycle:
- **daily**: `{"time": "HH:MM"}`
- **weekly**: `{"time": "HH:MM", "day": "Mon"}` (weekday name or abbreviation of at least 3 letters, or 0-6 with Monday = 0)
- **monthly**: `{"time": "HH:MM", "day": 15}`
- **yearly**: `{"time": "HH:MM", "month": 7, "day": 4}`
- **once**: `{"time": "HH:MM", "year": 2026, "month": 12, "day": 25}`
- **cron**: `{"cron_string": "*/5 * * * *"}`

Tasks created in the Web UI are marked with the creator "Web UI".

## Time and Timezone Handling

- Every task stores its **own timezone** (`_timezone_str`), taken from the configured timezone when it is created.
- Next runs are calculated in that timezone, with the UTC offset valid on the day of the run (daylight saving time is handled).
- **Changing the panel timezone** does not silently move existing tasks. After the save, the panel asks: **keep the clock time** (10:00 stays 10:00, now in the new zone - tasks are moved via `/tasks/retime`) or **keep the moment** (the task keeps running at the same instant). Answering nothing keeps the moment.

## Task Storage

Tasks are stored as a JSON array in `config/tasks.json`, created automatically if missing.

```json
{
  "id": "uuid-string",
  "container": "container-or-group-name",
  "action": "start|stop|restart",
  "cycle": "once|daily|weekly|monthly|yearly|cron",
  "schedule_details": {
    "time": "HH:MM",
    "day": 15,
    "month": 7,
    "year": 2026,
    "cron_string": "only for cron",
    "options": {"wait_for_empty": true, "max_wait_minutes": 120, "warn_minutes": 10}
  },
  "created_at": "2026-06-15T03:00:00+02:00",
  "created_at_local": "2026-06-15 03:00:00 CEST",
  "status": "pending|completed",
  "is_active": true,
  "target_is_group": false,
  "_description": "",
  "_created_by": "Web UI or the Discord user",
  "_timezone_str": "Europe/Berlin",
  "_last_run_ts": null,
  "_next_run_ts": 1750000000.0,
  "last_run_success": null,
  "last_run_error": null
}
```

Only the keys that apply to the cycle are written into `schedule_details`; `options` only when one of them is set. Fields prefixed with `_` are internal metadata.

### Caching

`SchedulerRuntime` (`services/scheduling/runtime.py`) keeps an in-memory task cache, a per-container cache and file-change tracking, so `tasks.json` is only re-read when it changed. Reads and writes of `tasks.json` are done under a lock shared by all writers.

## Scheduler Service Architecture

### No APScheduler at Runtime

DDC uses its own scheduler service, not APScheduler.

### SchedulerService

Defined in `services/scheduling/scheduler_service.py`, started by the bot startup step `app/bot/startup_steps/scheduler.py`:

1. In normal operation it runs as a task on the bot's own (already running) asyncio loop.
2. Only when no loop is running (tests, legacy path) does it start a daemon thread with its own loop (using `uvloop` if available).
3. It checks for due tasks every `CHECK_INTERVAL` seconds (default 60).

### Execution Flow

Each check cycle:

1. Load tasks from `config/tasks.json` (with change detection).
2. Keep active tasks (`is_active == True`) whose `next_run_ts` has been reached.
3. Skip a task that is already running, or one already executed for this time. A task whose run for this time had already begun (`_last_run_ts >= _next_run_ts`, e.g. interrupted by a DDC restart) is not repeated: it is moved to its next run, and a one-time task is switched off.
4. **Missed runs**: a task late by more than `max(3 x CHECK_INTERVAL, 300)` seconds (plus its wait time, if it waits for an empty server) is not executed. It is marked failed with "Missed scheduled time ... not executed"; a recurring task moves to its next occurrence, a one-time task is deactivated.
5. Due tasks run in batches of `TASK_BATCH_SIZE` (default 5), limited by free slots of `MAX_CONCURRENT_TASKS` (default 3); the rest wait for the next cycle.
6. Tasks created in Discord are checked against the container's current allowed actions first; a no-longer-allowed action is skipped and recorded as failed. Web UI tasks are not checked.
7. The run is written down before the Docker action. Timeouts:
   - `start`: 60 s, one retry at 1.5 x.
   - `stop` / `restart`: one attempt, timeout `max(60, container StopTimeout + 30)` s. They are never sent twice, because the first may still be in progress.
   - Group tasks: each member with its own timeout.
8. After execution:
   - **One-time tasks**: `status = completed`, `is_active = False`, no next run.
   - **Recurring tasks**: next run recalculated, `status = pending`.
   - Only the run's results are written back, so an edit made while the task ran is kept.
9. Results are logged to the User Action Log.

### Dynamic Sleep Interval

- **Base**: `CHECK_INTERVAL` (default 60 s).
- If the last check took more than 5 s, the interval doubles (max 300 s).
- If `MAX_CONCURRENT_TASKS` are running, 30 s are added (max 180 s).
- After an error, the interval doubles (max 300 s).
- *(v3.1)* The sleep is cut short when a player warning is due or a task that waits for an empty server may run, so a warning of one or two minutes is not skipped.

### Configuration Settings

| Setting                          | Default | Description                                    |
|----------------------------------|---------|------------------------------------------------|
| `DDC_SCHEDULER_CHECK_INTERVAL`   | `60`    | Seconds between check cycles                   |
| `DDC_MAX_CONCURRENT_TASKS`       | `3`     | Maximum tasks executing at the same time       |
| `DDC_TASK_BATCH_SIZE`            | `5`     | Tasks per batch                                |

Set them in the Web UI (System tab -> Advanced Settings -> Scheduler Throughput; a restart is needed) or as environment variables (fallback).

### Collision Detection

Before a task is added or updated, `check_task_time_collision()` checks whether another task for the **same container** runs within 10 minutes (`MIN_TASK_INTERVAL_SECONDS = 600`). The check is per container name, not global.

### Upgrade: Long-Dead Tasks

Once per installation, active recurring tasks whose next run lies far in the past (about two cycles: daily > 2 days, weekly > 14 days, monthly > 62 days, yearly > 400 days) are paused with the note "Paused after upgrade: had not run since ...; re-enable if still wanted".

## System Tasks

Internal tasks have IDs starting with `SYSTEM_`. They are not saved in `tasks.json` and are added whenever tasks are loaded. The only one is `SYSTEM_DONATION_MESSAGE`: a donation message on the second Sunday of each month at 13:37, inactive when donations are disabled by key.

## Key Source Files

| File | Description |
|------|-------------|
| `services/scheduling/scheduled_task.py` | `ScheduledTask`, cycles and actions, next-run calculation |
| `services/scheduling/scheduler.py` | Loading and saving tasks, collision check, execution, the donation system task |
| `services/scheduling/task_input.py` | Checking user input for tasks: times, months, weekdays, dates that exist |
| `services/scheduling/scheduler_service.py` | `SchedulerService`, check loop, batches, missed runs |
| `services/scheduling/runtime.py` | `SchedulerRuntime`: caches, file tracking, tasks.json lock |
| `services/scheduling/group_tasks.py` | Executing a task on a Container Group |
| `services/scheduling/task_timezone.py` | Moving tasks to a new panel timezone |
| `services/scheduling/cron_check.py` | Cron expression validation |
| `services/scheduling/task_writeback.py` | Writing a run's results back without losing concurrent edits |
| `services/scheduling/schedule_helpers.py` | Validation helpers for the Discord task buttons |
| `services/scheduling/player_gate.py` | Only when nobody plays, and the player warning |
| `cogs/task_player_options.py` | The two Discord dropdowns for those options |
| `cogs/task_ui.py` | Discord task buttons and views (⏰, Add Task, Delete Tasks, creation dropdowns) |
| `app/blueprints/tasks_bp.py` | Flask routes for the Web UI |
| `services/web/task_management_service.py` | Business logic for Web UI task operations |
| `app/bot/startup_steps/scheduler.py` | Startup step that launches the scheduler service |

## Troubleshooting

### Task Not Executing

1. **Check `is_active`**: the task must be active (Web UI "Active" column).
2. **Check allowed actions** (Discord-created tasks): the action must still be ticked for the container; otherwise the run is skipped with "Action '...' is no longer allowed".
3. **Check `next_run_ts`**: if empty, no next time could be calculated (date in the past, invalid cron expression).
4. **Check "Last Run Result"**: "Missed scheduled time" means DDC was not running at that time; "Paused after upgrade" means it was paused once after an upgrade - re-enable it.
5. **Check the concurrent limit**: if 3 tasks are running, further tasks wait for the next cycle.
6. **Group tasks**: a group that is gone, empty, or names a container DDC no longer has makes the task fail.
7. **Review logs**: look for `ddc.scheduler_service` and `scheduler`.

### Expired One-Time Tasks

A one-time task whose time was missed is deactivated with the reason in "Last Run Result". A completed one-time task has `status: "completed"` and `is_active: false`. The Web UI list shows a task without a next run, or a completed one, as "Expired" (filter "Expired"), deactivates it, and refuses to activate it again.

### Task File Issues

If `config/tasks.json` contains invalid entries, the scheduler removes tasks that fail validation, saves the cleaned list and logs the number removed. A task whose validation could not be completed (an error during the check) is kept.
