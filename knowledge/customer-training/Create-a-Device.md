---
tags: [customer-training, device, setup, cms]
category: customer-training
source: Create+a+Device.doc
---

# Create a Device

A **Device** in MW Content refers to the physical screen or player (Android box, Smart TV, media player) that displays scheduled content. The device must be registered, linked to a location, and verified before content can play.

## Purpose of Device Registration

- Link screens to locations and networks
- Enable centralized content scheduling and remote monitoring
- Track via playlogs, online status, and screenshot capture
- Support device reboot and health checks

## How to Add a Device

1. Navigate to: **Device Manager → Add Device**
2. Fill in details:

| Field | Required | Description |
|-------|----------|-------------|
| Device Name | ✓ | Unique name (e.g., KL_Lobby_Screen01) |
| Location | ✓ | Assign to a registered location |
| Network | ✓ | Auto-selected via location |
| Start Time / End Time | ✓ | Playback hours |
| Screen Type | ✓ | e.g., Full HD, 4K |
| Status | ✓ | Keep enabled to activate |
| Verification Code | ✓ | Used to pair device with CMS |

3. Click **Save**

## Device Verification Process

1. Save the device → **Verification Code** is generated
2. Open the MW Player App on the physical device
3. Enter the verification code to complete registration
4. Device begins syncing content once verified

> Verification codes are **one-time use only**.

## Device Status Colors

| Indicator | Meaning |
|-----------|---------|
| Green | Online |
| Red | Offline |
| Grey | Unpaired |

## Additional Device Attributes

| Attribute | Description |
|-----------|-------------|
| IP Address | Captured automatically when device is online |
| Connection Type | WiFi / Ethernet |
| Online/Offline Status | Real-time in Device Manager |
| Screenshot Capture | Live preview of what is currently displayed |
| Remote Reboot | Restart the player remotely from CMS |

## Device Management Actions

- **Edit** — Modify location, screen type, schedule window
- **Deactivate** — Disables screen content and CMS control
- **Delete** — Only allowed after deactivation (see [[Impact-of-Deleting-Devices]])
- **Restart** — Remote reboot from CMS

## Naming Convention

Use: `Region_Location_Screen#` (e.g., `MY_KL_Lobby_01`)

## Related Notes

- [[Create-a-Network]]
- [[Create-a-Location]]
- [[How-to-Delete-Inactive-Devices]]
- [[Impact-of-Deleting-Devices]]
- [[Installation-Guide-Android-Windows]]
- [[Dashboard-Overview]]
