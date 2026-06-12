---
tags: [faq, firewall, network, connectivity, whitelist, ports]
category: faq
---

# Firewall and Network Requirements

Reference guide for IT teams setting up LMX Content at new sites. Lists the connectivity requirements, recommended network configuration, and firewall rules needed for reliable CMS operation.

## Minimum Bandwidth Requirements

| Use Case | Minimum | Recommended |
|---------|---------|-------------|
| Standard content playback (images, video) | 5 Mbps | 10 Mbps |
| Programmatic / VAST / HTML ads | 10 Mbps | 20 Mbps+ |
| Multi-device site (5+ screens) | 20 Mbps | 50 Mbps+ |

> Programmatic ads (VAST, HTML creatives) load from remote ad servers in real time. Insufficient bandwidth causes creative load failures and filler fallback.

## Required Connectivity

The following must be reachable from all LMX Content player devices:

| Service | Purpose |
|---------|---------|
| **LMX Content CMS platform URL** | Authentication, playlist sync, device management |
| **Ping Server (heartbeat)** | Persistent socket connection for device status reporting |
| **Content delivery / file server** | Download of media files (videos, images, HTML) |
| **Ad server domains (programmatic)** | VAST creative delivery, impression tracking |
| **NTP servers** | System time synchronisation (critical for heartbeat and VAST) |

> Contact Moving Walls support at `support@movingwalls.com` for the specific IP addresses, domain names, and port numbers required for your deployment. These values vary by region and hosting environment.

## Protocol and Port Requirements

| Protocol | Use | Notes |
|---------|-----|-------|
| **HTTPS (TCP 443)** | CMS platform, API calls, content download | Must not be SSL-inspected/intercepted for CMS socket to function |
| **WebSocket (WSS)** | Persistent heartbeat connection (Ping Server) | Many firewalls block WebSocket upgrades — explicitly allow |
| **HTTP (TCP 80)** | Fallback connectivity check | Should be allowed but HTTPS is primary |
| **NTP (UDP 123)** | Time synchronisation | Required for heartbeat validity and VAST impression tracking |

> **WebSocket is the most commonly blocked protocol.** If devices show offline despite HTTPS access, the WebSocket connection is likely being blocked or terminated by a firewall or SSL inspection proxy.

## Common Firewall Misconfigurations

| Misconfiguration | Effect on LMX |
|-----------------|--------------|
| WebSocket connections blocked or terminated | Heartbeat fails; devices show offline; content may not sync |
| SSL inspection / deep packet inspection on HTTPS | Breaks the WebSocket upgrade handshake |
| Outbound connections restricted by IP (not domain) | CMS platform unreachable after IP change |
| DNS filtering (category-based) | CMS or ad server domains blocked as "streaming media" |
| Port 443 open but WebSocket blocked | Most common; HTTPS works but heartbeat and socket fail |

## VPN Considerations

- VPNs that route all traffic through a proxy may interfere with WebSocket connections
- If devices are on a corporate VPN, verify that WebSocket connections to the CMS Ping Server are not being proxied
- Test without VPN using a mobile hotspot to confirm VPN is the cause before involving IT

## Recommended Network Setup

- Use **wired LAN (Ethernet)** for all player devices where possible; Wi-Fi is acceptable for lower-priority screens
- Place player devices on a **dedicated VLAN or network segment** separate from corporate traffic where possible
- Assign **static IPs or DHCP reservations** to player devices to prevent IP changes breaking monitoring configurations
- Enable **NTP auto-sync** on all player devices; use a reliable NTP server (e.g., `time.google.com`, `pool.ntp.org`)

## Checklist for New Site IT Setup

- [ ] Minimum bandwidth verified (10 Mbps+ for programmatic sites)
- [ ] CMS platform URL reachable from player devices
- [ ] HTTPS (TCP 443) outbound allowed
- [ ] WebSocket (WSS) connections allowed (not terminated by firewall or SSL proxy)
- [ ] NTP (UDP 123) outbound allowed
- [ ] Ad server domains whitelisted (for programmatic sites)
- [ ] LMX player can authenticate and register in CMS
- [ ] Device heartbeat confirmed (device shows Online in CMS)

## Related Notes

- [[Heartbeat-Mechanism]]
- [[Device-Offline-Heartbeat-RCA]]
- [[Content-Sync-Failure-RCA]]
- [[VAST-Delivery-Failure-RCA]]
- [[Mass-Device-Offline-Incident]]
- [[MW-Content-System-Requirements]]
- [[Device-Platform-Technical-Requirements]]
