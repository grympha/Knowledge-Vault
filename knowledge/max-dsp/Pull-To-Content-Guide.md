---
tags: [max-dsp, ssp, pull-to-content, programmatic, inventory, campaign-delivery]
category: max-dsp
source: LMX+Content+–+Pull+To+Content.doc
---

# Pull To Content — Guide

Pull To Content automatically delivers approved SSP campaign creatives into the assigned LMX Content playlist without manual scheduling by the operator.

## How It Works

```
SSP Inventory → Inventory Mapping → Campaign Booking → Pull To Content → LMX Playlist → Device Playback
```

1. Inventory is created and configured in SSP
2. Inventory is mapped to an LMX Content device
3. A campaign is booked against the inventory
4. Campaign creatives are automatically pushed into the assigned playlist
5. LMX Content downloads and plays the content on the mapped device

## Prerequisites

- Device is paired and online in LMX Content
- Inventory has been created in SSP
- Inventory is mapped to the correct device
- Playlist is assigned to the device location
- Pull To Content feature is enabled for the tenant

## Inventory Mapping Process

### Step 1 — Create Device

Create the device in LMX Content with the correct Network, Location, and Playlist assignment.

### Step 2 — Create Inventory

Create the corresponding inventory in SSP (e.g., "Pavilion KL Digital Screen").

### Step 3 — Map Inventory

Map the SSP inventory to the LMX Content device in the inventory mapping settings.

| Inventory | Device |
|-----------|--------|
| Pavilion KL Digital Screen | MW Screen 001 |
| Mid Valley Digital Screen | MW Screen 002 |

### Step 4 — Verify Mapping

Confirm:
- Inventory is active
- Device is online
- Playlist is assigned
- Mapping is completed successfully

## Recommended Setup — One Device = One Inventory

Each device should have its own unique inventory mapping:

| Device | Network | Location | Playlist |
|--------|---------|----------|---------|
| MW Screen 001 | Pavilion KL | Moving Walls Malaysia | MW Malaysia |
| MW Screen 002 | Mid Valley Megamall | Moving Walls Malaysia | MW Malaysia |

**Benefits:**
- Individual inventory control
- Accurate campaign targeting
- Better reporting
- Easier troubleshooting
- Supports inventory-level programmatic sales

## What NOT to Do — Shared Network/Location/Playlist

If multiple devices share the same network, location, and playlist, a campaign delivered to the location may play across **all** devices — reducing inventory-level control and causing unintended content delivery.

## Verification Checklist (Before Go-Live)

- [ ] Device paired successfully
- [ ] Device online
- [ ] Playlist assigned
- [ ] Inventory created
- [ ] Inventory mapped
- [ ] Pull To Content enabled
- [ ] Test campaign created
- [ ] Content downloaded
- [ ] Playback verified

## Troubleshooting

| Symptom | What to Verify |
|---------|---------------|
| Campaign not playing | Inventory mapping, device online status, playlist assignment, campaign approval status, content sync status |
| Content not appearing | Correct inventory selected, inventory-device mapping, SSP campaign status, playlist synchronization |
| Wrong device playing content | Shared network/location configuration, inventory mapping, playlist assignment — use separate per-device mappings |

## Best Practices

- Use one inventory per screen whenever possible
- Keep device and inventory naming consistent
- Verify mappings before campaign launch
- Run a test campaign before production deployment
- Monitor device online status regularly
- Avoid shared inventory mappings for independent screens

## Related Notes

- [[Pair-LMX-Inventory-to-Device]]
- [[Schedule-Place-Exchange-Widget]]
- [[Schedule-Hivestack-Widget]]
- [[Schedule-URL-and-VAST]]
- [[Programmatic-Resolution-Mismatch]]
- [[Device-Platform-Technical-Requirements]]
