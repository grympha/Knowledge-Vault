---
tags: [troubleshooting, playlog, windows, player-version]
category: troubleshooting
source: Troubleshooting+-+Missing+Playlog(windows).doc
---

# Missing Playlog — Windows Player

**Ticket ID:** #11599

## Issue Statement

When downloading playlogs from the LMX Content platform, the detail section is **empty** — no playback data appears.

## Cause

The player was running an **outdated version** due to a configuration migration issue. This prevented syncing and stopped local playback data from being sent to the server.

## Troubleshooting Steps

### Step 1 — Get Remote Access

Get remote access to the affected player via **AnyDesk** or **TeamViewer**.
See [[AnyDesk-Remote-Access]].

### Step 2 — Check Daily Log File

Navigate to:
```
C:\Users\<username>\AppData\Roaming\mac-media-player\DailyLogs
```

Open the latest daily log file in **Notepad**.

Look for a **Device ID** entry within the log file.

### Step 3 — If Device ID Is Missing

Locate the `network_info.json` file:
```
C:\Users\<username>\AppData\Roaming\mac-media-player\storage
```

Use search to find `network_info.json` → open in Notepad → copy the **Device ID**.

### Step 4 — Update the Daily Log File

Paste the copied Device ID into the corresponding field in the daily log file.
Save the file.

### Step 5 — Reboot the Player

Restart the player device to initiate syncing with the server.
After rebooting, the player should begin syncing.
Playlogs can now be downloaded from the platform.

## Recommendation

To prevent similar issues in the future: **update the player to the latest version**.

## Related Notes

- [[Playlogs-General-and-Device-Level]]
- [[How-to-Generate-Device-Playlog]]
- [[AnyDesk-Remote-Access]]
