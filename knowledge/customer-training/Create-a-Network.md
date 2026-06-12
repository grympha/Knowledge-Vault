---
tags: [customer-training, network, setup, cms]
category: customer-training
source: Create+a+Network.doc
---

# Create a Network

A **Network** is the primary structure used to organize screens, users, and content configurations in CMS. Creating a network is a required step before assigning devices or scheduling content.

## Purpose of a Network

- Groups devices under logical structures (e.g., "KL Office", "Retail Branches", "Tenant A")
- Applies consistent playback settings (volume, brightness, sync times)
- Manages content delivery, user roles, and reporting per network

## When to Create a New Network

### 1. Different Content Schedule
Run different playlists for different clients, regions, or timezones.
> Example: Client A → office hours only; Client B → weekend promos

### 2. Separate User Permissions
Ensure only specific teams can access certain devices or upload content.
> Example: Region A marketing team should not control Region B devices

### 3. Different Start/End Schedules or Default Configurations
Custom playback hours or settings:
- Start/end times (mall screens vs. airport screens)
- Screen orientation (portrait vs. landscape)
- Volume settings

## How to Create a Network

1. Go to: **CMS Portal → Network Tab**
2. Click **Create**
3. Fill in the fields:

| Field | Description |
|-------|-------------|
| Network Name | e.g., "KL HQ", "Singapore Retail" |
| Description | Optional — for internal reference |
| Start Time / End Time | Default content playback window |
| Tags | Keyword tags (by Client, Brand, Campaign) |
| Playlog Interval (mins) | How often device syncs playback data to platform |
| Background Download | Allow content to download while device is online |
| Status | Keep enabled unless temporarily disabling |

### Volume Setting
Default audio level for all devices in the network. Can be overridden per device.

### Brightness Setting
Default screen brightness for the network's devices. Useful for consistent visibility (indoor malls vs. outdoor kiosks).

## Related Notes

- [[Create-a-Location]]
- [[Create-a-Device]]
- [[How-to-Create-a-User]]
- [[Playlogs-General-and-Device-Level]]
