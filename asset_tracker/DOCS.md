# IT Asset Tracker

Web admin and API for the asset register. The Asset Scanner Android app connects to it.

## Settings (Configuration tab)
| Option | What it does |
|---|---|
| `admin_username` | Login for the web admin and the app |
| `admin_password` | **Required.** Set it before the first start. Changing it and restarting resets the password |
| `external_url` | Only if you reach this from outside through HTTPS (e.g. `https://assets.example.com` via Cloudflare Tunnel or Nabu Casa). Leave empty on the local network |

## Using it
- Web admin: **Open Web UI**, or `http://<home-assistant-ip>:8100/admin/`
- API for the app: `http://<home-assistant-ip>:8100/api/`

The host port (8100) can be changed in the **Network** section.

## Importing the old Google Sheet
1. In Google Sheets choose **File › Download › Microsoft Excel (.xlsx)**.
2. Open the web admin, go to **Assets** and press **Import from Google Sheet** (top right).
3. Choose the file and press **Preview**. Nothing is saved yet: you see how many assets each tab gives, plus a list of rows to check (duplicate serials or IMEIs, bad IMEI check digits) and rows skipped.
4. Press **Import**.

Asset IDs already on the server are left unchanged, so it is safe to run again. Remote PINs, admin passwords and finance numbers are not copied.

## Your data
Everything is stored in this add-on's own data folder (`assets.sqlite3` plus uploaded files) and is included in **Home Assistant backups**. The add-on is briefly stopped during a backup so the database copy is consistent.

## Reaching it from outside with Tailscale
With the Tailscale add-on running on Home Assistant and the Tailscale app on your phone, use the Home Assistant machine's Tailscale name or `100.x.x.x` address, e.g. `http://homeassistant:8100`. Tailscale encrypts the connection, and nothing is exposed to the internet. Leave `external_url` empty for this.
