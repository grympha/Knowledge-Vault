---
tags: [incident-library, cms-downtime, backend, server-error, mongodb]
category: incident-library
source: CMS+Platform+Downtime+Incident+-+Backend+Server+Error+or+Timeout.doc
---

# Incident — CMS Platform Downtime: Backend Server Error / Timeout

**Ticket ID:** #13819
**Subject:** Dana - LMX Content is slow (urgent)

## Incident Summary

LMX Content CMS platform was loading very slowly, affecting CMS operation. Escalated to DevOps and Infra teams for urgent investigation.

## Root Cause Analysis

### 1. Socket-Based Player Connection
- CMS players communicate via a persistent socket connection
- Content transfers (ads, sync data) also occur via this connection

### 2. Heartbeat Mechanism
- Ping Server sends a heartbeat every **10 seconds** to each player
- If no ping received within **60 seconds**, player: disconnects → attempts reconnection

### 3. Failure Trigger: Ping Server Disk Reached 100%
- Ping Server had **no auto-scaling** configured
- Once disk hit 100% utilisation → stopped sending heartbeat pings
- Players began **disconnecting and reconnecting in loops**

**Cascade effect:**
- Massive increase in socket traffic
- MongoDB CPU spike and connection overload
- CMS web server unable to connect to MongoDB
- Platform response failure

## Solutions Applied

| Area | Action Taken |
|------|-------------|
| Ping Server | Increased disk storage; added alert system at 70% usage threshold |
| MongoDB | Upgraded from M30 to M40 (sustained high CPU) |
| CMS Server | Pulled latest code and restarted services |
| Monitoring | Queue backlog of 40,000+ messages cleared; normal performance resumed |

## Post-Fix Status

- MongoDB and CMS server performance within acceptable range
- No further auto-scaling or storage alerts triggered (48-hour check)

## Recommendations

1. Add Ping Server to **auto-scaling group**
2. Set up **early disk usage alerts** for all backend services
3. Review MongoDB access patterns from socket services
4. **Document recovery steps** for faster response in future incidents

## Related Notes

- [[Heartbeat-Mechanism]]
- [[Fluctuating-Device-Status]]
- [[CMS-Platform-Stuck-on-Loading]]
