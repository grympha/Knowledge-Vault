---
tags: [customer-training, scheduling, best-practices, sync]
category: customer-training
source: How+to+Avoid+Wrongly+Scheduling+Content+in+LMX.doc
---

# Content Scheduling Best Practices

Avoid common scheduling mistakes that cause black screens or sync failures. These scenarios are the most frequent causes of the [[Black-Screen-Logo-Issue]].

## Scenarios to Avoid

### ❌ 1. Bulk Uploading
Avoid uploading and scheduling multiple content items at once in a single publish action. Uploading too many files at once can cause publishing failures — content may appear published but fail to reach the player.

**✅ Instead:** Upload and publish one content item at a time. Verify playback before adding the next.

### ❌ 2. Uploading Without Publishing
Do not upload content into a playlist and leave it unpublished, assuming it will sync automatically.

**✅ Instead:** Always publish immediately after uploading new content.

### ❌ 3. Scheduling Too Close to Start Time
Do not schedule content at the last minute expecting it to sync before playback.

**✅ Instead:** Schedule content **1–2 days in advance** and verify synchronisation before the scheduled start time.

To verify sync:
1. Go to **Schedule Content** tab
2. Select Network, Location, and Playlist
3. Check the Start Date and confirm Status = **Approved**

### ❌ 4. Overloading the Playlist with Unchecked Content
Do not add multiple content items without verifying resolution, file format, or errors.

**✅ Instead:** Check all content before scheduling:
- **Resolution** — must match screen resolution
- **File Size** — keep below 50 MB
- **Format** — `.mp4`, `.jpeg`/`.jpg`

*How to check:* Right-click the file → Properties → Details

### ❌ 5. Relying Entirely on Auto-Sync

#### What Auto-Sync Does
- Checks for new content/schedule updates
- Downloads and caches the latest content files
- Applies updated schedules
- Reports playback status back to CMS at regular intervals

#### What Auto-Sync Does NOT Handle
| Gap | Detail |
|-----|--------|
| Manual content verification | Won't detect incorrect formats or resolution mismatches |
| Corrupted/missing files | Won't retry unless a full sync is triggered |
| Placeholder content | Will still sync placeholder if it's scheduled |
| Network interruptions | Won't resume partial downloads after network loss |
| Deleted content cleanup | Won't remove old content unless triggered |

**✅ Correct approach:** Manually check that scheduled content shows as published in the CMS.

## Phased Scheduling Summary

1. Upload one content item → publish → verify playback
2. Avoid bulk uploads/schedules
3. Check each item appears in the playlist correctly before adding more
4. Avoid scheduling during peak network hours on unstable connections
5. Manually refresh and confirm sync — don't rely on auto-sync alone

## Content Requirements Checklist

| Check | Requirement |
|-------|-------------|
| Resolution | Matches screen resolution |
| File size | Below 50 MB |
| Format | `.mp4`, `.jpg`, `.jpeg`, `.png` |
| Scheduled dates | Start date is in the future, 1–2 days ahead |
| Status | Approved |
| Published | "Last published at" timestamp updated |

## Related Notes

- [[Black-Screen-Logo-Issue]]
- [[How-to-Schedule-Content]]
- [[Unable-to-Publish-Error]]
- [[Heartbeat-Mechanism]]
