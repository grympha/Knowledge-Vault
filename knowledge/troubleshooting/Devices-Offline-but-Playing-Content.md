---
tags: [troubleshooting, offline, device-status, heartbeat, android]
category: troubleshooting
source: Devices+Showing+as+Offline+but+Playing+Content+(Troubleshooting+Guide).doc
---

# Devices Showing as Offline but Playing Content

## Issue Description

Android-based CMS devices appear **offline** in the management platform while continuing to **play scheduled content normally** on-screen. This discrepancy causes confusion in monitoring and support operations.

## Known Symptoms

- Device shows as **offline** in CMS
- Content playback is **uninterrupted**
- Last ping or heartbeat to CMS is **outdated**

## Root Cause

**Incorrect system time on the device** prevents successful communication with CMS servers. This breaks synchronisation and causes the device to appear as offline, even though it is functioning correctly.

**Ticket Example:**
Ticket ID: #12494 — Subject: Prowtech — CMS offline devices increasing

## Resolution Steps

### 1. Validate Device Time Settings

- Navigate to device **Settings → Date & Time**
- Enable **"Set time automatically"** or sync with NTP

### 2. Manual Correction

1. Temporarily disable automatic time
2. Manually set the correct current date and time
3. Re-enable automatic time
4. Reboot the device and monitor CMS status

### 3. Remote Troubleshooting (if needed)

- Connect device to local network with a PC
- Use **AnyDesk** or **TeamViewer** for remote access
- Collect Android logs via **ADB** if accessible — see [[ADB-Connect-to-Android-Devices]]

### 4. Verify in CMS

- Confirm the device has resumed pinging CMS
- Check that it now appears **online** in the dashboard

## Related Notes

- [[How-to-Set-Device-Time]]
- [[Heartbeat-Mechanism]]
- [[Fluctuating-Device-Status]]
- [[ADB-Connect-to-Android-Devices]]
- [[AnyDesk-Remote-Access]]
