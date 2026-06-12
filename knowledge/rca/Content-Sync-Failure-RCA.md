---
tags: [rca, content-sync, sync-failure, root-cause, cms]
category: rca
---

# RCA — Content Not Syncing to Device

This document identifies root causes behind content that fails to sync from the CMS to player devices. This is distinct from [[Old-Content-Still-Playing-RCA]], which covers the specific case of old content persisting. This RCA focuses on new content that never arrives.

## Root Causes

### 1. No Internet Connectivity on Device
- **Cause:** Device is disconnected from Wi-Fi, LAN, or mobile data
- **Effect:** Device cannot reach CMS to download playlist or content files
- **Example:** Ethernet cable unplugged after a cleaning session; content update scheduled for that day never arrives

### 2. Playlist Not Published After Change
- **Cause:** Content added, removed, or rescheduled in CMS but the Publish step was not executed
- **Effect:** Device continues to run the last published version; new content never pushed
- **Example:** Operator adds a new video to a playlist and clicks Save but not Publish → device never receives it

### 3. CMS Server Unreachable from Device Location
- **Cause:** DNS failure, ISP routing issue, or CMS maintenance window prevents the device from connecting
- **Effect:** Device cannot authenticate or download playlist manifest
- **Example:** CMS URL resolves to wrong IP due to DNS propagation delay after domain change

### 4. Firewall or Network Policy Blocking CMS Traffic
- **Cause:** Venue IT firewall blocks outbound connections to CMS server domains or ports
- **Effect:** LMX app connects to local network but cannot reach CMS; sync fails silently
- **Example:** Shopping mall IT policy blocks all traffic except port 80/443; LMX socket port blocked

### 5. Local Device Storage Full
- **Cause:** Device storage is at capacity; no room to write downloaded content files
- **Effect:** Download begins but fails partway; partial files not played; old content shown
- **Example:** 32 GB Android device with 4K content library; storage exhausted → new campaign cannot download

### 6. Content Assigned to Incorrect Device or Location
- **Cause:** Playlist published to wrong network, location, or device mapping
- **Effect:** Content reaches some devices but not the intended target
- **Example:** Campaign published to "Network A" devices; intended screen is in "Network B"

### 7. LMX App in Corrupted or Hung State
- **Cause:** App process running but internal sync loop has deadlocked or crashed
- **Effect:** Heartbeat continues (device shows online) but no content is downloaded
- **Example:** Android app shows "playing" status but no new content for 48 hours; force-stop and restart resolves it

### 8. Sync Interval Too Long
- **Cause:** Network-level Playlog and sync interval set to a high value (e.g., 60+ minutes)
- **Effect:** Content updates are delayed beyond operator expectations
- **Example:** Operator expects immediate sync; interval is set to 30 minutes; content appears "not syncing"

### 9. File Format or Size Incompatible with Device
- **Cause:** Uploaded content is in an unsupported format or exceeds the device's decoding capability
- **Effect:** Device downloads the file but cannot play it; reverts to default or previous content
- **Example:** `.avi` file uploaded and scheduled on an LG webOS device that only supports `.mp4`

### 10. Outdated LMX Application
- **Cause:** Running an old app version with a known sync bug or missing protocol support
- **Effect:** Sync logic fails for specific content types or schedule configurations
- **Example:** CMS updated to support a new playlist format; old app version does not understand the manifest structure

## Resolution Steps

Work through [[Content-Not-Syncing]] systematically before escalating.

Contact support: `support@movingwalls.com`

## Related Notes

- [[Content-Not-Syncing]]
- [[Old-Content-Still-Playing-RCA]]
- [[Black-Screen-RCA]]
- [[Heartbeat-Mechanism]]
- [[Auto-Sync-Explained]]
- [[Firewall-and-Network-Requirements]]
- [[Storage-Exhaustion-RCA]]
