---
tags: [faq, device-management, data-loss, playlogs]
category: faq
source: Impact+of+Deleting+Devices.doc
---

# Impact of Deleting Devices

Deleting a device from CMS is a **permanent action** that affects both dashboard visibility and historical records.

## Key Impacts

### 1. Permanent Removal
- Device is permanently deleted from CMS
- No longer appears in Device Manager or Dashboard

### 2. Loss of Historical Data
All playlogs and playback metrics tied to the device are permanently lost, including:
- Content delivery records
- Ad playback evidence for audits
- Reporting data for clients or internal analysis

### 3. Analytics Impact
Any campaign reporting or insight dashboards referencing the deleted device will no longer retrieve its data. This can affect:
- ROI tracking
- Campaign performance history
- Compliance documentation

## Safer Alternatives

| Option | Description | When to Use |
|--------|-------------|-------------|
| **Mark as Archived** | Retain device in system without affecting campaign planning | Temporarily offline or under maintenance |
| **Deactivate** | Prevents new content delivery while preserving historical data | Can be reactivated anytime |

## Decision Guide

| Scenario | Action |
|----------|--------|
| Device is permanently decommissioned | ✅ Safe to Delete |
| Device was wrongly created | ✅ Safe to Delete |
| Unsure of future use | ❌ Use Archive or Deactivate |
| Need to retain playlog history | ❌ Do Not Delete |

## Who Should Perform Deletions

Only **Administrators** or users with Device Management permissions, after review with:
- Campaign Managers
- Operations Team
- Compliance or Audit stakeholders (if applicable)

## Related Notes

- [[How-to-Delete-Inactive-Devices]]
- [[Playlogs-General-and-Device-Level]]
- [[Create-a-Device]]
