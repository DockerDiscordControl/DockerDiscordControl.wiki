# Container Groups and Compose Stacks

Since v3.0 you can group containers under a name of your choosing, such as "Game servers" or "Infrastructure", and use that group like a single container: in Discord, in scheduled tasks and in auto-action rules.

Compose stacks only group containers that were created with docker-compose, which on a typical Unraid server is none of them. Your own groups work for every container. DDC still recognises Compose stacks; see [Compose Stacks](#compose-stacks) below.

## Creating a Group

1. Web panel -> **Containers** tab -> table **Container Selection & Bot Permissions**.
2. Below the container rows is the heading row **Container Groups**. Click **+** to open the group dialog.
3. Enter a **Group name** and pick the containers. The picker offers containers DDC already has a configuration for, with a search box and **All** / **None** buttons that apply to the current search.
4. Click **Save group**.

To edit a group, click its name in the dialog (or the pencil in its row). **Rename group** appears while a group is loaded. A rename updates every place that uses the group: tasks, auto-action rules and admin assignments. Deleting a group leaves its containers untouched.

**Name rules:** required, at most 80 characters, no `/`, `\` or line break. Names are unique regardless of upper and lower case. The code sets no limit on the number of groups or members. A group without containers is allowed, but it does nothing until you add some.

## A Group Has Its Own Permissions

Each group appears as a row of its own in the container table, below the containers. The row has its own **Active** box and its own **Status / Start / Stop / Restart** boxes.

- These permissions belong to the **group**. They are independent of what each member container may do on its own. A container that is switched off in DDC, or that may only be stopped on its own, can still be restarted through a group that allows it.
- **A tick in a group row is saved immediately.** It does not wait for the page's Save button. If it fails, the row says *"Not saved - see the DDC log."*
- To switch a group off, untick its **Active** box.
- New groups start active, with all four permissions.

Groups are stored in `config/groups.json`.

## Missing Members

A group that names a container DDC no longer has says so instead of quietly shrinking:
- in the panel: *"No longer found: ..."*
- on the group's Discord panel: *"⚠️ No longer in DDC: ..."*
- in the overviews: a ⚠️ next to the group

A group action or task with a missing member counts as **failed**, even if every other member succeeded.

## Using a Group in Discord

- **Admin menu:** a group appears in the admin selection menu (🛠️) marked with 📁, after the containers. It is listed only if it is active and allows at least one action besides Status.
- **Group panel:** title `📁 <name>` with an overall lamp (🟢 all running, 🟡 some, 🔴 none), a count such as `2/3`, and one line per member. Buttons:
  - ▶️ Start, ⏹️ Stop, 🔄 Restart: each shown when the group allows that action
  - 🔧 Maintenance: when the watchdog watches a member or a pause is running (see [Container Watchdog](Container-Watchdog#maintenance))
  - Close
- **Overviews:** active groups that allow Status are listed below the containers, for example `🟢 Game servers 2/3`.
- Members are handled **one after another**, 0.5 seconds apart, with up to 30 seconds per member for a button press.

## Using a Group in a Scheduled Task

In the task form, the target list has an extra section **Container Groups** (shown as `name (N)`). Example: *every Sunday at 04:00, restart "Game servers"*. The task list marks such a task with a **Group** badge.

A group task reports **FAILURE**, not success, when:
- the group no longer exists, or is switched off
- the group does not allow the action
- the group has no containers
- any member failed, timed out or is missing

The error names the containers, for example `restart failed for: X; no longer in DDC: Y`.

Groups are available as targets in the web panel's task form. The Discord task buttons create tasks for single containers.

## Using a Group in an Auto-Action Rule

In the rule editor, groups are listed under **Container Groups** in both places:
- as the containers a rule **watches**. Example: *"for every container of this group: if it stops, restart it"*, or *(v3.1.1)* *"stop every server of 'Game servers' that nobody has played on for 30 minutes"* (see [Container Watchdog](Container-Watchdog#empty-game-servers-v311)).
- as the containers a rule **acts on**. Example: *"if the database dies, restart the whole group"*.

A deleted group matches **nothing**. It never falls back to "all containers". To act on a group, the group must be active and allow the action. See [Auto-Action System](Auto-Action-System) and [Container Watchdog](Container-Watchdog).

## Assigning a Group to an Admin

An admin can be assigned groups as well as single containers. See [Admin Users](Admin-Users).

## Compose Stacks

DDC reads a container's Compose project from the Docker label `com.docker.compose.project`.

- **Panel:** the container table shows `Stack: <name>` under the container. The **Sort by stack** button (shown when at least one container belongs to a stack) moves each stack's containers next to each other, at the position of the stack's first container. It only moves rows; click **Save** to keep the new order.
- **Admin Overview:** the stack's name appears in bold above its containers.
- **Restarting a stack from Discord:** the 🗂️ stack button is no longer added to new Admin Overviews. It still works on overview messages posted before the change. There it offers groups and stacks, restarts only running containers that are allowed to restart, and names what it left out. For new overviews, use a group through the 🛠️ admin menu instead.

---
*See also: [Task System](Task-System), [Auto-Action System](Auto-Action-System), [Admin Users](Admin-Users)*
