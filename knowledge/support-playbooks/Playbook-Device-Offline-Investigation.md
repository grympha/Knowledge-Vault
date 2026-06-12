---
tags: [support-playbook, device-offline, heartbeat, troubleshooting]
category: support-playbooks
---

# Support Playbook — Device Offline Investigation

**Use this playbook when:** A device shows as Offline in the CMS dashboard.
**Optimised for:** Support engineers and AI-guided first response.
**Average resolution time:** 5–20 minutes for common causes; escalate at 30 minutes.

---

## Step 0 — Collect Before Starting

Gather this information before running any steps. Do not begin diagnosis without it.

| Required | How to Get |
|---------|-----------|
| Device name and Device ID | CMS → Devices Manager |
| Network and Location name | CMS → Devices Manager → device detail |
| Operating system | CMS device profile or ask operator |
| LMX app version | CMS device detail or ask operator |
| When did it go offline? | CMS dashboard offline timestamp |
| Is content still playing on the physical screen? | Ask on-site contact or check via AnyDesk |
| How many devices are offline? | CMS dashboard → filter by Offline status |
| Any recent changes? | Ask: new router, ISP change, firewall update, OS update |

---

## Branch Select — How many devices are offline?

**→ ONE device:** Go to **[BRANCH A — Single Device](#branch-a--single-device)**

**→ MULTIPLE devices on the same network:** Go to **[BRANCH B — Multiple Devices / Network-Wide](#branch-b--multiple-devices--network-wide)**

**→ DEVICES ACROSS MULTIPLE NETWORKS or the entire tenant:** Go to **[BRANCH C — Platform-Wide](#branch-c--platform-wide)**

---

## BRANCH A — Single Device

### A1 — Is content still playing on the physical screen?

> Check via AnyDesk remote access or ask on-site contact. This determines whether the device is truly down or just failing to report heartbeat.

**→ YES, content is playing normally:**
The device is alive and functioning. The issue is heartbeat/reporting only — not a playback failure.
Go to **[A2]**

**→ NO, screen is blank or showing the LMX logo:**
The device may be fully offline or content sync has failed.
Go to **[A6]**

---

### A2 — Is the device system clock correct?

> On Android: Settings → Date & Time. On Windows: taskbar clock. Compare to current local time.
> A clock drifted more than 1–2 minutes will cause heartbeat timestamp rejection.

**→ NO — clock is wrong or "Set time automatically" is disabled:**
1. Enable "Set time automatically" (NTP sync)
2. If unavailable, manually set the correct date and time
3. Reboot the device
4. Monitor CMS dashboard — device should come Online within 2 minutes

✅ **RESOLVED** if device returns Online after time fix.
If not, go to **[A3]**

**→ YES — clock is correct:**
Go to **[A3]**

> RCA reference: [[Device-Offline-Heartbeat-RCA]] — Root Cause #1

---

### A3 — Is the LMX Content app running and not frozen?

> Check via AnyDesk or ADB. On Android: Recent Apps. On Windows: Task Manager.
> A frozen app continues caching content but stops sending heartbeats.

**→ NO — app is not running or has crashed:**
1. Force-stop the app (Android: Settings → Apps → LMX Content → Force Stop)
2. Restart the app
3. Monitor CMS for 2 minutes

✅ **RESOLVED** if device returns Online.
If crashes recur, see [[Android-APK-Troubleshooting]] and note for follow-up.

**→ YES — app is running:**
Go to **[A4]**

> RCA reference: [[Device-Offline-Heartbeat-RCA]] — Root Cause #6

---

### A4 — Is there a VPN active on the device or site network?

> A VPN or SSL-inspection proxy can silently drop WebSocket heartbeat connections while allowing HTTPS.

**→ YES:**
1. Temporarily disable the VPN or exclusion-list the CMS domain
2. Monitor CMS for 2 minutes
3. If resolved: work with IT to exclude CMS socket server from VPN routing permanently

✅ **RESOLVED** if device returns Online without VPN.

**→ NO:**
Go to **[A5]**

> RCA reference: [[Device-Offline-Heartbeat-RCA]] — Root Cause #5

---

### A5 — Is battery optimisation enabled for LMX on Android?

> Only applicable for Android devices. Battery optimisation suspends background processes — including the LMX heartbeat loop.

**→ YES (Android only):**
1. Settings → Battery → App Battery Usage → LMX Content → set to **Unrestricted**
2. Reboot device
3. Monitor CMS

✅ **RESOLVED** if device returns Online.

**→ NO or not applicable (Windows/Linux):**
> Likely a firewall or socket port issue.
1. On the device: open a browser → navigate to the CMS platform URL
2. Can you reach and log into the CMS?

- **YES, CMS is accessible:** HTTPS is working but WebSocket is blocked. Escalate to IT — require WebSocket (WSS) connections to be explicitly allowed. See [[Firewall-and-Network-Requirements]].
- **NO, CMS is unreachable:** Go to **[A6]**

> RCA reference: [[Device-Offline-Heartbeat-RCA]] — Root Cause #4
> Reference: [[Firewall-and-Network-Requirements]]

---

### A6 — Is the device powered on and connected to the network?

> Full offline path — screen is blank and device is not responding.

**→ NO — device is unreachable (no remote access, no on-site confirmation):**
🔺 **ESCALATE — on-site visit required.** Provide on-site contact with escalation checklist below.

**→ YES — device is on and network-connected:**
Go to **[A7]**

---

### A7 — Can the device reach the CMS platform URL via browser?

> Open a browser on the device and navigate to the CMS URL. If you cannot open a browser, use a laptop on the same network.

**→ NO — CMS URL unreachable:**
Network/DNS/firewall issue.
1. Test from a mobile hotspot — does CMS load?
   - **YES from hotspot:** Venue network is blocking CMS. Contact site IT team. See [[Firewall-and-Network-Requirements]].
   - **NO from hotspot:** CMS may be down. Go to **[BRANCH C]**

**→ YES — CMS is reachable:**
Go to **[A8]**

---

### A8 — Is device local storage nearly full?

> On Android: Settings → Storage. On Windows: File Explorer → drive properties.
> Less than 10% free space will cause sync failures.

**→ YES — storage below 10% free:**
1. Remove old or unused content files
2. Restart LMX app after clearing space
3. See [[Storage-Exhaustion-RCA]] for root cause

✅ **RESOLVED** if device returns Online after space freed.

**→ NO — storage is adequate:**
1. Force-stop the LMX app
2. Clear cache (Android only): Settings → Apps → LMX Content → Clear Cache
3. Restart the device fully
4. Relaunch LMX
5. Monitor CMS for 5 minutes

✅ **RESOLVED** if device returns Online.
🔺 **ESCALATE** if still offline after restart. Collect info below.

---

## BRANCH B — Multiple Devices / Network-Wide

### B1 — Was there a recent change at the site?

> Ask: new router/modem, ISP switch, firewall policy update, OS patch, VPN deployment.

**→ YES — recent network/IT change:**
1. Review what changed
2. Ensure CMS server domains and WebSocket port are still accessible after the change
3. Contact site IT team with [[Firewall-and-Network-Requirements]] as reference
4. If ISP changed: verify outbound routing to CMS IP is not blocked

✅ **RESOLVED** after network configuration corrected.

**→ NO — no known changes:**
Go to **[B2]**

---

### B2 — Is content still playing on the physical screens?

**→ YES — screens are playing normally:**
Heartbeat-only failure. The device network can reach content servers but not the Ping Server socket.
1. Check if WebSocket (WSS) is specifically blocked — distinct from HTTPS
2. Escalate to IT: require WebSocket port to be whitelisted
3. If this is a sudden change, check for a firewall policy update overnight

**→ NO — screens are blank:**
Full network failure — neither heartbeat nor content sync working.
Go to **[B3]**

---

### B3 — Can any device on that network reach the CMS URL via browser?

**→ NO:**
Network-level block. Contact site IT. See [[Firewall-and-Network-Requirements]].

**→ YES:**
Something specific to the LMX socket connection is failing.
1. Restart the LMX app on 2–3 devices
2. If still offline: check [[Mass-Device-Offline-Incident]] and escalate to L2

🔺 **ESCALATE** if 3+ devices remain offline after app restarts and firewall is confirmed clear.

---

## BRANCH C — Platform-Wide (Multiple Networks / Entire Tenant)

> If devices across multiple client networks or the entire tenant are offline simultaneously, this is a backend issue. Do not attempt device-level troubleshooting.

### C1 — Immediate Actions

1. Log into CMS as Tenant Admin → confirm scope (which networks, how many devices)
2. Check if you can log into the CMS at all — if not, see [[Platform-Login-Failure-Incident]]
3. Ask: is any device showing Online anywhere in the tenant?
   - **NO — all offline:** Ping Server or backend failure → 🔺 **ESCALATE TO DEVOPS IMMEDIATELY**
   - **YES — some online:** Isolated to specific networks → return to [[BRANCH B]]

4. Check Ping Server disk utilisation (DevOps access required):
   - If disk > 80%: this is the likely cause — see [[CMS-Platform-Downtime-Backend-Error]]

🔺 **ESCALATE TO DEVOPS** with: tenant name, number of offline devices, time offline began, whether CMS platform is accessible.

> Incident reference: [[Mass-Device-Offline-Incident]]
> RCA reference: [[Device-Offline-Heartbeat-RCA]] — Root Cause #3

---

## Escalation Criteria

Escalate to L2 / DevOps if **any** of the following are true:

| Condition | Escalate To |
|-----------|------------|
| 50%+ of devices across the tenant are offline | DevOps |
| Devices remain offline after time fix, app restart, and network confirmation | L2 |
| CMS Ping Server disk > 80% | DevOps |
| Device goes offline again within 24 hours of fix | L2 |
| App crashes repeatedly on restart | L2 |
| On-site visit required and not yet arranged | Account Manager + L2 |

---

## Information to Collect Before Escalating

```
Device Name:
Device ID:
Network / Location:
OS + Version:
LMX App Version:
Offline Since (timestamp):
Content Playing on Screen? (yes/no):
Number of Devices Affected:
CMS URL Reachable from Device? (yes/no):
Recent Site Changes (network, IT, ISP):
Steps Already Taken:
ADB/AnyDesk Logs (attach if available):
Screenshot of Dashboard:
```

---

## Related Notes

- [[Heartbeat-Mechanism]]
- [[Device-Offline-Heartbeat-RCA]]
- [[Devices-Offline-but-Playing-Content]]
- [[Fluctuating-Device-Status]]
- [[Mass-Device-Offline-Incident]]
- [[CMS-Platform-Downtime-Backend-Error]]
- [[Firewall-and-Network-Requirements]]
- [[How-to-Set-Device-Time]]
- [[AnyDesk-Remote-Access]]
- [[ADB-Connect-to-Android-Devices]]
- [[Android-APK-Troubleshooting]]
- [[Storage-Exhaustion-RCA]]
