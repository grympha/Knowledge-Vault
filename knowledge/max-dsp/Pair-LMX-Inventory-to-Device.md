---
tags: [max-dsp, ssp, inventory, billboard, lmx-integration]
category: max-dsp
source: How+to+pair+LMX+inventory_billboard+to+LMXC+Devices.doc
---

# Pair LMX Inventory / Billboard to LMXC Devices

Links a specific LMX SSP inventory (billboard) to a CMS device so programmatic campaigns delivered through the SSP are scheduled to the correct screen.

## Prerequisites

- LMX Integration must be **enabled** for the tenant
- You must be logged in as a **Tenant Admin**

## Steps

1. Login to **LMX Content (LMXC)** as Tenant Admin
2. Go to **Devices Manager** (Devices → Device List)
3. Select the device → click **Edit**
4. Go to the **LMX Integration** tab
5. In the **Billboard** field, search and select the billboard to pair with this device
6. Select the **playlist(s)** that should receive scheduling from that inventory via the SSP (one or multiple)
7. Enter the **Sync Interval (minutes)** — if not shown, device inherits the tenant setting
8. Click **Update / Save**

## Notes

- This pairing links SSP programmatic delivery directly to the device's playlist
- Multiple playlists can be selected per device
- Sync interval controls how frequently inventory assignments are updated

## Related Notes

- [[Schedule-Place-Exchange-Widget]]
- [[Schedule-Hivestack-Widget]]
- [[Schedule-URL-and-VAST]]
- [[Device-Platform-Technical-Requirements]]
- [[Create-a-Device]]
