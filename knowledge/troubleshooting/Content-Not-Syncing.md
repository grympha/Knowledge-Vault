---
tags: [troubleshooting, content-sync, windows, android, cms]
category: troubleshooting
source: Troubleshooting+Guide_+Content+Not+Syncing+in+CMS.doc
---

# Content Not Syncing in CMS

Step-by-step guide for diagnosing and resolving content syncing issues on both Windows and Android CMS devices.

## Step 1 — Verify Internet Connectivity

1. Check if the device is connected (Wi-Fi, Ethernet, or Mobile Data)
2. Open a browser → try `google.com` and the CMS platform URL
3. Run a speed test to verify stable bandwidth
4. Restart the router or switch to another network
5. If unstable, contact the network administrator

## Step 2 — Confirm CMS Platform Accessibility

1. Open browser → go to CMS platform
2. Log in with valid credentials
3. If the website is inaccessible:
   - Check for CMS downtime or maintenance notices
   - Try from another device on the same network
   - Use mobile hotspot to rule out network restrictions

## Step 3 — Disable Firewall & Security Restrictions

**Windows Players:**
1. Control Panel → Windows Defender Firewall
2. Click "Allow an app through Windows Firewall"
3. Ensure the CMS application is in the allow list
4. Temporarily disable firewall and antivirus, then restart CMS app

**Android Players:**
1. Disable any VPN, security, or firewall apps
2. Test the application after disabling restrictions

## Step 4 — Restart CMS Application & Device

1. Close CMS application completely (Windows: End Task in Task Manager)
2. Restart the device
3. Relaunch CMS and check if content syncs

## Step 5 — Verify Content Scheduling & Sync Status

1. Log into CMS Platform
2. Check content is properly scheduled under Content / Playlist section
3. Verify assigned playlist is **published** and **active**
4. Check last sync time on the CMS dashboard
5. If not updated recently → **manually trigger a sync**
6. If content still not updating → republish the playlist

## Step 6 — Confirm Online Status

1. CMS dashboard → Devices or Players section
2. Verify player is listed as **Online**
3. If player appears **Offline:**
   - Check network connection
   - Restart player and reattempt registration
   - Ensure correct CMS server is assigned

## Step 7 — Check Local Storage Availability

**Windows:** File Explorer → check drive where CMS is installed for free space
**Android:** Settings → Storage → check available space; clear cache if nearly full

## Step 8 — Update CMS Application & System Software

1. Check for CMS app updates (Windows or Android)
2. Install update and restart device
3. Ensure Windows OS or Android system is updated

## If Issue Persists — Contact Support

Provide to the support team:
- Device type (Windows or Android)
- CMS application version
- Network connection status
- Error messages and screenshots

Email: `support@movingwalls.com`

## Related Notes

- [[Old-Content-Still-Playing-RCA]]
- [[Black-Screen-Logo-Issue]]
- [[Heartbeat-Mechanism]]
- [[Fluctuating-Device-Status]]
