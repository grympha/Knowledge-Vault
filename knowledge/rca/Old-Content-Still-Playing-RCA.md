---
tags: [rca, content-sync, old-content, root-cause]
category: rca
source: Root+Cause+Analysis_+Old+Content+Still+Playing+on+CMS-Connected+Screens.doc
---

# RCA — Old Content Still Playing on CMS-Connected Screens

This document identifies root causes behind the issue where old content continues to play on screens after it has been removed or replaced in the CMS.

## Root Causes

### 1. Internet Connectivity Issues
- **Cause:** Device not connected or has unstable internet — cannot sync with CMS
- **Effect:** Devices continue playing previously cached content; new playlists not downloaded
- **Example:** Screen plays outdated content because the device failed to fetch updated playlist due to weak/disconnected internet

### 2. CMS Platform Inaccessible from Device
- **Cause:** Device cannot reach the CMS platform URL (DNS issues, firewall, ISP block)
- **Effect:** Scheduled changes cannot be received
- **Example:** CMS interface inaccessible → device keeps running old content

### 3. Firewall or Security Restrictions
- **Cause:** Firewall, antivirus, or VPN blocks the CMS application
- **Effect:** Syncing fails silently while app continues running in offline mode
- **Example:** CMS content update blocked → system falls back to old cached media

### 4. CMS Application Not Running Properly
- **Cause:** CMS app not restarted after network outage or OS issue
- **Effect:** Device does not pull latest playlist
- **Example:** Windows player crashed/hung, CMS app didn't resume sync automatically

### 5. Incorrect or Missing Content Scheduling
- **Cause:** Content not properly scheduled or published in CMS
- **Effect:** Device reverts to last valid playlist or fallback loop
- **Example:** New content uploaded but not attached to a playlist → screens loop older creatives

### 6. Device Marked as Offline in CMS
- **Cause:** CMS shows device offline due to lack of heartbeat/sync
- **Effect:** New content blocked from syncing
- **Example:** Screen appears online onsite but CMS cannot confirm → blocking new content

### 7. Local Storage Full
- **Cause:** Insufficient storage to download new content
- **Effect:** Device uses previously stored content; new content cannot be cached
- **Example:** Device at 100% disk usage → CMS playlist sync fails → outdated media on screen

### 8. Outdated CMS Application or OS
- **Cause:** Running outdated CMS app version or OS
- **Effect:** Compatibility issues prevent sync operations
- **Example:** New playlist logic doesn't apply because installed app version doesn't support it

### 9. Manual Republish Not Done
- **Cause:** After editing a playlist, the publish/republish step was skipped
- **Effect:** Changes made in CMS not pushed to devices
- **Example:** Creative removed from playlist but changes never published → device continues playing old schedule

### 10. CMS Not Assigned Correctly to Device
- **Cause:** Device pointing to incorrect CMS tenant or project
- **Effect:** Playlist updates delivered to another project, not the device
- **Example:** Device reinstalled but not correctly registered → linked to wrong CMS instance

## Resolution Steps

Review each root cause using [[Content-Not-Syncing]].

Contact support: `support@movingwalls.com`

## Related Notes

- [[Content-Not-Syncing]]
- [[Heartbeat-Mechanism]]
- [[Black-Screen-Logo-Issue]]
- [[Fluctuating-Device-Status]]
