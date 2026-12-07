# IT Asset Tracker: Home Assistant add-on repository

Home Assistant add-on for the in-house IT asset tracker. This repository holds only the add-on definition. The add-on image is built from the private `asset-tracker` repository and published to GitHub Container Registry.

## Install
1. In Home Assistant, go to **Settings → Add-ons → Add-on Store**.
2. Open the **⋮** menu (top right) → **Repositories**, add `https://github.com/hybrid87sg/asset-tracker-ha` and close.
3. Find **IT Asset Tracker** in the store and click **Install**.
4. On the **Configuration** tab set `admin_password`, then **Save**.
5. **Start** it, and turn on **Start on boot** and **Watchdog**.
6. **Open Web UI**, or go to `http://homeassistant.local:8100/admin/`.

Updates appear as normal add-on updates in Home Assistant.

## Add-ons
| Add-on | Description |
|---|---|
| [IT Asset Tracker](asset_tracker/) | Asset register web admin and API, port 8100 |
