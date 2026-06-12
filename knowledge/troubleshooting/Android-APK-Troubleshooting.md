---
tags: [troubleshooting, android, apk, mobile]
category: troubleshooting
source: Android+APK+Troubleshooting+Steps+for+LMX+Content.doc
---

# Android APK Troubleshooting Steps for LMX Content

## Critical Warning: Do NOT Clear Storage

Do not clear app storage — this causes the device to lose its sync with the platform.

- Clearing storage forces **re-registration** on the platform
- The verification code is **one-time use only** — a new device must be created to re-sync

**Instead: Clear Cache only** (Settings → Apps → LMX Content → Storage → Clear Cache)

---

## 1. Basic Checks

- Ensure device is powered on and connected to internet (Wi-Fi or mobile data)
- Verify APK is installed correctly and updated to the latest version
- Restart the device to refresh system processes

---

## 2. Application-Specific Issues

### App Not Opening or Crashing

1. **Clear Cache:** Settings → Apps → LMX Content → Storage → Clear Cache
2. **Check Storage Space:** Ensure sufficient available storage
3. **Restart Device**
4. **Reinstall APK** (only if above steps fail): Uninstall and reinstall the latest version

### Content Not Loading or Playing

1. Verify the device is online (open a web browser)
2. Check content resolution and file format (must match screen)
3. Confirm scheduling time and date are correct
4. Avoid overloading playlists with too many files
5. Restart the app and reload content

### Screen Stuck or Frozen

1. Force-stop: Settings → Apps → LMX Content → Force Stop
2. Restart the device

---

## 3. Network & Server Issues

### Content Not Updating

- Verify network connectivity (try another Wi-Fi or hotspot)
- Restart the router/modem
- Check for any CMS server outages

### Slow Performance or Buffering

- Reduce background apps running:
  - Tap Recent Apps button → swipe to close background apps
- Check available storage and free up space if necessary:
  1. Settings → Storage → review usage
  2. Settings → Apps → sort by size → uninstall or clear cache for large apps
  3. File Manager → delete old/unnecessary files

---

## 4. Device Compatibility & Settings

- Verify device meets minimum system requirements — see [[MW-Content-System-Requirements]]
- Ensure Android OS is updated to the latest supported version
- Check permissions: Settings → Apps → LMX Content → Permissions (ensure all required permissions are enabled)

---

## 5. Contact Support

Collect the following before contacting support:
- Device model and Android version
- APK version
- Screenshot or video of the issue
- Error messages (if any)

## Related Notes

- [[ADB-Connect-to-Android-Devices]]
- [[ADB-Over-WiFi-Unrooted-Android-TV]]
- [[AnyDesk-Remote-Access]]
- [[MW-Content-System-Requirements]]
- [[Recommended-Android-Devices]]
- [[Black-Screen-Logo-Issue]]
