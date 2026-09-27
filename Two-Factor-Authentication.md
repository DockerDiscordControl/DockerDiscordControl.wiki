# Two-Factor Authentication

Since v3.0, the web panel can ask for a second factor after the password: a six-digit code from an authenticator app (TOTP). 2FA is offered and recommended, but never forced.

## Requirements

- **HTTPS.** 2FA can only be set up over HTTPS: set `DDC_TLS_MODE=proxy` (behind a reverse proxy) or `DDC_TLS_MODE=self-signed`. See [HTTPS and Reverse Proxy](HTTPS-and-Reverse-Proxy).
- An authenticator app. The panel suggests Aegis, 2FAS or Google Authenticator; any app for standard TOTP codes works.

## The Offer

While 2FA is off, every panel page shows a yellow box: **"Protect the panel with a second factor"**, with the buttons **Set up now** and **Later**. Over plain HTTP the box adds that setup needs HTTPS.

**Later** is stored for the whole installation, not per browser. After that, a small grey notice stays on every page until 2FA is on: *"Two-factor authentication is off - recommended for the web panel. Set up now"*. Switching 2FA off later brings the offer back.

## Setting It Up

1. Open the panel over HTTPS.
2. Go to **System** tab -> **Web UI Authentication** -> **Two-Factor Authentication** (or click **Set up now** in the offer).
3. Click **Set up now**. The page shows three steps:
   1. A QR code to scan with your app. The account appears as `DockerDiscordControl:<user>`.
   2. **Or enter the key by hand**, if you cannot scan.
   3. **Six-digit code from the app**.
4. Click **Confirm and switch on**. 2FA is not active until this code is confirmed. A wrong code switches nothing on: *"That code did not match. Nothing was switched on - start the setup again."*
5. The **recovery codes** are shown, **only this once**. Save them with **Save as file** (`ddc-recovery-codes.txt`) or write them down, and keep them somewhere your phone is not.

When 2FA is on, the **Two-Factor Authentication** button turns green, and a line below shows how many recovery codes are left and how many devices are remembered.

## Logging In

1. Enter the panel password as usual.
2. DDC asks for the **"Code from your authenticator app, or a recovery code"**. Click **Continue**.

| Detail | Value |
| :--- | :--- |
| Code | 6 digits, new every 30 seconds (one step of clock drift is accepted) |
| Reuse | A code that was accepted once cannot be used again |
| Attempts | 5 per minute per address. More gets *"Too many attempts. Wait a minute and try again."* |
| Password change | A changed panel password asks for the code again |

## Recovery Codes

- **10 codes** in the format `xxxxx-xxxxx`. Case does not matter, and the hyphen is optional.
- Each code works **once**, in place of the six digits from the app.
- DDC stores only a hash of each code, so they cannot be shown again. There is no "new codes" button: to get a fresh set, switch 2FA off and set it up again.

## Remembered Devices

- On the code page, tick **Remember this device for 90 days** (never ticked by default). That browser then skips **the code only**. The password is still asked.
- The panel shows **Devices remembered right now: N**.
- The switch **Allow remembering devices for 90 days** is on by default. Switching it off forgets every remembered device at once.
- Changing the panel password, or switching 2FA off, also forgets all devices.

## HTTPS Only While 2FA Is On

While 2FA is on, DDC answers **only over HTTPS**. A plain HTTP request (including the login page) gets **403**:

```
Two-factor authentication is on, so DDC answers only over HTTPS.
Open the panel through your reverse proxy, or set DDC_TLS_MODE.
```

The response also shows the two ways to switch 2FA off without HTTPS (see below). The exceptions are `/static/`, `/health` and `/security/2fa/disable`.

## Session Timeout

With 2FA on, an idle session (default 30 minutes, `DDC_SESSION_IDLE_TIMEOUT`) really ends: the next page asks for the password and, unless the device is remembered, for a code.

## Switching 2FA Off

**In the panel:** open **Two-Factor Authentication**, enter a current code or a recovery code in **Code or recovery code to switch it off**, and click **Switch two-factor authentication off**. This deletes the secret, the recovery codes and the remembered devices.

**Without HTTPS:** post a current code together with the panel password:

```bash
curl -u admin -d code=123456 http://<host>:<port>/security/2fa/disable
```

## Lost Phone and Recovery Codes (Break-Glass)

Anyone with shell access to the Docker host can switch 2FA off:

```bash
docker exec -it -u ddc <container> python3 scripts/disable_2fa.py
```

The script does not delete the state. It **renames** `config/two_factor.json` to `two_factor.json.removed-YYYYMMDD-HHMMSS` and prints:

```
Two-factor authentication is now OFF. The old state is kept as ...
```

Renaming the file back restores 2FA with the same secret and the remaining recovery codes. Log in with the panel password and set 2FA up again under **System** -> **Web UI Authentication** -> **Two-Factor Authentication**.

## Where the State Lives

`config/two_factor.json` (file mode `0600`). It holds the secret, the hashes of the recovery codes, the remembered devices (as hashes) and the "Later" choice. If this file exists but cannot be read, the panel answers **503** (*"The two-factor state cannot be read; see the DDC log."*). A damaged file is never treated as "2FA off".

The file is part of a [Backup & Restore](Backup-and-Restore) backup. Restoring a backup brings its 2FA state with it, and a backup made without 2FA leaves 2FA off afterwards.

---
*See also: [HTTPS and Reverse Proxy](HTTPS-and-Reverse-Proxy), [Security](Security), [Web UI Settings](WebUI_Settings)*
