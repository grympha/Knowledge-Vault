---
tags: [customer-training, dashboard, cms]
category: customer-training
source: Dashboard.doc
---

# Dashboard Overview

The Dashboard is the default landing page when logging into the CMS platform. It provides a high-level summary of your entire digital signage ecosystem.

## Key Sections

### Device Status Overview

Located at the top-left — quick summary of device connectivity:

| Indicator | Meaning | Action |
|-----------|---------|--------|
| **Green (Online)** | Devices connected and functioning | Click to see filtered list |
| **Red (Offline)** | Devices unreachable or not reporting | Investigate immediately |
| **Teal (Unpaired)** | Devices not yet linked to a network | Usually after fresh install/factory reset |

### Device Table List

Searchable table showing all devices by name and current status. Features:
- Filter by network or keyword
- Status icons: green = online, red = offline, orange = unpaired/warning
- Pagination controls for large inventories

### Online Network Visualization (Blue Circle)

Visual graph showing how many devices are online per network group. Useful for:
- Spotting active vs. inactive networks
- Tracking regional or client-based uptime

### Storage Usage Panel (Top Right)

Bar showing current CMS storage usage (e.g., 4.22 GB / 5 GB). Helps monitor:
- Media storage capacity
- Upload planning
- Cleanup needs

### Notifications Panel

Access alerts via the red badge icon (top nav):
- **Pending Content** — awaiting approval or review
- **Placeholder Content** — fallback content needing replacement
- **Instant Events** — Quick Play-triggered real-time messages

### Release Information Widget

- Release Notes
- Player Build Version
- CMS Platform Version
- More Button → full changelog

## Best Practices

- Review the dashboard daily to detect issues early
- Investigate any offline or unpaired devices via [[Create-a-Device]]
- Monitor storage usage to plan future uploads
- Resolve pending or placeholder content to avoid screen blackouts
- Track software version updates for compatibility

## Related Notes

- [[Create-a-Device]]
- [[Playlogs-General-and-Device-Level]]
- [[Storage-Overview]]
- [[How-to-Delete-Inactive-Devices]]
