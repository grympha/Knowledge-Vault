---
tags: [support-playbook, new-site, go-live, deployment, verification, onboarding]
category: support-playbooks
---

# Support Playbook — New Site Go-Live Verification

**Use this playbook when:** A new site (new network, location, or set of devices) is being brought online for the first time.
**Optimised for:** Support engineers, CSMs, and on-site installation teams.
**Run this playbook:** Before the client goes live. Do not hand off until all gates below are passed.

---

## Overview

A new site go-live involves four sequential phases. Each phase has a verification gate. **Do not proceed to the next phase until the current phase passes.**

```
Phase 1: CMS Configuration
       ↓
Phase 2: Network & Connectivity
       ↓
Phase 3: Device Registration & Pairing
       ↓
Phase 4: Content & Playback Verification
       ↓
Phase 5 (if programmatic): SSP / Programmatic Verification
       ↓
    SIGN-OFF
```

---

## Step 0 — Information to Confirm Before Site Visit

| Required | Status |
|---------|--------|
| Tenant account created and credentials confirmed | ☐ |
| Network name and location structure agreed with client | ☐ |
| Device OS and model confirmed (Android / Windows / Linux / webOS) | ☐ |
| LMX app version downloaded and ready on USB or accessible URL | ☐ |
| Content files uploaded and approved in CMS | ☐ |
| Playlist created and content scheduled | ☐ |
| Default Playlist has at least 1 image + 1 video | ☐ |
| Site IT contact confirmed for firewall/network support | ☐ |
| SSP/programmatic details confirmed (if applicable) | ☐ |

> If any of the above are not ready, **do not proceed with the site visit.** Resolve before going on-site.

---

## Phase 1 — CMS Configuration Gate

Verify the following in CMS before any on-site work begins:

### 1.1 — Is the Network created with the correct settings?

> CMS → Networks → locate the network

**→ YES:** ✅ Continue
**→ NO:** Create network. See [[Create-a-Network]]. Confirm volume, brightness, and sync interval settings.

---

### 1.2 — Is the Location created and assigned to the correct network?

> CMS → Locations → verify location exists under the correct network and has the correct time zone set.

**→ YES:** ✅ Continue
**→ NO:** Create location with correct time zone. See [[Create-a-Location]].

---

### 1.3 — Is the Default Playlist populated?

> CMS → Setup → Default Playlist → confirm at least 1 image AND 1 video are active.

**→ YES:** ✅ Continue
**→ NO:** Add content and approve. Publish. See [[How-to-Add-Remove-Content-Default-Playlist]].

> This is the most common cause of black screen at go-live. Do not skip.

---

### 1.4 — Is the campaign playlist created, content approved, and published?

> CMS → Playlists → confirm playlist exists, all items are Approved, and status is Published.

**→ YES:** ✅ Continue
**→ NO:** Complete playlist setup and publish before proceeding.

**Phase 1 Gate: All 4 checks passed?**
**→ YES:** Proceed to Phase 2
**→ NO:** Resolve before proceeding. Do not install devices until Phase 1 is complete.

---

## Phase 2 — Network & Connectivity Gate

### 2.1 — Is the site network active and stable?

> On any device on the site network, run a speed test.

**→ Result:** _______ Mbps

| Required | Recommended |
|---------|-------------|
| 5 Mbps (basic content) | 10 Mbps |
| 10 Mbps (programmatic) | 20 Mbps+ |

**→ Below minimum:** Escalate to site IT before installing devices.
**→ At or above minimum:** ✅ Continue

---

### 2.2 — Can a device on the site network reach the CMS platform URL?

> Open a browser → navigate to the CMS URL → confirm the login page loads.

**→ YES:** ✅ Continue
**→ NO:** Network/firewall is blocking CMS. Contact site IT. Share [[Firewall-and-Network-Requirements]].

---

### 2.3 — Is the NTP time server reachable? (Confirm device clock syncs correctly)

> On a device connected to the site network, enable "Set time automatically" and confirm the clock adjusts correctly.

**→ YES — clock syncs:** ✅ Continue
**→ NO — clock does not sync:** Report UDP port 123 (NTP) may be blocked. Ask IT to open it.

**Phase 2 Gate: Network stable, CMS accessible, NTP works?**
**→ YES:** Proceed to Phase 3
**→ NO:** Resolve before proceeding. Do not install devices on a network that cannot reach CMS.

---

## Phase 3 — Device Registration & Pairing Gate

Perform for each device at the site.

### 3.1 — Install and launch LMX Content app

1. Install the correct version of the LMX app for the OS
2. Launch the app
3. The app should display a **verification code** on screen

**→ Verification code appears:** ✅ Continue to 3.2
**→ No verification code / app crashes:**
- Clear app data and reinstall
- Confirm the device meets minimum OS requirements: [[MW-Content-System-Requirements]]
- Confirm the app is the correct version (not SR build on a device that needs standard, or vice versa)
- Check that the site network can reach CMS (Phase 2 must pass first)

---

### 3.2 — Register the device in CMS

1. CMS → Devices → Add Device
2. Enter the device name, assign to correct Network and Location
3. Enter the verification code displayed on screen
4. Click Save / Pair

**→ Device appears in CMS with status "Paired":** ✅ Continue
**→ Error / code rejected:**
- Verification codes are one-time-use. If rejected, restart the app to generate a new code.
- Confirm the correct CMS URL is being used (not staging vs production mismatch)
- Confirm the user account has Device Manager permissions: [[User-Roles-and-Permissions]]

---

### 3.3 — Does the device show as Online in CMS within 2 minutes?

> After pairing, wait up to 2 minutes for the first heartbeat.

**→ YES — Online:** ✅ Continue
**→ NO — remains Offline:**
Run [[Playbook-Device-Offline-Investigation]] before proceeding.
Do not continue Phase 3 until the device is Online.

---

### 3.4 — Repeat 3.1–3.3 for each device at the site

**All devices paired and Online?**
**→ YES:** Proceed to Phase 4
**→ NO:** Resolve remaining devices before sign-off.

**Phase 3 Gate: All devices registered, paired, and showing Online?**

---

## Phase 4 — Content & Playback Verification Gate

### 4.1 — Has content synced to the devices?

> After publishing the playlist in Phase 1, wait for at least 2 sync cycles.
> Check: is the campaign content visible on screen?

**→ YES — content is playing:** ✅ Continue
**→ NO — screen shows logo or default content:**
1. Confirm sync interval has elapsed (check Network settings for interval)
2. Manually republish the playlist
3. Wait another sync cycle
4. If still not playing: run [[Playbook-Content-Not-Playing-Investigation]]

---

### 4.2 — Is the correct content playing on the correct screen?

> Physically verify or check via AnyDesk that each device is showing the intended content.

**→ YES:** ✅ Continue
**→ NO — wrong content or wrong screen:**
See [[Device-Mapping-Issue-Remap]] and [[Wrong-Content-Display-Incident]].

---

### 4.3 — Is the content displaying at the correct resolution and aspect ratio?

> Check: is content filling the full screen? Any black borders or stretched content?

**→ YES — full screen, correct aspect:** ✅ Continue
**→ NO — borders or stretch:**
1. Verify the device output resolution in display settings
2. Ensure the content was produced at the matching resolution
3. For programmatic: see [[Programmatic-Resolution-Mismatch]]

---

### 4.4 — Is the playlog recording?

> Wait 30+ minutes → CMS → Device Playlog → confirm play events are being recorded.

**→ YES — playlog shows entries:** ✅ Continue
**→ NO — playlog is empty:**
Check sync interval under Network settings. Playlog data uploads on the sync interval. Wait one more cycle.
If still empty after 2 cycles: escalate.

**Phase 4 Gate: Correct content playing, full screen, playlog recording?**
**→ YES:** Proceed to Phase 5 (programmatic) or Sign-Off

---

## Phase 5 — SSP / Programmatic Verification (if applicable)

> Skip this phase if the site is not running programmatic campaigns.

### 5.1 — Is the SSP inventory mapped to the correct device?

> CMS → Device → LMX Integration tab → confirm billboard/inventory is linked.

**→ YES:** ✅ Continue
**→ NO:** Map inventory. See [[Pair-LMX-Inventory-to-Device]].

---

### 5.2 — Does the SSP inventory resolution match the CMS player output?

> Compare SSP inventory resolution (SSP dashboard) to player output resolution (device display settings).

**→ YES — exact match:** ✅ Continue
**→ NO — mismatch:** Update SSP inventory resolution. See [[Programmatic-Resolution-Mismatch]].

---

### 5.3 — Is filler content configured for all SSP / VAST widgets?

> CMS → playlist → edit SSP widget → confirm Filler Content is set.

**→ YES:** ✅ Continue
**→ NO:** Add filler content now. A screen without filler will go black when no ad is served.

---

### 5.4 — Run a test campaign in SSP and confirm creative delivers to screen

> Create a low-budget test campaign in SSP targeting this inventory. Confirm the creative appears on screen within 15 minutes.

**→ YES — creative delivered and visible:** ✅ Phase 5 complete
**→ NO — filler still showing:**
Run [[Playbook-Programmatic-Delivery-Failure]] before sign-off.

**Phase 5 Gate: Inventory mapped, resolution matched, filler set, test creative delivered?**

---

## Sign-Off Checklist

Complete this before handing the site to the client.

| Item | Status |
|------|--------|
| All devices Online in CMS | ☐ |
| Correct content playing on all screens | ☐ |
| Content at correct resolution / full screen | ☐ |
| Playlog recording confirmed | ☐ |
| Default Playlist populated | ☐ |
| SSP inventory mapped (if applicable) | ☐ |
| Test campaign delivered (if applicable) | ☐ |
| Client shown how to access CMS dashboard | ☐ |
| Support contact details shared with client | ☐ |

**All items checked → Site is live. Handoff complete.**

---

## Escalation Criteria

| Condition | Escalate To |
|-----------|------------|
| Device will not register after 3 attempts | L2 |
| Network cannot reach CMS despite IT involvement | L2 + DevOps |
| Content not syncing after 3+ republish attempts | L2 |
| Programmatic delivery fails after full config check | SSP partner + L2 |
| Site go-live must be delayed beyond 24 hours | Account Manager |

---

## Information to Collect Before Escalating

```
Site Name / Network Name:
Number of Devices:
OS + LMX App Version:
Phase where issue occurred (1/2/3/4/5):
Specific step that failed:
CMS URL reachable from site? (yes/no):
Device registration result: (paired / error / no code):
Content sync status: (synced / not synced):
Error messages (screenshots):
Site IT contact name and any changes they made:
```

---

## Related Notes

- [[Create-a-Network]]
- [[Create-a-Location]]
- [[Create-a-Device]]
- [[How-to-Add-Remove-Content-Default-Playlist]]
- [[Playlist-Creation]]
- [[How-to-Schedule-Content]]
- [[Firewall-and-Network-Requirements]]
- [[MW-Content-System-Requirements]]
- [[Heartbeat-Mechanism]]
- [[Pair-LMX-Inventory-to-Device]]
- [[Programmatic-Resolution-Mismatch]]
- [[Playbook-Device-Offline-Investigation]]
- [[Playbook-Content-Not-Playing-Investigation]]
- [[Playbook-Programmatic-Delivery-Failure]]
