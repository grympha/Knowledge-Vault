---
tags: [troubleshooting, publishing, error, default-playlist]
category: troubleshooting
source: Unable+to+Publish+due+to+error+Message.doc
---

# Unable to Publish — Error Message

## Error Message

> "Before creating a schedule, please ensure that at least one image schedule is added to the default playlist."

## Problem Explanation

This error appears when attempting to publish a playlist without meeting the CMS scheduling requirement.

To successfully publish, the **Default Playlist must have:**
- At least **one video** content scheduled
- At least **one image** content scheduled

## Solution Steps

1. Login to CMS Platform
2. Go to **Setup → Default Playlist**
3. Click **Create**
4. Select the video/image you want to schedule
5. Click **Create Schedule**
6. Fill in content details (duration, start/end date, daypart or spot)
7. Click **Save**
8. **Approve** the content — click **Yes**

## Tips & Best Practices

| Do | Don't |
|----|-------|
| Schedule at least one image AND one video in Default Playlist | Leave uploaded content unscheduled |
| Verify content appears on the player after publishing | Assume uploading alone is sufficient |
| Use valid formats: `.mp4`, `.jpg`, `.png` | Upload unsupported formats (e.g., PSD, AVI) |

## Example Scenario

If you're trying to schedule an ad playlist and see this error, go back and check the **Default Playlist**. Even if you previously added content, it may not be scheduled properly. The system will **block all further publishing** until the minimum requirement is met.

## Related Notes

- [[How-to-Add-Remove-Content-Default-Playlist]]
- [[Publishing-Error-RCA]]
- [[How-to-Schedule-Content]]
- [[Playlist-Creation]]
