# Upgrading to v3.0

Read this before you update from v2.x. From v3.0 to v3.1 is a plain image update; nothing on this page applies to it. Most installations need no changes. The items below are the ones that can change what you see.

**On Unraid, just update.** Settings, containers, channels, tasks, auto-action rules, translation pairs, the mech, the bot token and the password carry over - checked by replaying an update from v2.4.1 on Unraid with the template's own settings (also an old template without `PUID`/`PGID` and with a read-only socket). A running auto-action cooldown and a level-11 mech's power survive the update too. You may have to log in once more: the panel has a login page now; username and password are the same.

> **Keep a copy of your `config/` folder before upgrading.** Going back to v2.4.1 is not supported (see below).

## Check These Before You Update

### Behind a Reverse Proxy: Set `DDC_TRUSTED_PROXIES`

DDC no longer believes `X-Forwarded-*` headers from just anyone. Set `DDC_TRUSTED_PROXIES` to your proxy's address or CIDR range. Until you do, the action log and the rate limits see the proxy's address instead of the client's. With `DDC_TLS_MODE=proxy`, the variable is mandatory and DDC will not start without it. See [HTTPS and Reverse Proxy](HTTPS-and-Reverse-Proxy).

### `docker_socket_path` Is No Longer Used

Every Docker client follows `DOCKER_HOST`. If your configuration sets `docker_socket_path` to something other than `/var/run/docker.sock`, DDC says so once in the log.

### Do Not Start with `--user`

With `--user`, the new [Docker Socket Proxy](Docker-Socket-Proxy) cannot run. DDC then uses the raw socket and warns in the log. Start without `--user` and use `PUID`/`PGID` instead.

### Monthly Tasks on the 29th, 30th or 31st Now Run Every Month

They used to skip months without that day. Now they run on the last day of a short month, the same way a yearly task on 29 February falls back to the 28th. If you relied on the skip, use a cron expression.

### Stricter on Purpose

- **`/donate`** answers only in DDC's own channels (*"💝 /donate works in DDC's own channels."*). A public broadcast needs an amount, and one person can broadcast at most once every five minutes.
- **Admins with a container assignment** act only on their containers, including through Restart All, Stop All, a stack restart and maintenance. They cannot use `/addadmin` in status channels. See [Admin Users](Admin-Users).
- **Webhook-only auto-action rules** must name the webhook's ID under *Allowed User IDs*. Existing rules without one keep running and show an **Any webhook** badge, but saving one as active needs the ID. See [Auto-Action System](Auto-Action-System).
- **Channel translation** no longer translates other bots or webhooks. See [Channel Translation](Channel-Translation).

### Two-Factor Authentication Is Offered

After the update the panel offers 2FA, with a **Later** button. Nothing changes until you set it up. Once it is on, the panel answers **only over HTTPS**. See [Two-Factor Authentication](Two-Factor-Authentication).

## Going Back to v2.4.1 Is Not Supported

- v2.4.1 does not know [container groups](Container-Groups). The first scheduled task it runs rewrites `tasks.json` without the group marker. After that, every task aimed at a group acts on a **container** of that name, even after you upgrade again.
- v2.4.1 does not enforce the second factor.
- Backups made with v3.0's [Backup & Restore](Backup-and-Restore) are not meant for v2.4.1.

If you want a way back, keep a copy of `config/` from before the upgrade.

## New in v3.0 (Overview)

| Feature | Page |
| :--- | :--- |
| Allowlist proxy in front of the Docker socket | [Docker Socket Proxy](Docker-Socket-Proxy) |
| HTTPS (`DDC_TLS_MODE`) and trusted proxies | [HTTPS and Reverse Proxy](HTTPS-and-Reverse-Proxy) |
| Two-factor authentication | [Two-Factor Authentication](Two-Factor-Authentication) |
| Backup & restore in the panel | [Backup & Restore](Backup-and-Restore) |
| Container groups, Compose stacks | [Container Groups](Container-Groups) |
| Container watchdog, maintenance, alert webhook | [Container Watchdog](Container-Watchdog) |
| Admins limited to some containers | [Admin Users](Admin-Users) |
| Settings on tabs; 40 languages | [Web UI Settings](WebUI_Settings) |

---
*See also: [Installation Guide](Installation-Guide), [Troubleshooting](Troubleshooting)*
