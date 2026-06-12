---
tags: [faq, playlist, metrics, analytics]
category: faq
source: Playlist+Metrics+for+Scheduled+Content+in+LMX+Content.doc
---

# Playlist Metrics for Scheduled Content

These indicators are shown at the top of the **Scheduled Content** section and help monitor how much content has been scheduled, how much playback time remains, and how the screen is utilized.

## Where to Set Allocated Seconds

When creating/editing a playlist, the **Allocated Duration** is set in the **Duration (Seconds)** field.

> These indicators are **for monitoring only** — they do not block content from playing even if the loop exceeds the allocated value.

## Metric Labels Explained

| Label | Meaning | Example |
|-------|---------|---------|
| **Network Start–End Time** | Operational window when content is allowed to play | 05:00–23:59 (19 hrs/day) |
| **Allocated (secs)** | Maximum allowed content duration per loop, set in playlist config | 1000 secs = 16 min 40 sec |
| **Utilized (secs)** | Total duration of currently active scheduled contents | 59 secs |
| **Current Loop (secs)** | Actual duration of full loop based on active contents | 59 secs |
| **Loops per Day** | Complete loops in one day based on operating hours and loop duration | 1158 loops/day |
| **Available (secs)** | Remaining time in loop for adding new content | 941 secs |
| **Occupied for Day (%)** | Percent of allocated loop time currently used | 5.9% |
| **Vacant for Day (%)** | Percent of loop time still free for scheduling | 94.1% |
| **Placeholder** | Empty slots reserved but not yet filled | 0 |

## Important Notes

- Even when **Utilized > Allocated**, all approved content will still play — this is a visibility tool only
- Use these metrics to track loop health and screen capacity
- Especially useful when managing campaigns with time-based rules or commercial agreements

## Related Notes

- [[Playlist-Creation]]
- [[Playlist-Management]]
- [[How-to-Schedule-Content]]
