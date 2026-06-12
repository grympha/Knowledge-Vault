---
tags: [rca, storage, disk-full, content-management, root-cause]
category: rca
---

# RCA — Storage Exhaustion (Device or Tenant)

This document identifies root causes behind storage limits being reached at either the device level (local disk) or the tenant level (CMS cloud storage). Both scenarios block content delivery in different ways.

## Scope

| Level | Effect When Full |
|-------|-----------------|
| **Device local storage** | Cannot download new content; player serves cached or default content |
| **Tenant CMS storage** | Cannot upload new files; new campaigns cannot be created or deployed |

---

## Root Causes — Device Local Storage

### 1. Campaign Files Not Removed After Campaign Ends
- **Cause:** CMS playlist updated to remove a campaign, but old files remain on-device storage (not garbage collected)
- **Effect:** Disk fills up gradually across campaigns; new content download eventually fails
- **Example:** 6 months of promotional videos accumulate on a 32 GB Android device; no headroom for new campaign

### 2. Large Unoptimised Video Files
- **Cause:** Video files uploaded without compression; raw or near-raw footage used in playlists
- **Effect:** Individual files consume disproportionate storage; few campaigns fill the device
- **Example:** 1 GB 1080p video encoded at maximum bitrate; 20 such files = 20 GB consumed on a 32 GB device

### 3. HTML / ZIP Files with Embedded Assets
- **Cause:** HTML creatives packaged as ZIP files with large embedded fonts, images, or video assets
- **Effect:** ZIP expands to a much larger footprint than the source file size suggests
- **Example:** 50 MB ZIP expands to 400 MB after extraction on device

### 4. Duplicate File Uploads
- **Cause:** Same content uploaded multiple times under different filenames across campaigns
- **Effect:** Storage consumed by redundant identical files
- **Example:** Logo.mp4 uploaded 12 times across 12 campaigns; 12× disk footprint for 1 unique file

### 5. Playlog / Local Log Accumulation
- **Cause:** LMX app stores local playlog data on-device before syncing; log files not cleared after sync
- **Effect:** Log directory grows unbounded on long-running devices
- **Example:** Device offline for 30 days accumulates 30 days of local playlog entries that are never flushed

### 6. Device Below Minimum Storage Spec
- **Cause:** Device provisioned with less than the recommended 32 GB storage
- **Effect:** Storage exhaustion occurs faster; less content fits per device
- **Reference:** [[MW-Content-System-Requirements]]

---

## Root Causes — Tenant CMS Storage

### 7. Old Campaign Files Not Deleted After Campaign Ends
- **Cause:** No content lifecycle process; files remain in storage indefinitely after campaigns close
- **Effect:** Tenant storage quota fills up; new uploads blocked
- **Fix:** Periodic cleanup using [[How-to-Delete-Content-in-Storage]]

### 8. No Folder Structure or Organisation
- **Cause:** All files uploaded to root storage without categorisation; duplicates not visible
- **Effect:** Operators cannot identify redundant or obsolete files; cleanup is impractical
- **Prevention:** Organise by campaign, client, and date — see [[Storage-Overview]]

### 9. Test Files Never Removed
- **Cause:** Files uploaded during testing, onboarding, or training are never cleaned up
- **Effect:** Test content consumes production storage quota
- **Example:** 20 operator accounts each uploaded 10 test files during training; 200 files never deleted

---

## Prevention

- Establish a content lifecycle policy: archive or delete campaign files within 30 days of campaign end
- Enforce video encoding standards before upload (recommended: H.264, 1080p, ≤15 Mbps bitrate)
- Use [[Common Storage]] for reusable assets (logos, intro clips) to avoid uploading duplicates per campaign
- Monitor device storage via CMS device manager; alert when below 20% free space
- Recommend minimum 64 GB device storage for programmatic or high-volume deployments
- Run quarterly storage audits using [[How-to-Delete-Content-in-Storage]]

## Related Notes

- [[Storage-Overview]]
- [[How-to-Delete-Content-in-Storage]]
- [[Content-Sync-Failure-RCA]]
- [[MW-Content-System-Requirements]]
- [[Recommended-Android-Devices]]
- [[Unable-to-Delete-Content]]
