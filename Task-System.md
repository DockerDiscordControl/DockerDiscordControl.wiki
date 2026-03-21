# Task System

DDC includes a task scheduling system that automates Docker container actions on configurable schedules. Tasks are managed through interactive Discord UI buttons and the Web UI.

## Overview

The task system provides:
- **Scheduled container actions**: start, stop, or restart containers automatically
- **Five recurrence cycles**: once, daily, weekly, monthly, and yearly
- **Collision detection**: prevents scheduling two tasks for the same container within a 10-minute window
- **Management via Discord UI buttons**: task creation and deletion through interactive dropdown menus on container status panels
- **Management via Web UI**: full CRUD operations (create, list, edit, toggle active/inactive, delete)

## Supported Actions

The scheduler supports three container actions:

| Action    | Description                 |
|-----------|-----------------------------|
| `start`   | Start a stopped container   |
| `stop`    | Stop a running container    |
| `restart` | Restart a running container |

These are defined in `VALID_ACTIONS` in `services/scheduling/scheduler.py`.

## Recurrence Cycles

| Cycle     | Required Fields                  | Description                        |
|-----------|----------------------------------|------------------------------------|
| `once`    | year, month, day, time           | Run exactly once at a specific date and time |
| `daily`   | time                             | Run every day at the specified time |
| `weekly`  | weekday, time                    | Run every week on the specified day |
| `monthly` | day (1-31), time                 | Run every month on the specified day |
| `yearly`  | month, day, time                 | Run every year on the specified date |

These are defined in `VALID_CYCLES` in `services/scheduling/scheduler.py`.

## Creating Tasks via Discord

Task scheduling in Discord is handled entirely through UI buttons on container status panels. There are no slash commands for task creation or deletion.

### How to Access

1. Use `/serverstatus` or `/ss` to display container status panels.
2. Click the **clock** button on a container panel to open the Task Management menu.
3. The menu presents three buttons:
   - **Add Task** (green) -- opens a dropdown-based task creation flow
   - **Delete Tasks** (red) -- shows a panel to delete existing tasks for that container
   - **Auto-Action** (blue) -- shows auto-actions affecting the container

### Task Creation Flow (Discord)

When you click **Add Task**, a sequential dropdown interface appears:

1. **Select Cycle** -- choose once, daily, weekly, monthly, or yearly
2. **Select Action** -- choose start, stop, or restart
3. **Select Time** -- pick the execution time (HH:MM, 24-hour format)
4. **Select Day/Date** -- depending on cycle:
   - **Daily**: no day selection needed
   - **Weekly**: pick a weekday (Monday through Sunday)
   - **Monthly**: pick a day of the month (1-31)
   - **Yearly**: pick month and day
   - **Once**: pick year, month, and day
5. Click **Create Task** (enabled once all required fields are filled)

The container name is determined automatically from the status panel you clicked.

### Task Deletion (Discord)

Clicking **Delete Tasks** loads all active tasks for that specific container and displays them with delete buttons. Each button is labeled with a cycle abbreviation:

- **O** = Once, **D** = Daily, **W** = Weekly, **M** = Monthly, **Y** = Yearly

### Viewing Tasks (Discord)

The `_impl_schedule_info_command` method supports viewing tasks with these period filters (provided via autocomplete):

- `all` -- all active tasks (default)
- `next_week` -- tasks due within the next 7 days
- `next_month` -- tasks due within the next 30 days
- `today` / `tomorrow` -- listed in autocomplete but handled as "all" in the current implementation

Tasks can also be filtered by container name. Results are displayed in an embed, sorted by next execution time, limited to 15 tasks per page.

### Permission Checks

Task commands check two levels of permissions:
1. **Container permissions**: the action (start/stop/restart) must be listed in the container's `allowed_actions` configuration.
2. **Channel permissions**: the channel must have `schedule` permission enabled in the DDC configuration.

## Managing Tasks via Web UI

The Web UI provides a REST API and a task form for full task management. All routes are under `/tasks/` and require authentication.

### Web UI Endpoints

| Method   | Route                      | Description                              |
|----------|----------------------------|------------------------------------------|
| `GET`    | `/tasks/list`              | Returns all tasks as JSON                |
| `POST`   | `/tasks/add`               | Creates a new task                       |
| `GET`    | `/tasks/form`              | Displays the task creation form          |
| `POST`   | `/tasks/update_status`     | Toggles a task's active/inactive status  |
| `DELETE` | `/tasks/delete/<task_id>`  | Deletes a task by ID                     |
| `GET`    | `/tasks/edit/<task_id>`    | Gets task details for editing            |
| `PUT`    | `/tasks/edit/<task_id>`    | Updates an existing task                 |

All endpoints delegate to `TaskManagementService` (`services/web/task_management_service.py`) for business logic.

### Web UI Task Creation

When creating a task via the Web UI (`POST /tasks/add`), the request body is JSON:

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
  "description": "Optional description"
}
```

The `schedule_details` object varies by cycle:
- **daily**: `{"time": "HH:MM"}`
- **weekly**: `{"time": "HH:MM", "day": "monday"}` (or weekday index 0-6)
- **monthly**: `{"time": "HH:MM", "day": 15}` (day of month, 1-31)
- **yearly**: `{"time": "HH:MM", "month": 7, "day": 4}`
- **once**: `{"time": "HH:MM", "year": 2025, "month": 12, "day": 25}`

## Task Storage

Tasks are stored as a JSON array in `config/tasks.json`. The file is created automatically if it does not exist.

### JSON Format

Each task is serialized with the following fields:

```json
{
  "id": "uuid-string",
  "container": "container-name",
  "action": "start|stop|restart",
  "cycle": "once|daily|weekly|monthly|yearly",
  "schedule_details": {
    "time": "HH:MM",
    "day": null,
    "month": null,
    "year": null
  },
  "created_at": "2025-06-15T03:00:00+02:00",
  "created_at_local": "2025-06-15 03:00:00 CEST",
  "status": "pending|completed",
  "is_active": true,
  "_description": "",
  "_created_by": "username",
  "_timezone_str": "Europe/Berlin",
  "_last_run_ts": null,
  "_next_run_ts": 1750000000.0,
  "last_run_success": null,
  "last_run_error": null
}
```

Fields prefixed with `_` are internal metadata. The file is sorted by container name and action for stable diffs.

### Caching

The scheduler uses a `SchedulerRuntime` object (`services/scheduling/runtime.py`) that maintains:
- **Tasks cache**: in-memory dictionary of task_id to ScheduledTask objects
- **Container cache**: tasks grouped by container name
- **File modification tracking**: the file is only re-read from disk when its modification time or size changes

## Scheduler Service Architecture

### No APScheduler at Runtime

Although APScheduler is listed in `requirements.txt`, the task system does **not** use APScheduler for scheduling. Instead, DDC implements its own custom scheduler service as a background daemon thread with an asyncio event loop.

### SchedulerService

Defined in `services/scheduling/scheduler_service.py`, the `SchedulerService` class:

1. **Runs as a daemon thread** that starts during bot startup (`app/bot/startup_steps/scheduler.py`).
2. **Creates its own asyncio event loop** in the background thread (attempts to use `uvloop` if available).
3. **Polls on a configurable interval** (default: 60 seconds) to find and execute due tasks.

### Execution Flow

Each check cycle follows this sequence:

1. Load all tasks from `config/tasks.json` (with file-change detection to avoid unnecessary reloads).
2. Filter to only active tasks (`is_active == True`).
3. For each active task, check if `next_run_ts` falls within the current time window. The window is `CHECK_INTERVAL * 1.5` seconds (default: 90 seconds) to avoid missing tasks due to scheduler delays.
4. Skip tasks already in the active execution set (prevents duplicate runs).
5. Process due tasks in batches of `TASK_BATCH_SIZE` (default: 5), respecting `MAX_CONCURRENT_TASKS` (default: 3).
6. Execute each task via `docker_action_service_first()`, which calls the Docker API. Execution has a 60-second timeout with one retry at 1.5x timeout.
7. After execution:
   - **One-time tasks**: marked as `completed`, set `is_active = False`, `next_run_ts = None`.
   - **Recurring tasks**: `calculate_next_run()` is called to set the next execution timestamp, status reset to `pending`.
8. Results are logged to the User Action Log.

### Dynamic Sleep Interval

The sleep between check cycles is dynamically adjusted:
- **Base interval**: `CHECK_INTERVAL` (default 60 seconds).
- If the last check took more than 5 seconds, the interval doubles (up to 300 seconds).
- If `MAX_CONCURRENT_TASKS` are already running, 30 seconds are added (up to 180 seconds).
- On error, the interval doubles (up to 300 seconds) to prevent error loops.

### Configuration Settings

| Setting                          | Default | Description                                    |
|----------------------------------|---------|------------------------------------------------|
| `DDC_SCHEDULER_CHECK_INTERVAL`   | `60`    | Seconds between task check cycles              |
| `DDC_MAX_CONCURRENT_TASKS`       | `3`     | Maximum tasks executing simultaneously         |
| `DDC_TASK_BATCH_SIZE`            | `5`     | Tasks processed per batch                      |

These can be set via:
1. `advanced_settings` in the DDC configuration (Web UI Advanced Settings)
2. Environment variables (fallback)

### Collision Detection

Before adding or updating a task, `check_task_time_collision()` checks whether another task for the **same container** is already scheduled within a 10-minute window (`MIN_TASK_INTERVAL_SECONDS = 600`). Collisions are checked only per-container, not globally.

## Time and Timezone Handling

- All times are entered in **HH:MM** (24-hour) format.
- Tasks are calculated and executed in the server's configured timezone, read from `config.timezone` (default: `Europe/Berlin`).
- Timezone objects are cached via `SchedulerRuntime` for performance.
- The `parse_time_string()` function also accepts alternative formats (e.g., `HH.MM`, `I:MM PM`) as fallbacks, and a bare number like `14` is interpreted as `14:00`.

## System Tasks

The scheduler also manages internal system tasks (prefixed with `SYSTEM_`). These are hard-coded, never saved to `tasks.json`, and always injected when tasks are loaded. Currently, the only system task is `SYSTEM_DONATION_MESSAGE` for periodic donation reminder messages.

## Key Source Files

| File | Description |
|------|-------------|
| `services/scheduling/scheduler.py` | `ScheduledTask` class, task CRUD, execution, validation, parsing |
| `services/scheduling/scheduler_service.py` | `SchedulerService` background daemon, check loop, batch execution |
| `services/scheduling/runtime.py` | `SchedulerRuntime` shared state, caching, file tracking |
| `services/scheduling/schedule_helpers.py` | Validation and creation helpers used by Discord command handlers |
| `cogs/scheduler_commands.py` | `ScheduleCommandsMixin` with implementation methods for schedule operations |
| `cogs/status_info_integration.py` | Discord UI buttons (`AddTaskButton`, `DeleteTasksButton`, `TaskCreationView`) |
| `cogs/autocomplete_handlers.py` | Autocomplete for container, action, cycle, time, weekday, month, day, year |
| `app/blueprints/tasks_bp.py` | Flask routes for Web UI task management |
| `services/web/task_management_service.py` | Business logic service for Web UI task operations |
| `app/bot/startup_steps/scheduler.py` | Bot startup step that launches the scheduler service |

## Troubleshooting

### Task Not Executing

1. **Check `is_active`**: the task must have `is_active: true` in `tasks.json`.
2. **Check container permissions**: the action must be in the container's `allowed_actions` list.
3. **Check `next_run_ts`**: if null, the next execution time could not be calculated (invalid date, past one-time task).
4. **Check for collisions**: another task for the same container within 10 minutes will block creation.
5. **Check concurrent limit**: if 3 tasks are already running, additional tasks are deferred to the next cycle.
6. **Review logs**: the scheduler logs detailed information at DEBUG level. Look for messages from `ddc.scheduler_service` and `scheduler`.

### Expired One-Time Tasks

One-time tasks whose `next_run_ts` is in the past are automatically deactivated (`is_active = False`) when viewed via the info command. Completed one-time tasks have `status: "completed"` and `is_active: false`.

### Task File Issues

If `config/tasks.json` becomes corrupted or contains invalid entries, the scheduler:
- Filters out invalid tasks on load (tasks that fail `is_valid()`)
- Saves the cleaned list back to the file
- Logs the number of removed tasks
