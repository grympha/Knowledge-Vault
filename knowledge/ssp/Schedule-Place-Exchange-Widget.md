---
tags: [ssp, place-exchange, programmatic, widget]
category: ssp
source: How+to+Schedule+Place+Exchange+Widgets.doc
---

# Schedule Place Exchange Widget

## Overview

The **Place Exchange SSP Widget** enables programmatic ad serving through Place Exchange's supply-side platform. Content is served dynamically to the screen based on ad auction results.

## Steps

1. Login to CMS — `https://cms.movingwalls.com`
2. Go to **Storage Page** or the **"Create"** section in Scheduled Content
3. Go to the **Widget Tab** (top right corner)
4. Select **"Place Exchange SSP"** widget → click **"Create Schedule"**

## Configuration

| Field | Description |
|-------|-------------|
| **Environment** | Select the ad serving environment (Live / Custom) |
| **Duration of Ad Slot** | Duration in seconds for each ad slot |
| **Filler Content** | Fallback content if ad serving fails (no internet, no response, wrong config) |
| **Org ID** | Organization ID provided by the Place Exchange team |
| **Player Macro ID** | Ad unit ID onboarded with Place Exchange |

> **Tip:** You can check "Use device as player macro ID" if Place Exchange uses the CMS device ID.

5. Click **Save** to publish to the relevant playlists

## Filler Content

Always configure filler content — it plays when:
- No internet connection
- No ad server response
- Wrong configuration

## Related Notes

- [[Schedule-Hivestack-Widget]]
- [[Schedule-URL-and-VAST]]
- [[Device-Platform-Technical-Requirements]]
- [[Storage-Overview]]
