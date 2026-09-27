# Backup & Restore

Since v3.0, the web panel can save the complete configuration as one file and restore it again.

You will find it on the **System** tab, card **Backup & Restore**.

> **The backup is not encrypted.** It contains the bot token, the second factor (2FA secret) and the password hash. Keep it somewhere safe.

## Fields

| Field / Button | Purpose |
| :--- | :--- |
| **Panel password (asked again)** | Required for every step, even when you are logged in |
| **Download backup** | Downloads the backup file |
| **Backup file (.zip)** | Choose a backup to restore |
| **Check backup** | Uploads it and shows a preview. Nothing changes yet. |
| **Replace configuration and restart** | Carries out the restore |

The password prompt allows **5 attempts per minute** per address. A wrong password gets *"Wrong password."*, and too many attempts get *"Too many attempts - wait a minute."*

## Downloading a Backup

Enter the panel password and click **Download backup**. You get `ddc-backup-YYYYMMDD-HHMMSS.zip`.

**Included:** every file under `config/`, hidden files too, plus a manifest `ddc-backup.json`. The manifest records the DDC version, the creation time and a summary: the number of containers, tasks, auto-action rules, groups and files.

**Left out:** earlier backups (`config/backups/`), a pending restore, lock and temp files (`*.lock`, `*.tmp`), links and anything that is not a regular file.

The download is written to the User Action Log as `BACKUP`.

## Restoring a Backup

1. Choose the `.zip` file and enter the panel password.
2. Click **Check backup**. The panel shows a preview:
   > Backup from {date} (DDC {version}): {containers} containers, {tasks} tasks, {rules} rules, {groups} groups.

   and warns: *Everything currently configured is replaced, including the panel password and the second factor, which come from the backup. The current configuration is kept in config/backups/. DDC restarts.*
3. Click **Replace configuration and restart**.

What happens then:

- The current configuration is saved first as `config/backups/before-restore-YYYYMMDD-HHMMSS.zip`. The **newest five** are kept.
- The restore **replaces, it does not merge**. All files are unpacked into a staging folder and swapped in only when all of them are on disk. Everything else in `config/` is then removed (except `backups/`).
- The panel password and the 2FA state come from the backup. A backup without 2FA leaves 2FA off.
- The restore is written to the User Action Log as `RESTORE`.
- DDC restarts its own container. The page shows *"Configuration restored - DDC is restarting. The page reloads in a moment."* and reloads after about 30 seconds.

To undo a restore, restore the matching `before-restore-*.zip` from `config/backups/` the same way.

## What Is Refused

An uploaded file is treated as untrusted. If it is refused, the message is *"This file cannot be restored: {reason}"* and **nothing changes**.

| Reason | Limit |
| :--- | :--- |
| File too large | over 50 MB |
| Not a zip archive | - |
| Too many files | over 5000 |
| Unpacks too large | over 200 MB |
| A path that leaves the configuration | absolute path, `..`, `\` or `:` in a name |
| A link inside the archive | - |
| No DDC manifest | "it was not made by DDC" |
| Unknown backup format | - |
| No `config.json` | - |
| Contains files a backup never contains | earlier backups, lock or temp files |

A plain zip of a `config/` folder (made by hand, or by v2.x) has no manifest and is refused.

## Versions

Only the backup format is checked, not the DDC version. **Backups made by v3.0 are not meant for v2.4.1**, because going back to v2.4.1 is not supported (see [Upgrading to v3.0](Upgrading-to-v3)).

## Manual Backup

You can still copy the `config/` directory by hand while the container is stopped. See [Configuration](Configuration#configuration-backup).

---
*See also: [Web UI Settings](WebUI_Settings), [Two-Factor Authentication](Two-Factor-Authentication)*
