# Admin Users

DDC grants access **by Discord channel**, not by user:

- In a **control channel**, everyone who can write there may do everything.
- In a **status channel**, everyone sees the status, and the **admin list** decides who may also control containers there.

Since v3.0, an admin can be limited to some containers or [groups](Container-Groups).

## What an Admin Can Do

In status channels, an admin gets the Start/Stop/Restart buttons, tasks, container info and the admin control panel (🛠️). In control channels, admin status makes no difference, because everyone there already has full access.

Exception: the **Restart All** 🔄 and **Stop All** ⏹️ buttons of the Admin Overview (`/control`) always require the admin list, **even in control channels**. The list is checked again when you confirm.

## Adding Admins

### In the Web Panel

1. **Discord** tab -> section **Status Channels** -> **👤 Admin Users**.
2. Enter the **Discord User ID** (turn on Developer Mode in Discord, then right-click the user -> *Copy User ID*) and an optional note.
3. Click **Add**, then **Save Changes**.

### In Discord: `/addadmin`

`/addadmin` opens a dialog **➕ Add Admin User** with the field **Discord User ID** (digits only, 17-20 characters).

| Where | Who may use it |
| :--- | :--- |
| Control channel | Anyone in the channel |
| Status channel | Only admins **without** a container assignment |
| Any other channel | Nobody (*"The /addadmin command can only be used in control or status channels."*) |

An admin added this way has no container assignment, and the note reads *"Added via Discord by <name>"*. If the user is already on the list: *"⚠️ This user is already an admin."* The command has its own spam cooldown (5 s).

## Limiting an Admin to Some Containers

In the **Admin Users** dialog, each admin has an **All containers** checkbox:

- **Ticked** (default): the admin may control every container, including ones added later.
- **Unticked**: every current container and group is pre-ticked. Untick what this admin should not control. The summary shows `N of M`, or *"controls nothing"* if nothing is left ticked.

The panel refuses a name that is not a container and an assignment for an ID that is not on the admin list.

### What a Scoped Admin Can Do

| Action | Scoped admin |
| :--- | :--- |
| Buttons, admin menu and tasks in status channels | Only the assigned containers and groups |
| **Restart All** / **Stop All** | Act only on the admin's own containers. The rest are left alone. |
| Stack restart (older overviews) | Restarts only the admin's containers and names the ones not touched |
| 🔧 Maintenance on a group | Pauses only the admin's containers and lists the rest as *"Left out, not assigned to you"* |
| `/addadmin` in a status channel | **Not allowed** (*"Only admins without a container assignment can add new admins in status channels..."*) |
| Anything in a control channel | Everything, like everyone else there. The assignment applies in status channels. |

## Storage

`config/admins.json`:

```json
{
  "discord_admin_users": ["123456789012345678"],
  "admin_notes": {"123456789012345678": "Alice"},
  "admin_containers": {"123456789012345678": ["valheim", "group:Game servers"]}
}
```

- No entry under `admin_containers`: every container.
- A list: exactly those containers (`group:<name>` for a group).
- An empty list: nothing.

The admin list is cached for up to 5 minutes.

---
*See also: [Security](Security), [Container Groups](Container-Groups), [Web UI Settings](WebUI_Settings)*
