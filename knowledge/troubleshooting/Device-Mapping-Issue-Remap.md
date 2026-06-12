---
tags: [troubleshooting, device-management, network, location, remapping]
category: troubleshooting
source: Device+Mapping+Issue+–+How+to+Remap+Device+to+Correct+Network+&+Location.doc
---

# Device Mapping Issue — How to Remap a Device to Correct Network & Location

## Problem Summary

A device was:
- Mapped under the **wrong network and/or location**
- Displaying **unscheduled or unintended content**
- Monitored under **incorrect groupings** in the dashboard

## Root Cause

- Network or location was **incorrectly selected** during device creation
- Placeholder names like "Test Location" or "Test Playlist" were used by mistake
- Existing inactive or test networks were confused with live ones

## Resolution Steps

### Step 1 — Create a New Device Entry

1. Go to **Device Manager** on the LMX platform
2. Click **"Create Device"**
3. Under **Network**, select the correct value (e.g., Sarit Centre)
4. Under **Location**, select the correct value (e.g., Sarit Centre-TL)

### Step 2 — Pair the Device

Pair the physical device with the new entry using:
- **Device Code**, or
- **Pairing URL** (as used during initial setup)

### Step 3 — (Optional) Deactivate or Rename Old Device Entry

Deactivate the incorrectly mapped entry to avoid duplicates or confusion in the dashboard.

### Step 4 — Unpair / Reset the App on the Device

**Windows:**
- While the LMX Content App is running: press **Ctrl + L** to log out the current device pairing
- Enter the new verification code to re-pair with the correct entry

**Android:**
- Settings → Apps → Mac-media player → Storage → **Clear Data**
- Relaunch the LMX Content App
- Enter the new pairing code

> Alternatively, uninstall and reinstall the app.

## Best Practices

- Avoid using "Test" labels for production devices
- Establish and maintain proper naming conventions
- Double-check network and location selections during device creation
- Periodically audit and clean unused device entries

## Related Notes

- [[Create-a-Device]]
- [[Create-a-Network]]
- [[Create-a-Location]]
- [[How-to-Replace-a-Device]]
