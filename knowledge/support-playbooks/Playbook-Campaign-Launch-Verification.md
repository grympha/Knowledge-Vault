---
tags: [support-playbook, campaign-launch, verification, go-live, pre-launch]
category: support-playbooks
---

# Support Playbook — Campaign Launch Verification

**Use this playbook when:** A new campaign is scheduled to go live and must be verified before, during, and after launch.
**Optimised for:** Support engineers, CSMs, campaign managers, and AI-guided pre-launch checks.
**Use this for:** Standard content campaigns. For programmatic campaigns, run Phase 4 (Programmatic Gate) in addition.

---

## Overview

Campaign launch verification is time-boxed across four windows:

```
T−48h  → CMS Configuration Gate
T−24h  → Sync & Device Gate
T−2h   → Pre-Launch Final Check
T=0    → Launch Confirmation
T+1h   → Post-Launch Spot Check
```

**Each gate must pass before proceeding to the next.** If any gate fails, do not delay the fix — escalate immediately to preserve the launch window.

---

## Step 0 — Campaign Information Sheet

Complete this before starting any checks. Reference throughout the playbook.

```
Campaign Name:
Client / Brand:
Network(s):
Location(s):
Device(s):
Playlist Name:
Content File(s) + Format(s):
Campaign Start Date + Time (with time zone):
Campaign End Date + Time:
Daypart (if applicable):
Programmatic? (yes/no):
SSP Partner (if applicable):
SSP Inventory Name + Resolution:
Filler Content configured? (yes/no):
On-site contact name + phone:
Support engineer assigned:
```

---

## T−48 Hours — CMS Configuration Gate

Run these checks 48 hours before launch. This is the last point to fix content or scheduling issues without time pressure.

### 48h.1 — Is the content uploaded and approved in CMS?

> CMS → Storage → confirm all campaign files are present.
> CMS → Playlist → confirm all items have status "Approved" (not Pending or Rejected).

**→ YES — all approved:** ✅ Continue
**→ NO — pending or missing:**
1. Upload missing files
2. Submit for approval or approve directly if role allows
3. Do not proceed until all content is Approved

---

### 48h.2 — Are all content files in a supported format for the target device platform?

> Cross-check each file format against the device OS.

| Platform | Required Format |
|----------|----------------|
| Windows 10/11 | MP4 (recommended), MOV, WEBM |
| Android 11+ | MP4, MKV |
| LG webOS | MP4 only |
| BrightSign | MP4 only |

Reference: [[Supported-Content-Formats-and-Limits]]

**→ YES — all formats supported:** ✅ Continue
**→ NO — incompatible format found:**
Re-encode to MP4 H.264 immediately. Re-upload and re-approve. Do not proceed until corrected.

---

### 48h.3 — Is the playlist published with the correct schedule?

> CMS → Playlist → confirm Published status.
> CMS → Schedule → verify:

| Schedule Field | Expected |
|---------------|----------|
| Start date | Campaign start date |
| End date | Campaign end date |
| Day preferences | All campaign days included |
| Daypart | Campaign active hours (check AM/PM) |
| Spot value | Off / 0 unless intentionally set |
| Device assignment | Correct network and location |

**→ YES — schedule is correct and published:** ✅ Continue
**→ NO — error found:**
Correct and republish. Note that changes take 1–2 sync cycles to reach devices.

---

### 48h.4 — Is the Default Playlist populated?

> CMS → Setup → Default Playlist → confirm at least 1 image + 1 video are active.

**→ YES:** ✅ Continue
**→ NO:** Add fallback content now. An empty Default Playlist causes black screen when the campaign slot ends or fails.

---

### 48h.5 — Are all target devices Online in CMS?

> CMS → Dashboard → filter by target network → check online status of all campaign devices.

**→ YES — all Online:** ✅ Continue
**→ NO — one or more Offline:**
Run [[Playbook-Device-Offline-Investigation]] immediately.
All devices must be Online before the T−24h gate.

**T−48h Gate: Content approved, formats correct, playlist published, schedule correct, devices online?**
**→ ALL PASS:** Proceed. Flag any outstanding issues to Account Manager.
**→ ANY FAIL:** Resolve before T−24h or notify Account Manager of risk.

---

## T−24 Hours — Sync & Device Gate

By this point, content should have synced to all devices. Verify sync completeness.

### 24h.1 — Has content synced to all target devices?

> Access 2–3 target devices via AnyDesk or ADB.
> Confirm the campaign content files are present in the LMX local storage on each device.

**→ YES — files present on devices:** ✅ Continue
**→ NO — files not on some devices:**
1. Republish the playlist
2. Wait for 2 sync cycles
3. Check device storage space — see [[Storage-Exhaustion-RCA]]
4. Check network speed at affected sites

If files still missing after republish and sync: escalate to L2 immediately.

---

### 24h.2 — Does a visual spot-check confirm content is playing correctly?

> Via AnyDesk or on-site: is the correct content playing at the correct time?

**→ YES — content correct:** ✅ Continue
**→ NO — wrong content, black screen, or other issue:**
Run [[Playbook-Content-Not-Playing-Investigation]] immediately.
Must be resolved before T−2h gate.

---

### 24h.3 — For programmatic campaigns: Is SSP inventory mapped and resolution correct?

> SSP inventory → confirm resolution matches CMS player output.
> CMS → Device → LMX Integration → confirm inventory is mapped.

**→ YES:** ✅ Continue
**→ NO:** Fix mapping and/or resolution. See [[Pair-LMX-Inventory-to-Device]] and [[Programmatic-Resolution-Mismatch]].

---

### 24h.4 — Is the campaign status Active in the SSP (if applicable)?

> Log into SSP dashboard → verify campaign is Active and not pending approval.

**→ YES — Active:** ✅ Continue
**→ NO — Pending or Paused:** Activate/approve in SSP. Allow 30 minutes for SSP propagation.

**T−24h Gate: Content synced, visual check passed, SSP configured?**
**→ ALL PASS:** Set a reminder for T−2h check.
**→ ANY FAIL:** Escalate to L2 and notify Account Manager.

---

## T−2 Hours — Pre-Launch Final Check

This is the last checkpoint before launch. Everything must pass here.

### 2h.1 — Are all target devices Online in CMS right now?

> CMS → Dashboard → check each device status.

**→ YES — all Online:** ✅ Continue
**→ NO — any Offline:**
Run [[Playbook-Device-Offline-Investigation]].
If device cannot be brought Online within 1 hour, notify Account Manager — partial launch may be needed.

---

### 2h.2 — Is content playing correctly on screens right now?

> Via AnyDesk or on-site contact: confirm screens are showing content (default or existing campaign).

**→ YES:** ✅ Continue
**→ NO:** Run [[Playbook-Content-Not-Playing-Investigation]].

---

### 2h.3 — Is the campaign schedule set to activate at the correct time?

> Double-check start date and time against current time zone.
> Confirm: is it AM or PM? Is it in the correct time zone relative to the device's Location setting?

**→ YES — schedule verified:** ✅ Continue
**→ NO — schedule error found:** Correct immediately and republish. Allow 1 sync cycle to propagate.

---

### 2h.4 — Notify the on-site contact

1. Share the expected go-live time with the on-site contact
2. Confirm they will visually verify the screen at launch time
3. Confirm their phone number is available for real-time communication at launch

**T−2h Gate: All devices Online, content playing, schedule verified, on-site contact confirmed?**
**→ ALL PASS:** Stand by for launch.
**→ ANY FAIL:** Escalate immediately. Two hours is the minimum time to resolve most issues.

---

## T=0 — Launch Confirmation

At the exact campaign start time:

### L1 — Confirm campaign content is live on screens

> Via AnyDesk, on-site contact, or live monitoring — confirm the new campaign creative is displaying.

**→ YES — campaign content visible:** ✅ Launch confirmed. Document timestamp.

**→ NO — content not live at launch time:**

| What's on screen | Immediate action |
|-----------------|-----------------|
| Previous content / default | Republish → wait 1 sync cycle |
| Black screen | Run [[Playbook-Content-Not-Playing-Investigation]] |
| Wrong creative (programmatic) | Run [[Playbook-Programmatic-Delivery-Failure]] |

> If content is not live within 30 minutes of launch, escalate and notify Account Manager.
> Incident reference: [[Content-Deployment-Delay-Incident]]

---

### L2 — Notify client of go-live confirmation

Once campaign is visually confirmed on screen:
1. Send go-live confirmation to Account Manager and client
2. Include: timestamp, device(s) confirmed, screenshot if requested

---

## T+1 Hour — Post-Launch Spot Check

### P1 — Are all devices still Online?

> CMS dashboard → verify all campaign devices remain Online.

**→ YES:** ✅ Nominal
**→ NO:** Run [[Playbook-Device-Offline-Investigation]].

---

### P2 — Is playlog recording campaign plays?

> CMS → Device Playlog → filter to campaign content → confirm play events exist.

**→ YES — playlog entries present:** ✅ Campaign is recording.
**→ NO — no entries yet:**
Playlog uploads at the Network sync interval. Wait one more interval (up to 30 minutes).
If still no entries after 2 intervals: escalate to L2.

---

### P3 — For programmatic campaigns: Are impressions registering in SSP?

> SSP dashboard → campaign → Reporting → confirm impression count is incrementing.

**→ YES — impressions recording:** ✅ Programmatic delivery confirmed.
**→ NO — zero impressions:**
Impressions may be delayed by SSP reporting latency (up to 30 minutes).
If still zero after 1 hour: run [[Playbook-Programmatic-Delivery-Failure]].

**Post-Launch Spot Check: Devices online, playlog recording, SSP impressions (if applicable)?**
**→ ALL PASS:** Campaign is running normally. Close launch verification.

---

## Escalation Criteria

| Condition | Escalate To | Timing |
|-----------|------------|--------|
| Content not live 30+ minutes after launch | L2 + Account Manager | Immediately |
| 2+ devices offline at launch | L2 | Immediately |
| SSP zero impressions 1+ hour after launch | SSP partner + L2 | Within 1 hour of launch |
| Playlog empty after 2+ sync cycles post-launch | L2 | Within 2 hours of launch |
| Wrong content on screen at launch | L2 + Account Manager | Immediately |

---

## Information to Collect Before Escalating

```
Campaign Name + Client:
Target Devices (names/IDs):
Scheduled Go-Live Time + Time Zone:
Actual Time Issue Noticed:
What Is Currently on Screen:
Device Online Status at Time of Escalation:
Is Content Synced on Device? (yes/no):
Playlist Published? (yes/no):
Schedule Configuration (start date/time, daypart, spot):
Steps Already Taken:
SSP Campaign Status (if programmatic):
Playlog Entry Count:
Screenshot of Screen + CMS Dashboard:
On-Site Contact Name + Phone:
```

---

## Related Notes

- [[How-to-Schedule-Content]]
- [[Content-Scheduling-Best-Practices]]
- [[Content-Deployment-Delay-Incident]]
- [[Auto-Sync-Explained]]
- [[Proof-of-Play-Explained]]
- [[Playlogs-General-and-Device-Level]]
- [[Playbook-Device-Offline-Investigation]]
- [[Playbook-Content-Not-Playing-Investigation]]
- [[Playbook-Programmatic-Delivery-Failure]]
- [[Pair-LMX-Inventory-to-Device]]
- [[Programmatic-Resolution-Mismatch]]
- [[Supported-Content-Formats-and-Limits]]
