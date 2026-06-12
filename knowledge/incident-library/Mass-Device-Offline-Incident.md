---
tags: [incident-library, device-offline, network, mass-outage]
category: incident-library
---

# Incident — Mass Device Offline: Network-Wide Disconnection

**Severity:** Critical
**Impact:** All or most devices on a network simultaneously show offline in CMS dashboard

## Incident Summary

Multiple devices across a network or entire tenant go offline simultaneously. Content may continue playing from local cache, but CMS loses visibility and control of the affected devices. Client-facing monitoring dashboards show a sudden drop in online device count.

## Common Triggers

| Trigger | Description |
|---------|-------------|
| Router / ISP replacement | On-site network equipment changed without updating firewall rules for CMS |
| Firewall policy update | IT team pushes new outbound traffic rules blocking CMS socket port |
| CMS Ping Server failure | Backend disk exhaustion or crash halts heartbeat — see [[CMS-Platform-Downtime-Backend-Error]] |
| Power outage recovery | Devices restart in wrong sequence; router online before CMS app launches |
| VPN enforcement | Corporate VPN deployed network-wide; CMS socket incompatible with VPN routing |

## Diagnosis Steps

### Step 1 — Determine Scope
1. Check CMS dashboard → how many devices offline?
2. Is it isolated to one network/location or across the entire tenant?
3. Are devices from multiple clients affected? → likely a backend issue, escalate to DevOps

### Step 2 — Confirm Content Is Still Playing
1. Check the physical screens on-site (or via AnyDesk if accessible)
2. If content plays → device is online and functioning; issue is heartbeat/connectivity only
3. If screens are blank → content sync has also failed; higher severity

### Step 3 — Test Connectivity from Affected Site
1. On-site: open a browser on a device and navigate to the CMS platform URL
2. If inaccessible → local network issue (firewall, ISP, DNS)
3. If accessible → CMS is reachable; issue may be socket-specific (port blocked)

### Step 4 — Check CMS Backend Health
1. Verify Ping Server disk utilisation (< 80% expected)
2. Check MongoDB connection status
3. Review socket server logs for mass reconnection events

## Resolution Actions

| Area | Action |
|------|--------|
| Firewall / network | Restore access to CMS server IP/domain and socket port; whitelist per [[Firewall-and-Network-Requirements]] |
| Ping Server | Expand disk; restart service; clear backlog |
| On-device | Restart LMX app on affected devices; verify time sync (NTP) |
| ISP change | Update router/modem configuration; verify outbound routing to CMS IP |

## Post-Incident Actions

1. Document the root cause and timeline in this incident library
2. Add disk usage alerting for Ping Server (alert at 70%)
3. Review firewall change management process — CMS dependencies must be included in change reviews
4. Confirm all devices have returned to online status within 30 minutes of fix

## Prevention

- Add Ping Server to auto-scaling group with early disk alerts
- Require IT change approvals to include CMS connectivity verification step
- Deploy monitoring alerts for when >10% of devices on a network go offline simultaneously
- Enforce NTP time sync at all sites — see [[Device-Offline-Heartbeat-RCA]]

## Related Notes

- [[CMS-Platform-Downtime-Backend-Error]]
- [[Heartbeat-Mechanism]]
- [[Device-Offline-Heartbeat-RCA]]
- [[Fluctuating-Device-Status]]
- [[Firewall-and-Network-Requirements]]
- [[Devices-Offline-but-Playing-Content]]
