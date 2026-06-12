---
tags: [rca, device-offline, heartbeat, connectivity, root-cause]
category: rca
---

# RCA — Device Showing Offline in CMS Dashboard

This document identifies root causes behind devices reporting as offline in the CMS dashboard despite being physically powered on and playing content.

## Root Causes

### 1. Incorrect Device System Time
- **Cause:** Device clock is out of sync with real time; heartbeat timestamps are rejected by the CMS server
- **Effect:** CMS receives pings with invalid timestamps and marks the device offline
- **Example:** Android device clock drifted 10 minutes; CMS heartbeat validation fails → device shows offline for hours
- **Fix:** Enable "Set time automatically" via NTP in device Date & Time settings — see [[Devices-Offline-but-Playing-Content]]

### 2. Network Instability / Intermittent Packet Loss
- **Cause:** Wi-Fi signal drops, ISP instability, or congested router causes periodic packet loss
- **Effect:** Heartbeat pings fail to reach the Ping Server within the 60-second timeout window
- **Effect:** CMS marks device offline; it reconnects, briefly shows online, then drops again
- **Example:** Device on 2.4 GHz Wi-Fi in a crowded venue; packet loss causes repeated heartbeat failures

### 3. Ping Server Resource Exhaustion
- **Cause:** Ping Server disk or memory reaches 100% capacity; stops sending heartbeat pings
- **Effect:** All devices simultaneously stop receiving pings; entire fleet shows offline after 60 seconds
- **Example:** Incident #13819 — Ping Server disk at 100% caused platform-wide offline event — see [[CMS-Platform-Downtime-Backend-Error]]

### 4. Firewall or Security Software Blocking Socket Connection
- **Cause:** Firewall, antivirus, or corporate security policy blocks the outbound socket port used by LMX
- **Effect:** Device cannot maintain a persistent socket connection to the CMS; heartbeats never arrive
- **Example:** Enterprise network blocks non-standard ports; LMX socket connection silently dropped

### 5. VPN Interference
- **Cause:** VPN on the device or network routes traffic through a path that is incompatible with the CMS socket server
- **Effect:** Socket connection established but heartbeats dropped or delayed beyond the timeout
- **Example:** Android device with corporate VPN enabled; CMS shows offline, disabling VPN restores connection

### 6. CMS Application Crashed or Hung
- **Cause:** LMX app process is running but frozen; heartbeat loop stopped without restarting
- **Effect:** Device plays content from local cache but sends no new pings
- **Example:** Windows player app crashed in background; Task Manager shows process exists but CPU idle → manual restart required

### 7. Device Power Management / Sleep Mode
- **Cause:** OS suspends or throttles the LMX app due to battery-saving or inactivity rules
- **Effect:** App stops sending heartbeats during sleep; CMS marks device offline
- **Example:** Android TV with aggressive battery optimisation suspends LMX; device offline during off-hours

### 8. Incorrect CMS Instance Assigned
- **Cause:** Device registered against the wrong CMS server URL or tenant
- **Effect:** Heartbeats sent to wrong server; device never appears online in the correct dashboard
- **Example:** Device reinstalled and paired with staging CMS URL instead of production

## Prevention

- Enforce NTP time sync on all devices at provisioning
- Use wired LAN connections where possible for critical screens
- Configure platform auto-scaling and disk alerts for Ping Server (threshold: 70%)
- Whitelist CMS server URLs and socket ports in all network firewalls — see [[Firewall-and-Network-Requirements]]
- Disable battery optimisation / sleep mode for the LMX app on Android devices
- Configure LMX app to auto-restart on crash via watchdog service or Android persistent service setting

## Related Notes

- [[Heartbeat-Mechanism]]
- [[Devices-Offline-but-Playing-Content]]
- [[Fluctuating-Device-Status]]
- [[CMS-Platform-Downtime-Backend-Error]]
- [[How-to-Set-Device-Time]]
- [[Firewall-and-Network-Requirements]]
