---
tags: [rca, android, apk, compatibility, root-cause]
category: rca
---

# RCA — Android APK Compatibility Issues

This document identifies root causes behind Android APK installation failures, app crashes, content playback errors, and sync issues specific to the LMX Content Android application.

## Root Causes

### 1. Android OS Version Below Minimum Requirement
- **Cause:** Device is running Android 10 or earlier; LMX Content requires Android 11+
- **Effect:** App installs but key features (VAST, HTML rendering, sync protocol) fail or are unavailable
- **Example:** VAST programmatic content does not play on Android 10 devices due to missing WebView support
- **Reference:** [[MW-Content-System-Requirements]]

### 2. Android WebView Version Outdated
- **Cause:** System WebView below version 120; required for VAST XML parsing and HTML5 widget rendering
- **Effect:** URL-based content, VAST ads, and HTML widgets render incorrectly or not at all
- **Fix:** Update Android WebView via Google Play Store → search "Android System WebView" → Update

### 3. App Storage Cleared Instead of Cache
- **Cause:** Operator or IT team clears app storage (not cache) during troubleshooting
- **Effect:** Device loses its registration sync with CMS; verification code is invalidated; a new device must be created in CMS
- **Critical distinction:**
  - ✅ Clear Cache — safe; resolves most app issues
  - ❌ Clear Storage — destroys device registration
- **Reference:** [[Android-APK-Troubleshooting]]

### 4. Insufficient Device RAM or Storage
- **Cause:** Device below minimum spec (4 GB RAM / 32 GB storage) or heavily used by other apps
- **Effect:** App crashes during content load; sync fails due to inability to write downloaded files
- **Example:** 2 GB RAM device freezes when playlist contains multiple HD videos

### 5. Installing SR Build on Incompatible Device
- **Cause:** SR (Software Rendering) build installed on a device that supports GPU acceleration, or vice versa
- **Effect:** Performance degradation, black screen, or rendering artifacts
- **When to use SR build:** Only on devices without hardware acceleration support

### 6. Required App Permissions Not Granted
- **Cause:** Storage, network, or display overlay permissions denied at OS level
- **Effect:** App cannot write downloaded content to disk; cannot display full screen; network access blocked
- **Fix:** Settings → Apps → LMX Content → Permissions → enable all required permissions

### 7. Auto-Launch Not Configured
- **Cause:** LMX app not set to launch automatically on device boot
- **Effect:** Device powers on but LMX does not start; screens remain blank until manual intervention
- **Fix:** Configure auto-launch in device settings or via ADB — see [[ADB-Connect-to-Android-Devices]]

### 8. APK Version Mismatch with CMS Server
- **Cause:** Player APK version incompatible with a recently updated CMS server protocol
- **Effect:** Sync and registration succeed but specific features (e.g., new widget types, schedule format) do not work
- **Example:** CMS updated to support Pull to Content; older APK does not implement the Pull to Content listener

### 9. Background Process Killed by Android Battery Optimisation
- **Cause:** Android OS kills LMX background sync service to save battery
- **Effect:** Content sync stops; heartbeat stops; device shows offline; screen plays stale content
- **Fix:** Disable battery optimisation for LMX Content — Settings → Battery → App Battery Usage → LMX Content → Unrestricted

### 10. Corrupted APK Installation
- **Cause:** APK file partially downloaded or interrupted during sideload installation
- **Effect:** App launches but crashes, freezes, or fails to connect to CMS
- **Fix:** Uninstall completely, re-download APK from CMS dashboard, reinstall

## Prevention

- Enforce minimum specs at device procurement — see [[Recommended-Android-Devices]]
- Always update WebView to the latest version on new device setup
- Document the "Clear Cache vs Clear Storage" distinction in all operator training
- Disable battery optimisation for LMX Content at deployment time
- Test APK compatibility on a single pilot device before fleet rollout

## Related Notes

- [[Android-APK-Troubleshooting]]
- [[MW-Content-System-Requirements]]
- [[Recommended-Android-Devices]]
- [[ADB-Connect-to-Android-Devices]]
- [[Device-Platform-Technical-Requirements]]
- [[Content-Sync-Failure-RCA]]
