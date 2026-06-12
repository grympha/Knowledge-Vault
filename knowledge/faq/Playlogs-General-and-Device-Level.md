---
tags: [faq, playlogs, reporting, analytics]
category: faq
source: Playlogs+(General+&+Device+Level).doc
---

# Playlogs — General & Device Level

## Overview

The **Playlog** feature records all media playback activity from registered devices. Critical for verifying ad delivery, audits, and troubleshooting playback issues.

## Types of Playlogs

| Type | Scope | Limitation |
|------|-------|------------|
| **General Playlog** | All devices | Up to 30 days of data (including current date) |
| **Device Playlog** | One specific device | No day limit, but only up to day **before** current date |

## How to Access: General Playlog

1. Navigate to: **Playlog Tab**
2. Click **Get New Log**
3. Fill in the filter screen:

| Field | Details |
|-------|---------|
| Date Range | Select from/to dates (required) |
| Device Filter | All or specific device(s) |
| Content Filter | All or specific content (optional) |
| Customize Headers | Select which columns to include |
| File Type | CSV or PDF |

4. Click **Get Log** → download report instantly

## How to Access: Device-Level Playlog

1. Navigate to: **Devices Manager Tab**
2. Select the specific device
3. Find **Playlog** under the Action section
4. Choose date range and filters
5. Click **Get Log**

## Playlog Report Fields

| Field | Description |
|-------|-------------|
| Device Name | The screen/player where content played |
| Playlist Name | Associated playlist |
| Content Name | Media file name (e.g., Promo_June.mp4) |
| Play Start / End | Timestamps of content playback |
| Duration Played | How long content was on screen |
| Brand / Schedule Type | Optional tags for filtering |

## Feature Comparison

| Feature | General Playlog | Device-Level Playlog |
|---------|:--------------:|:-------------------:|
| Scope | All devices | One device |
| Date limit | 30 days max | No limit (up to yesterday) |
| Filters | Date, Device(s), Content | Date |
| Export | CSV, PDF | CSV, PDF |
| Use case | Campaign reporting, client summary | Device diagnostics, screen history |

## Data Sync Logic

- Devices send playlog data at intervals set by **Playlog Interval** (configured under Network)
- If offline, logs are stored locally and synced when device reconnects

## Best Practices

- Use General Playlog for weekly/monthly client reports
- Use Device Playlog to troubleshoot missing or failed playback
- Archive exported logs for audits

## Related Notes

- [[Create-a-Network]]
- [[Create-a-Device]]
- [[Dashboard-Overview]]
