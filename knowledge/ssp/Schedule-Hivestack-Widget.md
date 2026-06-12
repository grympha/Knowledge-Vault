---
tags: [ssp, hivestack, programmatic, widget]
category: ssp
source: How+To+Schedule+Hivestack+Widget.doc
---

# Schedule Hivestack Widget

## Overview

The **Hivestack SSP Widget** enables programmatic ad serving through Hivestack's supply-side platform.

## Steps

1. Login to CMS — `https://cms.movingwalls.com`
2. Go to **Storage Page** or the **"Create"** section in Scheduled Content
3. Go to the **Widget Tab** (top right corner)
4. Select **"Hivestack SSP"** widget → click **"Create Schedule"**

## Configuration

| Field | Description |
|-------|-------------|
| **Environment** | Select the ad serving environment |
| **Duration of Ad Slot** | Duration in seconds for each ad slot |
| **Filler Content** | Fallback content if ad serving fails |
| **API Key (Org ID)** | API Key provided by the Hivestack team |
| **Screen ID** | Ad unit ID onboarded with Hivestack |

> **Tip:** Check "Use device ID as Screen ID" if Hivestack uses the CMS device ID.

5. Click **Save** to publish to the relevant playlists

## Filler Content

Always configure filler content — it plays when:
- No internet connection
- No ad server response
- Wrong configuration

## Related Notes

- [[Schedule-Place-Exchange-Widget]]
- [[Schedule-URL-and-VAST]]
- [[Device-Platform-Technical-Requirements]]
- [[Storage-Overview]]
