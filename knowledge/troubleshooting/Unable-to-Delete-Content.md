---
tags: [troubleshooting, storage, delete, content-bug]
category: troubleshooting
source: Unable+to+Delete+Content.doc
---

# Unable to Delete Content

In some cases, customers are unable to delete content from the CMS storage or schedule.

## Known Case: Missing Order ID Bug

**Ticket ID:** #11238
**Subject:** Citi Mobile Media — Old content playing

### Issue Description

- `FCMB_MMA2.jpg` creative was not removed properly from CMS
- Customer tried to republish, delete from storage, and restart the media player — all failed
- While this creative was active, other scheduled content did not display as expected

### Root Cause

The **Order ID was missing** in the `FCMB_MMA2.jpg` content during the scheduling process. This caused it to not appear on the frontend correctly.

> This issue only affects schedules created **before September 2024** — it was caused by a bug in the LMX/CMS platform.

### Steps to Fix

Manually remove the affected content from the **History tab** in the CMS platform.

---

## General Reasons Content Cannot Be Deleted

- Content is currently **linked to an active campaign** or schedule
- Content is **in use** in a published playlist
- The CMS system has a data inconsistency (e.g., missing Order ID as above)

## Best Practice

Before attempting to delete:
1. Unschedule the content from all playlists
2. Ensure no active campaigns reference the file
3. Check the **History tab** for orphaned schedule entries

## Related Notes

- [[How-to-Delete-Content-in-Storage]]
- [[Storage-Overview]]
- [[Playlist-Management]]
