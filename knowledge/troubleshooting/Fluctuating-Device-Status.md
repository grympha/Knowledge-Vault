---
tags: [troubleshooting, device-status, online-offline, heartbeat, dashboard]
category: troubleshooting
source: Troubleshooting+Guide_+Fluctuating+Online_Offline+Device+Status+in+Dashboard.doc
---

# Fluctuating Online/Offline Device Status in Dashboard

**Ticket ID:** #13808
**Subject:** Pyxis — Fluctuating Online/Offline device status every time when page is refreshed

## Issue Summary

The Online/Offline status of devices changes every time the LMX Content dashboard is refreshed. The device may be working normally, but the status appears inconsistent.

## Common Causes

### 1. Unstable Internet Connection
Devices on 4G/5G dongles, low-signal Wi-Fi, or unreliable networks frequently disconnect and reconnect → brief outages cause intermittent offline status.

### 2. Heartbeat Delays
- Each player sends a heartbeat ping **every 10 seconds** to the CMS
- If a device misses one or more pings (due to bandwidth issues, CPU load, or system lag) → temporarily appears offline until the next successful ping
- Even if content is playing, a delayed heartbeat can trigger a **false offline status**

### 3. Live Sync Limitation
The dashboard fetches live status from multiple devices simultaneously. Not all responses arrive at the same time — a manual refresh reflects whichever responses arrived first, causing **temporary mismatches**.

### 4. Firewall / Proxy / ISP Caching
On corporate networks, firewalls, proxies, or caching systems can delay communication between the CMS and devices, affecting real-time heartbeat sync.

## Troubleshooting Steps

### Step 1 — Wait and Refresh

Wait **5–10 minutes**, then refresh the dashboard manually. Devices with stable connections will revert to Online once heartbeat pings resume.

### Step 2 — Investigate Frequent Fluctuators

Devices that repeatedly flip between Online/Offline should be checked for:
- Weak signal strength (especially 4G/5G devices)
- High background CPU/memory load
- Local network/firewall restrictions

## Preventive Actions

- Deploy stable Wi-Fi or wired LAN connections for all critical screens
- Use **watchdog service** on Windows to auto-restart player if it stops
- Periodically check and update device firmware and LMX app
- Keep OS updates installed (especially Windows-based players)

## Additional Notes

- This issue is **not always a platform bug** — often related to network reliability or device constraints
- If multiple users report the same issue across different networks → escalate to engineering for backend log correlation

## Related Notes

- [[Heartbeat-Mechanism]]
- [[Devices-Offline-but-Playing-Content]]
- [[CMS-Platform-Downtime-Backend-Error]]
- [[Content-Not-Syncing]]
