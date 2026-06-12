---
tags: [rca, publishing, default-playlist, root-cause]
category: rca
source: Unable+to+Publish+due+to+error+Message.doc
---

# RCA — Unable to Publish Error

## Incident Summary

Users encounter a publish-blocking error when attempting to publish content schedules.

**Error:** "Before creating a schedule, please ensure that at least one image schedule is added to the default playlist."

## Root Cause

The CMS enforces a **minimum Default Playlist requirement** before allowing any content to be published:
- At least **1 video** must be scheduled in the Default Playlist
- At least **1 image** must be scheduled in the Default Playlist

Publishing is blocked system-wide until this requirement is met.

## Why This Happens

1. User uploads content to storage but **does not schedule it** to the Default Playlist
2. User attempts to publish a Main Playlist
3. CMS validation check fails — Default Playlist does not meet minimum content requirements
4. System blocks publish action

## Resolution

Add at least one image AND one video to the Default Playlist and approve them. See [[Unable-to-Publish-Error]] for step-by-step instructions.

## Prevention

- Always set up the Default Playlist with at least one image and one video **before** scheduling main content
- Brief new users (Content Creators, Content Approvers) on this requirement
- Include Default Playlist check in onboarding

## Related Notes

- [[Unable-to-Publish-Error]]
- [[How-to-Add-Remove-Content-Default-Playlist]]
- [[Playlist-Creation]]
