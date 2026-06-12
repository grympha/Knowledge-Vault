---
tags: [faq, proof-of-play, playlogs, reporting, analytics, audit]
category: faq
---

# Proof of Play Explained

Explains how LMX Content records playback activity, how to generate proof-of-play reports, and how to use them for client verification, audits, and campaign dispute resolution.

## What Is Proof of Play?

Proof of Play (PoP) is a record that confirms a specific piece of content was displayed on a specific screen at a specific date and time. In digital out-of-home (DOOH), PoP serves as the primary evidence of campaign delivery.

LMX Content generates proof of play through its **Playlog** system — an automatic log of every content play event recorded by the player and synced to the CMS.

## What the Playlog Records

Every playlog entry captures:

| Field | Description |
|-------|-------------|
| **Device Name** | Which screen played the content |
| **Playlist Name** | The playlist the content was in |
| **Content Name** | Exact file or creative name |
| **Play Start Time** | Timestamp when playback began |
| **Play End Time** | Timestamp when playback ended |
| **Duration Played** | Actual seconds of playback |
| **Network / Location** | Where the device is deployed |
| **Schedule Type / Brand** | Optional campaign tagging |

## How Playlog Data Is Generated

1. The LMX player app records each content play event locally on the device
2. At each sync interval (configured per Network), local playlog data is uploaded to the CMS
3. If the device is offline, local logs are stored and uploaded when connectivity is restored
4. Playlog data is then available for download from the CMS

> **Limitation:** Local logs are stored on-device. If a device is factory-reset or storage is cleared, local unsynced logs are permanently lost. For inactive or retired devices, download playlogs before decommissioning — see [[How-to-Download-Playlogs-Inactive-Devices]].

## Generating a Proof of Play Report

### General Playlog (Multiple Devices)

1. Navigate to: **Playlog Tab**
2. Click **Get New Log**
3. Set date range (maximum 30 days per export)
4. Optionally filter by device or content
5. Export as **CSV** (for data analysis) or **PDF** (for client delivery)
6. See [[Playlogs-General-and-Device-Level]] for full steps

### Device-Level Playlog (Single Device)

1. Navigate to: **Devices Manager Tab**
2. Select the device
3. Click Playlog under the Actions section
4. Set date range (no 30-day limit; up to day before current date)
5. Export as CSV or PDF
6. See [[How-to-Generate-Device-Playlog]] for full steps

## Report Templates

| Template | Best For |
|---------|---------|
| **Aggregate Report** | Total plays and total duration per device; high-level campaign summary |
| **Daily Breakdown Report** | Day-by-day play counts; shows daily delivery patterns |

See [[Playlog-Template-Options]] for details on each template.

## Using Proof of Play for Client Reporting

**Monthly campaign summary:** Use General Playlog with a 30-day range → export PDF → send to client.

**Campaign-specific PoP:** Filter by content name → shows exact plays for that creative only.

**Device-specific audit:** Use Device Playlog for one screen → confirms that screen specifically delivered the campaign.

**Billing dispute:** Device Playlog provides the most granular evidence; includes exact timestamps for each play event.

## Data Retention and Limitations

| Limitation | Detail |
|-----------|--------|
| General Playlog date range | Maximum 30 days per export |
| Device Playlog | No day limit; up to previous day |
| Deleted devices | Playlog history is permanently lost when a device is deleted — see [[Impact-of-Deleting-Devices]] |
| Offline devices | Logs stored locally; sync upon reconnect; lost if device is reset before reconnecting |
| Playlog sync delay | Logs upload at the Network sync interval; real-time PoP is not available |

## Proof of Play vs Programmatic Impression Tracking

For programmatic campaigns (VAST, Place Exchange, Hivestack), impression tracking is handled separately by the SSP, not by the LMX Playlog. The LMX Playlog records that a VAST widget played, but the creative-level impression data (clicks, viewability, third-party verification) comes from the SSP or VAST tracking URLs.

For a full programmatic campaign audit, collect both:
1. LMX Playlog (confirms the widget slot was active)
2. SSP impression report (confirms creative delivery and third-party metrics)

## Related Notes

- [[Playlogs-General-and-Device-Level]]
- [[How-to-Generate-Device-Playlog]]
- [[How-to-Download-Playlogs-Inactive-Devices]]
- [[Playlog-Template-Options]]
- [[Impact-of-Deleting-Devices]]
- [[Programmatic-Service-Outage-Incident]]
