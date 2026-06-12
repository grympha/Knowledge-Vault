---
tags: [incident-library, default-playlist, publishing, content]
category: incident-library
source: Unable+to+Publish+due+to+error+Message.doc
---

# Incident — Default Playlist Missing Content

## Incident Type

Content Publishing Blocked

## Trigger

User attempts to publish a scheduled playlist but receives an error about the Default Playlist.

## Error Message

> "Before creating a schedule, please ensure that at least one image schedule is added to the default playlist."

## Impact

- All content publishing is **blocked** until resolved
- Screens may show outdated or no content if the Default Playlist is empty
- New campaigns cannot go live

## Timeline of Events

1. User uploads content to CMS Storage
2. User creates schedule in Main Playlist
3. User clicks Publish
4. CMS rejects publish — Default Playlist does not have required content
5. User is unable to push any content to screens

## Resolution Steps

1. Navigate to **Setup → Default Playlist**
2. Add at least one **image** content item with an active schedule
3. Add at least one **video** content item with an active schedule
4. Approve both items
5. Return to Main Playlist and publish

## Root Cause

See [[Publishing-Error-RCA]]

## Related Notes

- [[Unable-to-Publish-Error]]
- [[How-to-Add-Remove-Content-Default-Playlist]]
