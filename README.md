# Homey Apps & Devices

A single HTML file that shows every app on your Homey Pro together with the devices it drives, read live from your Homey's local Web API. Open it in a browser, press Refresh, and you see the current state.

It answers questions such as:

- Which app does this device belong to?
- How many devices does each app have, and which of them are unavailable?
- Which devices still belong to an app I disabled or removed?
- Which apps have no devices at all?

## How this differs from Homey's own views

Homey already shows which app each device uses: in the mobile app under More, Apps (select an app to see its devices), and in the web app at my.homey.app/devices in the list view. This page builds on the same information and adds:

- all apps and their devices on one screen, with each app's status;
- devices that still belong to a disabled or removed app;
- unavailable devices per app, with Homey's own message;
- duplicate device names;
- apps without devices;
- filters on several zones and device types at once, and a CSV export.

## What the page shows

- **An overview band** with one row per app and one small square per device. Teal means reachable, red means unavailable. Click a row to jump to that app in the list.
- **Key figures**: installed apps (and how many are disabled), total devices, apps without devices, and unavailable devices.
- **Findings**:
  - devices of disabled or removed apps;
  - unavailable devices of apps that are running;
  - device names that appear more than once. Often one of them is a network or presence device for the same appliance.
- **A card per app** with its status (running, disabled, crashed) and its devices, grouped by driver. Each device shows its zone, type and status, including Homey's own message when it is unavailable. Cards you collapse stay collapsed the next time you open the page.
- **Search and filters**: search by device or app name, filter on one or more zones and one or more device types, or show only unavailable devices.
- **Apps without devices**, listed at the bottom (for example apps that only provide flow cards or logic).
- **CSV export** with one row per device.
- **English and Dutch**, following your browser language. You can switch with one click.

## Requirements

- A **Homey Pro (Early 2023) or later**. The page uses local API keys, which as far as I know older Homey Pro models and Homey Cloud do not offer.
- A computer, tablet or phone on the **same network** as your Homey.
- A recent browser (Chrome, Edge, Firefox or Safari).

## Installation

1. **Download** `homey-apps-devices.html` from this repository and save it anywhere on your computer.
2. **Create an API key** in the Homey web app at [my.homey.app](https://my.homey.app): Settings, API Keys, New API Key. Give it these three rights only:
   - View devices
   - View apps
   - View zones

   Copy the key; Homey shows it only once.
3. **Find the local IP address** of your Homey, for example in your router's list of connected devices.
4. **Open the file** by double-clicking it. A window asks for the address (for example `192.168.1.10`) and the API key. Click **Connect**.

From then on, opening the file loads the overview straight away.

## Using it

| Control | What it does |
|---|---|
| Refresh | Reads devices, apps and zones again. The time of the last update is shown next to it. |
| Export CSV | Downloads one row per device with app, app status, driver, zone, class and availability. Semicolon-separated, UTF-8. |
| English / Nederlands | Switches the language. Your choice is remembered. |
| Connection | Opens the window with the address and key, to change them or to remove the key from this browser with **Forget key**. |
| Search | Filters on device name, app name or driver. Matching apps open automatically. |
| Zones, Types | Tick one or more zones or device types. A socket that is set up as a light counts as a light. |
| Only unavailable | Shows only devices that are currently unavailable. |
| Expand all, Collapse all | Opens or closes all app cards. |

Your filters and collapsed cards are remembered between visits.

## Privacy and security

- The address and API key are stored in your browser's local storage on this computer only. They are not sent anywhere except to your own Homey.
- The page only sends read requests (GET) to your Homey. It cannot change anything.
- The key only needs the three view rights above. To revoke access, delete the key in the Homey web app.
- The only outside request is for the fonts (Google Fonts). Without an internet connection the page falls back to your system font and works as normal.

## Troubleshooting

| Message | Cause and fix |
|---|---|
| Your Homey cannot be reached | Check the address, and that this device is on the same network or VLAN as your Homey. |
| Homey rejects the API key (401) | The key is wrong or incomplete. Paste it again, or create a new one. |
| The API key may not read ... (403) | The key is missing a right. Create a key with View devices, View apps and View zones. If only zones or apps are missing, the page still shows what it can read. |

If something else goes wrong, open the browser's developer tools (F12) and look at the Console tab.

## How it works

The page calls three endpoints of the local Homey Web API with the key as a Bearer token:

- `/api/manager/devices/device/`
- `/api/manager/apps/app/`
- `/api/manager/zones/zone/`

Each device is assigned to the app named in its `driverId` (`homey:app:<app id>:<driver>`). Homey's built-in virtual devices are grouped under "Homey – virtual devices".

## Limitations

- It works on your local network only, not remotely through Homey Cloud.
- It does not refresh by itself. Press Refresh to read the current state.
- The overview shows which app drives each device. It does not show whether an app is used in flows. An app without devices is therefore not necessarily unused: many apps only provide flow cards, logic or a service.
- A device is assigned to the app named in its `driverId`. Some apps create devices with a driver from another app; for example, a virtual device made with the Virtual Devices app can carry a driver of the Device Capabilities app. Such a device is then listed under that other app.

## Version history

**1.0.0** First release.
