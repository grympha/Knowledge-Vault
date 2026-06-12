---
tags: [troubleshooting, black-screen, sync, content-playback]
category: troubleshooting
source: LMX+Content+Black+Screen_Logo+Issue.doc
---

# Black Screen / Logo Issue — LMX Content

## Issue Summary

The LMX Content black screen issue occurs when a blank black screen or the LMX Content logo is displayed instead of scheduled content. This most commonly results from bulk content uploads over an unreliable internet connection.

---

## Scenarios That Cause the Black Screen

### 1. Bulk Uploading
Uploading and scheduling multiple items at once in a single publish action may cause publishing failures — content appears published but fails to reach the player.

### 2. Uploading Without Publishing
Leaving uploaded content in the playlist unpublished, assuming it will auto-sync.

### 3. Scheduling Too Close to Start Time
Scheduling content at the last minute without allowing time for sync.

### 4. Overloading Playlist with Unchecked Content
Adding multiple items without verifying resolution compatibility, file format, or errors.

### 5. Relying Entirely on Auto-Sync
Auto-sync does not handle: incorrect file formats, corrupted files, network interruptions, or placeholder content issues.

> See [[Content-Scheduling-Best-Practices]] for the full prevention guide.

---

## Possible Causes

| Cause | Details |
|-------|---------|
| Unstable internet | Sync issues between player and server |
| Graphics driver incompatibility | Outdated/incompatible GPU drivers cause rendering failure |
| Insufficient system resources | Low RAM, high CPU, or limited GPU memory |
| Software conflicts | Third-party apps (antivirus, Discord, NVIDIA ShadowPlay) interfering |
| Incorrect content format | Unsupported resolution or file format in the playlist |
| OS update incompatibility | Recent OS update broke LMX compatibility |
| Outdated application | Missing bug fixes or critical components |
| Playlist misconfiguration | Wrong daypart, spot, start/end date settings |

---

## Resolution Steps

| Step | Action |
|------|--------|
| Update GPU drivers | Ensure NVIDIA/AMD/Intel drivers are current |
| Verify installation files | Reinstall LMX or use file verification tool |
| Check system resources | Close unnecessary apps to free RAM and CPU |
| Disable conflicting software | Temporarily disable overlays and antivirus |
| Check OS compatibility | Try compatibility mode or roll back OS update |
| Improve network stability | Use wired connection; restart router |
| Check playlist content | Verify correct resolution and file format |
| Republish playlist | Re-publish after each change; don't bulk-publish |
| Update LMX application | Install latest version for bug fixes |
| Verify playlist configuration | Check spot, daypart, day prefs, repeat, start/end dates |
| Publish content individually | Upload and publish one item at a time |
| Schedule in phases | Schedule a few items, verify, then add more |

---

## Black Screen with Spot Content

**Possible causes:**
- Spot value set causes content to fail (e.g., spot = 100 → black screen; spot = 0 → plays correctly)
- Empty Default Playlist — no fallback content available

**Resolution:**
1. Add a JPG image to the **Default Playlist** as fallback content
2. Avoid leaving Default Playlist empty
3. If Spot is not needed, **untick the Spot checkbox** instead of setting a value

---

## Black Screen with HTML ZIP Files

**Root Cause:** ZIP file name matched the network folder name. In older CMS builds, the system extracted the ZIP into the network folder without creating a subfolder — path could not be resolved.

**Example:**
- Network folder: `The Weld`
- ZIP file: `The Weld.zip` → black screen
- Fix: Rename to `The Weld_lu.zip` → content plays correctly

**Affected versions:** Older CMS builds only. **CMS v1.0.35 and above** resolves this permanently.

---

## Additional Support

If the issue persists, contact LMX Content support and provide:
- Remote access via AnyDesk or TeamViewer — see [[AnyDesk-Remote-Access]]
- System logs and error messages
- Details of recent changes

## Related Notes

- [[Content-Scheduling-Best-Practices]]
- [[Content-Not-Syncing]]
- [[Old-Content-Still-Playing-RCA]]
- [[Unable-to-Publish-Error]]
- [[AnyDesk-Remote-Access]]
- [[Android-APK-Troubleshooting]]
