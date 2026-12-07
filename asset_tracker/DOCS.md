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

## Your data
Everything is stored in this add-on's own data folder (`assets.sqlite3` plus uploaded files) and is included in **Home Assistant backups**. The add-on is briefly stopped during a backup so the database copy is consistent.

## Reaching it from outside with Tailscale
With the Tailscale add-on running on Home Assistant and the Tailscale app on your phone, use the Home Assistant machine's Tailscale name or `100.x.x.x` address, e.g. `http://homeassistant:8100`. Tailscale encrypts the connection, and nothing is exposed to the internet. Leave `external_url` empty for this.
