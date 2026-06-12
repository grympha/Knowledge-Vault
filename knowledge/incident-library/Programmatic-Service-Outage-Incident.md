---
tags: [incident-library, programmatic, ssp, vast, place-exchange, hivestack, outage]
category: incident-library
---

# Incident — Programmatic Service Outage: SSP / VAST Delivery Failure

**Severity:** High
**Impact:** Programmatic campaigns not delivering; filler content plays in place of paid ads

## Incident Summary

Screens configured to serve programmatic ads via Place Exchange, Hivestack, or VAST tags stop delivering paid creatives. Instead, filler content or the Default Playlist is displayed. The issue may affect individual screens (inventory/device mapping error) or all programmatic inventory (SSP API outage or platform-wide network block).

## Incident Classification

| Type | Scope | Likely Cause |
|------|-------|-------------|
| **Single screen — no creatives** | Individual device | Inventory not mapped, device offline, resolution mismatch |
| **Single SSP — all screens** | One SSP partner | SSP API endpoint down, API key expired, deal inactive |
| **All programmatic — all screens** | Entire network | Network firewall blocking ad server URLs, CMS backend issue |
| **VAST tag failures** | Specific campaigns | Malformed VAST XML, expired creative URLs, platform incompatibility |

## Diagnosis Steps

### Step 1 — Confirm Filler Is Playing (Not Black Screen)
1. Verify screens are showing filler content, not blank
2. If black screen → also check [[Black-Screen-Logo-Issue]] and [[Programmatic-Resolution-Mismatch]]

### Step 2 — Check SSP Dashboard Status
1. Log into the SSP (Place Exchange / Hivestack) dashboard
2. Verify:
   - Campaign is **active** and **approved**
   - Inventory is **active** and **correctly configured**
   - No platform-level outage notices or maintenance alerts on the SSP side

### Step 3 — Verify Inventory-Device Mapping in CMS
1. Log into LMX CMS → Devices → select affected device
2. Go to LMX Integration tab
3. Confirm the correct SSP inventory/billboard is mapped to this device
4. Verify the playlist assigned to receive programmatic content is the active playlist
- **Reference:** [[Pair-LMX-Inventory-to-Device]]

### Step 4 — Confirm Resolution Match
1. Check SSP inventory resolution setting
2. Check CMS player output resolution (via display settings or AnyDesk)
3. Values must match exactly — see [[Programmatic-Resolution-Mismatch]]

### Step 5 — Test Network Connectivity to Ad Servers
1. On the affected device, open a browser and try accessing the ad server URL
2. If unreachable → firewall is likely blocking ad server domains
3. Whitelist ad server domains — see [[Firewall-and-Network-Requirements]]

### Step 6 — Escalate to SSP Partner
1. If SSP dashboard shows no issues and mapping/resolution are correct → contact SSP technical support
2. Share: affected inventory IDs, device IDs, time range, and CMS logs

## Resolution Actions

| Cause | Action |
|-------|--------|
| Inventory not mapped | Map SSP inventory to CMS device — [[Pair-LMX-Inventory-to-Device]] |
| Resolution mismatch | Update SSP inventory resolution to match player — [[Programmatic-Resolution-Mismatch]] |
| Campaign not active | Activate/approve campaign in SSP dashboard |
| Ad server URL blocked | Whitelist domains in venue firewall — [[Firewall-and-Network-Requirements]] |
| SSP API outage | Wait for SSP to restore service; monitor SSP status page |
| VAST tag malformed | Regenerate VAST tag from SSP; validate XML before deployment |

## Post-Incident Actions

1. Confirm creative delivery has resumed; verify via SSP impression reporting
2. Document duration of outage and estimated impression loss for client communication
3. If filler was not configured → add filler content to all SSP widgets immediately
4. Assess whether make-good inventory or extended campaign is needed for client

## Prevention

- **Always configure filler content** for all SSP and VAST widget schedules
- Verify resolution match and inventory mapping before every campaign launch
- Whitelist all SSP ad server domains in venue firewalls at site setup — see [[Firewall-and-Network-Requirements]]
- Subscribe to SSP partner status pages for proactive outage notification
- Run a test campaign 48 hours before go-live to verify end-to-end delivery

## Related Notes

- [[VAST-Delivery-Failure-RCA]]
- [[Programmatic-Resolution-Mismatch]]
- [[Pair-LMX-Inventory-to-Device]]
- [[Pull-To-Content-Guide]]
- [[Schedule-Place-Exchange-Widget]]
- [[Schedule-Hivestack-Widget]]
- [[Schedule-URL-and-VAST]]
- [[Firewall-and-Network-Requirements]]
- [[Device-Platform-Technical-Requirements]]
