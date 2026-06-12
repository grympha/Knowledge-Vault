---
tags: [customer-training, auto-boot, windows, configuration, power-management]
category: customer-training
source: Auto+Boot+_+Shutdown+Configuration+Guide.doc
---

# Auto Boot / Shutdown Configuration Guide

The Auto Boot / Shutdown feature enables the system to automatically power on and off based on predefined logic.

> **Default:** This feature is **disabled** by default and must be manually enabled after installation.
> For large-scale deployments, a pre-configured build with `"AUTO_POWER_ON_OFF": true` can be requested.

## Prerequisites (Complete in Order)

### 1 — Remove Lock Screen Password

1. Press **Win + R** → type `regedit`
2. Navigate to: `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon`
3. Set:
   - `AutoAdminLogon = 1`
   - `DefaultUserName = your username`
   - `DefaultPassword = your password`
4. Restart PC

### 2 — Enable Wake Timer Configuration (Mandatory)

Auto Boot relies on **Windows Wake Timers**. If disabled, the system will NOT power on automatically.

1. Open **Control Panel → Power Options**
2. Click **Edit Plan Settings** (active plan)
3. Select **Change advanced power settings**
4. Expand: **Sleep → Allow wake timers**
5. Set:
   - On battery → **Optional**
   - Plugged in → **Enabled**
6. Click **Apply → OK**

> ⚠️ If Wake Timers are disabled, Auto Boot will fail.

### 3 — Install / Update the Application

Ensure the latest version is installed and launches correctly. **Close the app before configuration.**

### 4 — Enable Auto Boot / Shutdown in Application Config

1. Navigate to: **Application Installation Directory → resources**
2. Open: `Configuration.json` (use Notepad / Notepad++ / VS Code)
3. Find: `"AUTO_POWER_ON_OFF": false`
4. Change to: `"AUTO_POWER_ON_OFF": true`
5. Save the file

## Summary Checklist

| Requirement | Status |
|-------------|--------|
| Lock screen password removed | ☐ |
| Wake timers enabled | ☐ |
| Application installed/updated | ☐ |
| `AUTO_POWER_ON_OFF` set to `true` | ☐ |

## Related Notes

- [[How-to-Set-Device-Time]]
- [[Create-a-Device]]
- [[Installation-Guide-Android-Windows]]
