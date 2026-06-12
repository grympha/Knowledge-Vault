---
tags: [support-playbook, content-not-playing, black-screen, sync, troubleshooting]
category: support-playbooks
---

# Support Playbook — Content Not Playing Investigation

**Use this playbook when:** A screen is showing a black screen, the LMX logo, old content, wrong content, or content at the wrong time.
**Optimised for:** Support engineers and AI-guided first response.
**Average resolution time:** 5–15 minutes for common causes; escalate at 30 minutes.

---

## Step 0 — Collect Before Starting

| Required | How to Get |
|---------|-----------|
| What is on screen right now? | Ask on-site contact or check via AnyDesk |
| Device name, OS, LMX app version | CMS → Devices Manager |
| Network, Location, Playlist name | CMS → device detail |
| Is the device Online or Offline in CMS? | CMS dashboard |
| When did the issue start? | Ask operator |
| Was content recently changed or published? | Ask operator; check CMS publish history |
| Content file name(s) affected | CMS → playlist detail |

---

## Branch Select — What is currently on screen?

**→ BLACK SCREEN or LMX LOGO:** Go to **[BRANCH A — Black Screen / Logo](#branch-a--black-screen--logo)**

**→ OLD CONTENT playing (new campaign not appearing):** Go to **[BRANCH B — Old Content / New Content Not Syncing](#branch-b--old-content--new-content-not-syncing)**

**→ WRONG CONTENT (different brand or campaign):** Go to **[BRANCH C — Wrong Content](#branch-c--wrong-content)**

**→ CONTENT PLAYS AT WRONG TIME:** Go to **[BRANCH D — Wrong Time / Scheduling Error](#branch-d--wrong-time--scheduling-error)**

---

## BRANCH A — Black Screen / Logo

### A1 — Is the device showing as Online in CMS?

**→ NO — device is Offline:**
The black screen may be caused by the device being fully offline.
🔀 Switch to [[Playbook-Device-Offline-Investigation]] first.
Return to this playbook at **[A4]** once the device is online.

**→ YES — device is Online:**
Go to **[A2]**

---

### A2 — Is the Default Playlist populated with at least one image AND one video?

> CMS → Setup → Default Playlist. Check if at least 1 image and 1 video are scheduled and active.
> An empty Default Playlist causes black screen when spot-based content fails or no active schedule is found.

**→ NO — Default Playlist is empty or has only one content type:**
1. Add at least one image and one video to the Default Playlist
2. Approve and publish
3. Wait one sync cycle (~15 min) and verify on screen

✅ **RESOLVED** if content appears.

**→ YES — Default Playlist has content:**
Go to **[A3]**

> RCA reference: [[Black-Screen-RCA]] — Root Cause #2
> Reference: [[How-to-Add-Remove-Content-Default-Playlist]]

---

### A3 — Is the affected content published in CMS?

> In CMS: open the playlist → check each schedule item. Look for "Published" status. "Saved" or "Draft" means the device has NOT received it.

**→ NO — content is saved but not published:**
1. Click Publish on the playlist
2. Wait one sync cycle and verify

✅ **RESOLVED** if content appears after publish.

**→ YES — content is published:**
Go to **[A4]**

> RCA reference: [[Content-Sync-Failure-RCA]] — Root Cause #2

---

### A4 — Is the scheduling configuration correct?

> Check the schedule entry in CMS for the affected content. Verify all of the following:

| Field | What to Check |
|-------|--------------|
| Start date | Is today's date on or after the start date? |
| End date | Has the end date already passed? |
| Day preferences | Is today's day of week included? |
| Daypart | Does the current time fall within the daypart window? Check AM/PM. |
| Spot value | Is Spot enabled with a value that causes failure? (Spot = 100 → black) |

**→ NO — configuration error found:**
1. Correct the schedule
2. Republish
3. Wait one sync cycle

✅ **RESOLVED** if content appears.

**→ YES — schedule configuration looks correct:**
Go to **[A5]**

> RCA reference: [[Black-Screen-RCA]] — Root Cause #8

---

### A5 — Is the content file format supported on this device platform?

> Check the file extension and platform against the compatibility table.

| Platform | Supported Video | Supported Image |
|----------|-----------------|----------------|
| Windows 10/11 | MP4, MOV, WEBM, WMV | JPG, PNG, GIF |
| Android 11+ | MP4, MKV | JPG, PNG |
| LG webOS | MP4 only | JPG, PNG |
| BrightSign | MP4 only | JPG, PNG |
| Linux | MP4, MOV, WEBM | JPG, PNG |

Reference: [[Supported-Content-Formats-and-Limits]]

**→ NO — format is not supported:**
1. Re-encode or convert the file to MP4 H.264
2. Re-upload and reschedule
3. Republish

✅ **RESOLVED** if content plays after format correction.

**→ YES — format is supported:**
Go to **[A6]**

---

### A6 — Has content synced to the device?

> Access the device via AnyDesk or ADB. Check whether the content file physically exists in the LMX app's local storage folder.

**→ NO — file is not on device:**
Content downloaded but failed. Common causes:
1. Network interruption during download → retry by republishing
2. Device storage full → check available space (see [[Storage-Exhaustion-RCA]])
3. File too large for slow network → reduce bitrate or file size

After fixing: republish and monitor for sync.

**→ YES — file is on device but not playing:**
Go to **[A7]**

---

### A7 — Is this a ZIP/HTML file whose filename matches the network folder name? (Legacy bug)

> Only applies to CMS versions prior to v1.0.35.
> If the ZIP filename exactly matches the Network folder name in CMS, the extraction path fails.

**→ YES:**
1. Rename the ZIP file (e.g., add `_v1` suffix)
2. Re-upload
3. Reschedule and republish

✅ **RESOLVED** if content plays after rename.

**→ NO:**
Go to **[A8]**

> RCA reference: [[Black-Screen-RCA]] — Root Cause #9

---

### A8 — Is this a Windows device? Check GPU drivers and software conflicts.

**→ YES, Windows device:**
1. Check GPU driver version — update if outdated (NVIDIA/AMD/Intel)
2. Disable any overlay software: NVIDIA ShadowPlay, Discord overlay, antivirus screen hooks
3. Temporarily disable antivirus and test
4. Restart LMX app

✅ **RESOLVED** if content plays after driver update or conflict removal.

**→ NO, or steps above did not resolve:**

**Final attempt before escalation:**
1. Force-stop the LMX app
2. On Android: Clear Cache only (NOT storage)
3. Restart the device fully
4. Republish the playlist
5. Monitor for 2 sync cycles

🔺 **ESCALATE** if still black screen after all steps above.

> RCA reference: [[Black-Screen-RCA]] — Root Causes #4, #10
> Reference: [[Black-Screen-Logo-Issue]]

---

## BRANCH B — Old Content / New Content Not Syncing

### B1 — Is the new content published in CMS?

**→ NO:**
Publish the playlist now. Wait 1–2 sync cycles.

✅ **RESOLVED** if new content appears.

**→ YES:**
Go to **[B2]**

---

### B2 — Is the device Online in CMS?

**→ NO:**
🔀 Switch to [[Playbook-Device-Offline-Investigation]]. Device must be online before content can sync.

**→ YES:**
Go to **[B3]**

---

### B3 — Is device local storage nearly full (less than 10% free)?

**→ YES:**
1. Remove old/unused content files from device
2. See [[Storage-Exhaustion-RCA]]
3. Republish after space is freed

✅ **RESOLVED** if new content syncs after storage cleared.

**→ NO:**
Go to **[B4]**

---

### B4 — How long since the playlist was published?

**→ Less than 1 sync cycle (check Network settings for interval):**
Wait. Content may not have arrived yet. Auto-sync is not instant.
See [[Auto-Sync-Explained]].

✅ **RESOLVED** if content appears within next sync cycle.

**→ More than 2 sync cycles and content still has not arrived:**
Go to **[B5]**

---

### B5 — Access the device via AnyDesk or ADB. Is the new content file present in local storage?

**→ NO — file is not downloaded:**
Download is failing. Investigate:
1. Run a speed test on the device network — is bandwidth above 5 Mbps?
2. Is the file large (>200 MB)? → Compress and re-upload
3. Is there a firewall blocking the content delivery server? → See [[Firewall-and-Network-Requirements]]

**→ YES — file is downloaded but old content still plays:**
1. The playlist manifest may not have updated
2. Force-stop and restart the LMX app
3. Republish and verify

✅ **RESOLVED** if new content plays.
🔺 **ESCALATE** if file is present but still not playing.

> RCA reference: [[Content-Sync-Failure-RCA]]
> Reference: [[Content-Not-Syncing]], [[Old-Content-Still-Playing-RCA]]

---

## BRANCH C — Wrong Content

> Wrong content playing on a screen is high priority — may involve client campaign conflict.

### C1 — Stop the wrong content immediately

1. Log into CMS → identify the playlist currently assigned to this device
2. Remove the wrong content from the playlist
3. Republish

Then identify the root cause:

### C2 — Is this device mapped to the wrong SSP inventory?

> CMS → Device → LMX Integration tab

**→ YES:**
Update the inventory mapping. See [[Pair-LMX-Inventory-to-Device]].

**→ NO:**
Go to **[C3]**

---

### C3 — Is this device assigned to the wrong Network or Location?

> CMS → device detail → check Network and Location assignment

**→ YES:**
Remap the device. See [[Device-Mapping-Issue-Remap]].

**→ NO:**
Go to **[C4]**

---

### C4 — Do multiple devices share the same Network, Location, AND Playlist?

> A campaign published to a shared location delivers to ALL devices in that location.

**→ YES — shared configuration:**
This is a configuration design issue. See [[Pull-To-Content-Guide]] — "Not Recommended Setup" section.
Separate inventories and playlists per device.

🔺 **ESCALATE** if wrong content was a client brand conflict — log as [[Wrong-Content-Display-Incident]].

---

## BRANCH D — Wrong Time / Scheduling Error

### D1 — Is the Location time zone configured correctly in CMS?

> CMS → Networks → select network → Locations → edit location → check Time Zone field.

**→ NO — wrong time zone:**
1. Edit the Location → set correct time zone
2. Republish playlist

✅ **RESOLVED** if content plays at correct time.

**→ YES — time zone is correct:**
Go to **[D2]**

---

### D2 — Is the device system clock correct?

**→ NO:**
Fix device time. See [[How-to-Set-Device-Time]].

**→ YES:**
Go to **[D3]**

---

### D3 — Is the daypart configuration correct in the schedule?

> Check: start hour, end hour, AM vs PM. Common error: 12:00 PM vs 12:00 AM confusion.

**→ NO — daypart misconfigured:**
1. Edit the schedule
2. Correct the daypart hours
3. Republish

✅ **RESOLVED** if content plays at correct time.

**→ YES — daypart looks correct:**
🔺 **ESCALATE** with full schedule configuration screenshots.

---

## Escalation Criteria

Escalate to L2 if **any** of the following are true:

| Condition | Escalate To |
|-----------|------------|
| Black screen persists after: publish check, format check, schedule check, app restart | L2 |
| Issue affects 3+ devices with no common configuration error | L2 |
| Wrong content was a client brand conflict | L2 + Account Manager |
| App crashes repeatedly after restart | L2 |
| Content is on device but will not play | L2 |

---

## Information to Collect Before Escalating

```
Device Name:
Device ID:
OS + Version:
LMX App Version:
Network / Location / Playlist Name:
What is on screen (black/logo/wrong/old content):
Device Online Status in CMS: (yes/no)
Is content published? (yes/no)
Content file name(s) and format(s):
Schedule config: start date, end date, daypart, spot value:
Steps already taken:
AnyDesk/ADB session log (attach if available):
Screenshot of playlist + schedule in CMS:
Screenshot of device status in CMS:
```

---

## Related Notes

- [[Black-Screen-Logo-Issue]]
- [[Black-Screen-RCA]]
- [[Content-Not-Syncing]]
- [[Content-Sync-Failure-RCA]]
- [[Old-Content-Still-Playing-RCA]]
- [[Content-Scheduling-Best-Practices]]
- [[Unable-to-Publish-Error]]
- [[Default-Playlist-Missing-Content]]
- [[Supported-Content-Formats-and-Limits]]
- [[Auto-Sync-Explained]]
- [[Device-Mapping-Issue-Remap]]
- [[Wrong-Content-Display-Incident]]
- [[How-to-Set-Device-Time]]
- [[Storage-Exhaustion-RCA]]
- [[Playbook-Device-Offline-Investigation]]
