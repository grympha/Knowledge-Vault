---
tags: [troubleshooting, max-dsp, programmatic, resolution, vast, pull-to-content]
category: troubleshooting
source: Pull+to+Content+Resolution+Fix+for+Programmatic+Campaigns.doc
---

# Programmatic Resolution Mismatch — Pull to Content Fix

## Overview

When using **Pull to Content** for programmatic campaigns in LMX, mismatched resolutions between the CMS player and SSP inventory cause playback issues.

## Symptoms

- Black screens
- Incorrect scaling / content not full screen
- Partial playback or blank intervals
- Programmatic creatives not rendering full screen
- VAST playback issues
- Filler content triggering unexpectedly

## Root Cause

Programmatic delivery relies on the **SSP inventory resolution** matching the **CMS player resolution** exactly. If they differ, the player may:
- Render content outside visible bounds
- Fail to scale correctly
- Trigger fallback or blank segments

## Resolution Alignment Requirement

> **SSP Inventory resolution MUST match CMS player resolution exactly.**

| Configuration | Resolution | Status |
|---------------|-----------|--------|
| CMS Player | 786 × 325 | — |
| SSP Inventory | 786 × 325 | ✅ Correct |
| SSP Inventory | 1920 × 1080 | ❌ Incorrect |

## Special Case: LED Screens with Sending Cards

Some screens use a **sending card / LED controller** between the player and display. The physical LED panel resolution differs from the player output resolution.

> Media Owners often share the **LED panel resolution** instead of the **player output resolution** — these are different.

| Component | Resolution |
|-----------|-----------|
| LED Panel | 1536 × 640 |
| Player Output (via sending card) | 768 × 320 ✅ |
| Correct SSP Inventory Resolution | 768 × 320 |

## How to Verify Correct Resolution

### Step 1 — Check CMS Player Resolution

Verify from:
- Windows display settings
- Android player display output
- LMX player configuration

### Step 2 — Confirm Actual Output Resolution

**Do NOT rely on:**
- LED panel specs
- Media Owner documentation

**Instead verify via:**
- Player display settings
- Screenshot from device
- Remote access (AnyDesk / TeamViewer)
- CMS device profile

### Step 3 — Update SSP Inventory Resolution

1. Navigate to **Inventory settings** in LMX SSP
2. Edit the resolution
3. Match exactly to the CMS player output resolution
4. Save & republish

## Related Notes

- [[Schedule-URL-and-VAST]]
- [[Schedule-Place-Exchange-Widget]]
- [[Schedule-Hivestack-Widget]]
- [[Device-Platform-Technical-Requirements]]
- [[AnyDesk-Remote-Access]]
