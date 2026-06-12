---
tags: [faq, auto-sync, content-sync, publish, scheduling]
category: faq
---

# Auto-Sync Explained

Explains how the LMX Content auto-sync mechanism works, what it handles, and — critically — what it does not handle.

## What Is Auto-Sync?

Auto-sync is the background process by which player devices periodically check the CMS for updated content and download any changes. It runs automatically on a schedule configured at the Network level.

The sync cycle:
1. Device sends a check-in request to the CMS
2. CMS compares the device's current playlist state with the latest published version
3. If changes exist, CMS sends the updated playlist manifest
4. Device downloads any new or changed media files
5. Updated content begins playing on the next loop

## Sync Interval

The sync interval is set per Network in Network settings (Network → Edit → Playlog/Sync Interval field).

| Interval | Use Case |
|---------|---------|
| 5–15 minutes | Time-sensitive campaigns; programmatic deployments |
| 15–30 minutes | Standard commercial deployments |
| 30–60 minutes | Low-update-frequency environments |

> A shorter interval increases network traffic but ensures faster content updates. A longer interval reduces traffic but means changes take longer to reach screens.

## What Auto-Sync Handles

| Scenario | Auto-Sync Handles It? |
|---------|:---------------------:|
| New content added to a published playlist | ✅ Yes |
| Content removed from a published playlist | ✅ Yes |
| Schedule time changes (if republished) | ✅ Yes |
| Device reconnects after being offline | ✅ Yes — syncs on reconnect |
| Playlog data upload from device | ✅ Yes |

## What Auto-Sync Does NOT Handle

This is the most important section. Auto-sync **cannot** resolve the following:

| Scenario | Auto-Sync Handles It? | Why Not |
|---------|:---------------------:|---------|
| Content not published in CMS | ❌ No | Sync only pushes published playlists |
| Incorrect or unsupported file format | ❌ No | File is downloaded but cannot play |
| Corrupted files from interrupted download | ❌ No | File exists on device but is unplayable |
| Scheduling configuration errors (wrong date, daypart) | ❌ No | Sync delivers the schedule as configured |
| Device has no internet | ❌ No | Sync requires connectivity |
| Device storage full | ❌ No | Sync fails when no space available to write |
| Placeholder content issues | ❌ No | Placeholder slots are not filled automatically |

> **The most common misunderstanding:** Operators assume that uploading content to CMS and waiting will eventually make it appear on screens. This is only true if the content has been **published** in the playlist. Unpublished content is never synced regardless of how long you wait.

## Manual Sync

To force an immediate sync without waiting for the next interval:

1. Log into CMS
2. Navigate to the affected playlist
3. Click **Republish** to push the latest state to all devices
4. Alternatively, trigger a sync from the Device Manager for a specific device

## Sync and the Heartbeat

The sync process is separate from the heartbeat. The heartbeat is a 10-second ping confirming the device is alive — see [[Heartbeat-Mechanism]]. The sync is a content check that occurs at the configured interval. A device can be alive (heartbeat OK) but not yet synced (next sync cycle pending).

## Best Practices

- Always click **Publish** after making playlist changes — do not rely on auto-sync to detect unpublished changes
- Publish content at least **1–2 sync cycles before go-live** to guarantee delivery (e.g., 30 minutes before if interval is 15 minutes)
- For campaign launches, use the pre-go-live checklist in [[Content-Scheduling-Best-Practices]]
- Reduce sync interval to 5–10 minutes for programmatic or time-critical deployments
- Monitor device sync status on the CMS dashboard after publishing

## Related Notes

- [[Heartbeat-Mechanism]]
- [[Content-Not-Syncing]]
- [[Content-Sync-Failure-RCA]]
- [[Content-Scheduling-Best-Practices]]
- [[Content-Deployment-Delay-Incident]]
- [[How-to-Schedule-Content]]
