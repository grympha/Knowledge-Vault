---
tags: [faq, heartbeat, cms, connectivity, architecture]
category: faq
source: Heartbeat+Mechanism+in+LMX+Content+CMS.doc
---

# Heartbeat Mechanism in LMX Content CMS

The heartbeat mechanism ensures consistent, reliable communication between the CMS server and player devices. It functions as a health-check signal to maintain persistent socket connections and detect disconnections promptly.

## 1. Socket-Based Communication

Each LMX player maintains a **persistent socket connection** with the CMS server. This connection handles:
- Heartbeat signalling
- Content delivery (ads, videos, images)
- Sync requests
- Status reporting (online/offline, content playback status)

## 2. Heartbeat Workflow

| Component | Function |
|-----------|----------|
| **Ping Server** | Sends a heartbeat ping to each connected player **every 10 seconds** |
| **Player** | Expects regular pings from the server |
| **Timeout Logic** | If no ping received within **60 seconds** → player assumes connection lost → disconnects → attempts reconnection |

## 3. What Happens During a Disconnection

If the heartbeat ping is missed:
1. Player auto-disconnects
2. Immediately attempts to reconnect
3. Creates extra socket traffic, increasing load on:
   - MongoDB (session/connection logging)
   - CMS Web Server
   - Ping Server

## 4. Why Heartbeat Matters

Without the heartbeat mechanism:
- CMS wouldn't know if a device is live
- Players might stay in a "ghost" connected state
- Content delivery would become unreliable

Maintaining the heartbeat loop ensures:
- Reliable uptime monitoring
- Accurate online/offline device reporting
- Stable content sync

## 5. Known Failure Mode

If the Ping Server's disk reaches **100% utilisation**:
- Heartbeat pings stop being sent
- Players begin reconnecting in infinite loops
- Results in: MongoDB CPU spike, CMS web server failure, total platform slowdown

See [[CMS-Platform-Downtime-Backend-Error]] for a real incident example.

## 6. Recommendations

- Add auto-scaling to the Ping Server
- Implement early alerting for disk usage (threshold: 70%)
- Review MongoDB access patterns from socket services
- Document a recovery playbook for incident response

## Related Notes

- [[CMS-Platform-Downtime-Backend-Error]]
- [[Fluctuating-Device-Status]]
- [[Devices-Offline-but-Playing-Content]]
- [[Device-Platform-Technical-Requirements]]
