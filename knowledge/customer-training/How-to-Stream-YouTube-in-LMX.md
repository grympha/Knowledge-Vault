---
tags: [customer-training, youtube, streaming, url-widget]
category: customer-training
source: Guide+-+How+to+stream+youtube+link+in+LMX+Content.doc
---

# How to Stream a YouTube Link in LMX Content

> LMX Content currently supports **live streaming from YouTube only**. Other platforms (Facebook, Instagram, TikTok, etc.) are not supported.

## Step 1 — Copy the Original YouTube Link

Example: `https://www.youtube.com/watch?v=91RYS-QHtz4`

## Step 2 — Identify the Video ID

The Video ID is the value after `?v=` in the URL:
- URL: `www.youtube.com/watch?v=91RYS-QHtz4`
- Video ID: `91RYS-QHtz4`

## Step 3 — Build the Embed URL

Start with the embed base:
```
https://www.youtube.com/embed/VIDEO_ID
```

Replace `VIDEO_ID`:
```
https://www.youtube.com/embed/91RYS-QHtz4
```

## Step 4 — Add Autoplay Parameters

```
?autoplay=1&mute=1&rel=0&showinfo=0
```

| Parameter | Effect |
|-----------|--------|
| `autoplay=1` | Video starts automatically |
| `mute=1` | Video starts muted (required for autoplay) |
| `rel=0` | No related videos shown after playback |
| `showinfo=0` | Hide video title/uploader info |

**Final URL:**
```
https://www.youtube.com/embed/91RYS-QHtz4?autoplay=1&mute=1&rel=0&showinfo=0
```

## Step 5 — Schedule the URL in LMX Content

1. Go to **Schedule Content** on the dashboard
2. Select **Network** and **Location**
3. Click **Create** → select **Widget** → select **URL**
4. Fill in the URL Name
5. Paste the final embed URL in the URL box
6. Set the **duration** in seconds (if unsure of stream length, use `99999`)
7. Save → approve for content
8. Click **Publish**

> **Important:** Remove the link from the schedule once the live stream has ended.

## Bandwidth Warning

Scheduling a URL in LMX Content streams content **every time it plays**. This continuously consumes internet bandwidth. Ensure the location has sufficient data capacity to avoid playback interruptions.

## Related Notes

- [[Schedule-URL-and-VAST]]
- [[How-to-Schedule-Content]]
- [[Storage-Overview]]
