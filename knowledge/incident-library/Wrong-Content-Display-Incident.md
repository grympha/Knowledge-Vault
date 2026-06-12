---
tags: [incident-library, wrong-content, inventory-mapping, device-mapping]
category: incident-library
---

# Incident — Wrong Content Displayed on Screen

**Severity:** High
**Impact:** Incorrect creative, campaign, or content is playing on a screen instead of the intended content

## Incident Summary

A screen is playing content intended for a different device, location, or campaign. This is a high-visibility incident — clients or media owners observing the screen can immediately see the wrong brand, creative, or campaign. Common in programmatic deployments where inventory mapping or device assignment is misconfigured.

## Incident Classification

| Type | Likely Cause |
|------|-------------|
| Wrong campaign on a screen | Device mapped to wrong SSP inventory |
| Content from another client on screen | Shared network/location/playlist across clients |
| Correct campaign, wrong screen | Device registered to wrong location |
| New content on wrong screen | Playlist published to wrong network |

## Diagnosis Steps

### Step 1 — Identify What Is Playing
1. Note the content on screen (brand, creative, or campaign name)
2. Log into CMS → search for that content or campaign
3. Identify which device, network, and playlist it is currently assigned to

### Step 2 — Identify the Affected Device
1. CMS → Devices Manager → locate the physical screen by name or location
2. Check which network and location it is assigned to
3. Check which playlist is active on the device

### Step 3 — Check Inventory Mapping (Programmatic)
1. CMS → Device → LMX Integration tab
2. Confirm which SSP inventory/billboard is mapped to this device
3. Log into SSP → confirm which campaigns are running against that inventory
- **Reference:** [[Pair-LMX-Inventory-to-Device]]

### Step 4 — Check Network / Location Assignment
1. Verify the device is in the correct network and location
2. If incorrect → the device received a playlist meant for another location
- **Reference:** [[Device-Mapping-Issue-Remap]]

### Step 5 — Check for Shared Configuration
1. Review whether multiple devices share the same network, location, and playlist
2. A campaign published to a shared location may have delivered to all devices in that group
- **Reference:** [[Pull-To-Content-Guide]] (see "Not Recommended Setup" section)

## Resolution Actions

| Root Cause | Action |
|-----------|--------|
| Device in wrong network/location | Remap device to correct network and location — [[Device-Mapping-Issue-Remap]] |
| Wrong SSP inventory mapped | Update LMX Integration mapping — [[Pair-LMX-Inventory-to-Device]] |
| Shared playlist cross-contamination | Separate inventories: one device = one inventory mapping |
| Playlist published to wrong network | Remove content from incorrect playlist; republish correct playlist to correct devices |

## Immediate Escalation Steps

1. Stop the incorrect content from playing: remove it from the active playlist and republish
2. Notify the affected client immediately — do not wait for root cause before communicating
3. Confirm the correct content is now playing on the correct screen
4. Begin root cause investigation in parallel

## Post-Incident Actions

1. Audit all device-to-inventory mappings for affected network
2. Confirm no other screens are misconfigured
3. Document root cause and share with the operations team
4. Update device and inventory naming conventions to make mismatches easier to spot

## Prevention

- Follow the **one device = one inventory** rule for all programmatic deployments — see [[Pull-To-Content-Guide]]
- Use descriptive, location-specific names for devices, networks, playlists, and inventories
- Verify device → network → location → playlist mapping before campaign launch
- After any device replacement or remapping, run a content verification check — see [[How-to-Replace-a-Device]]
- Restrict playlist publishing permissions to senior operators using role controls — see [[User-Roles-and-Permissions]]

## Related Notes

- [[Device-Mapping-Issue-Remap]]
- [[Pair-LMX-Inventory-to-Device]]
- [[Pull-To-Content-Guide]]
- [[How-to-Replace-a-Device]]
- [[VAST-Delivery-Failure-RCA]]
- [[User-Roles-and-Permissions]]
