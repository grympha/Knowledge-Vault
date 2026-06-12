---
tags: [support-playbook, programmatic, vast, ssp, place-exchange, hivestack, troubleshooting]
category: support-playbooks
---

# Support Playbook — Programmatic Delivery Failure Investigation

**Use this playbook when:** A screen running programmatic campaigns (VAST, Place Exchange, Hivestack, DV360) is not serving paid creative — filler content is playing, or the screen is blank where an ad should appear.
**Optimised for:** Support engineers and AI-guided first response.
**Average resolution time:** 10–25 minutes for configuration issues; escalate SSP-side failures immediately.

---

## Step 0 — Collect Before Starting

| Required | How to Get |
|---------|-----------|
| Device name, OS, LMX app version | CMS → Devices Manager |
| SSP partner(s) | Ask operator: Place Exchange / Hivestack / VAST tag / DV360 |
| What is on screen right now? | Filler content / black screen / wrong creative |
| SSP campaign name and ID | SSP dashboard |
| SSP inventory name and configured resolution | SSP dashboard → Inventory settings |
| CMS player output resolution | CMS device profile or via AnyDesk → display settings |
| When did delivery stop? | Approximate timestamp |
| Has this screen ever delivered correctly? | Ask operator |
| Is filler content configured for the SSP widget? | CMS → playlist → SSP widget settings |

---

## Branch Select — What is currently on screen?

**→ BLACK SCREEN (no content at all):**
A black screen during a programmatic slot indicates filler is also missing. Two problems: programmatic failure AND no filler.
First: check filler config in the SSP widget settings (CMS → playlist → edit SSP widget → Filler Content).
Then continue through **[BRANCH A]**.

**→ FILLER CONTENT playing in the programmatic slot:**
Expected fallback behaviour. The SSP widget is active but no creative is being delivered.
Go to **[BRANCH A — No Creative Delivery](#branch-a--no-creative-delivery)**

**→ WRONG CREATIVE on screen (different brand or campaign):**
Go to **[BRANCH D — Wrong Creative](#branch-d--wrong-creative)**

**→ CREATIVE APPEARS BUT IS INCORRECTLY SIZED (partial, cropped, or scaled wrong):**
Go to **[BRANCH B — Resolution Mismatch](#branch-b--resolution-mismatch)**

---

## BRANCH A — No Creative Delivery

### A1 — Is the SSP campaign active and approved in the SSP dashboard?

> Log into the SSP (Place Exchange / Hivestack / relevant DSP). Check campaign status.

**→ NO — campaign is Pending, Paused, or Expired:**
Action in SSP:
- Pending → approve the campaign
- Paused → activate
- Expired → extend the campaign end date or create a new flight

✅ **RESOLVED** once campaign is active. Monitor for delivery within 15 minutes.

**→ YES — campaign is Active and Approved:**
Go to **[A2]**

---

### A2 — Is the SSP inventory mapped to the correct CMS device?

> CMS → Devices Manager → select device → LMX Integration tab.
> Verify the correct billboard/inventory is linked to this device.

**→ NO — not mapped, or mapped to wrong device:**
1. Map the SSP inventory to the correct CMS device
2. Select the correct playlist to receive programmatic content
3. Save

✅ **RESOLVED** once mapped. Monitor for delivery within 15 minutes.
See [[Pair-LMX-Inventory-to-Device]] for step-by-step.

**→ YES — inventory is correctly mapped:**
Go to **[A3]**

---

### A3 — Does the device platform support VAST/programmatic delivery?

> This is a hard platform compatibility check. Some platforms cannot deliver VAST without additional setup.

| Platform | VAST Support | Action if Selected |
|----------|-------------|-------------------|
| Windows 10/11 | ✅ Full | Continue to A4 |
| Android 11+ (WebView 120+) | ✅ Full | Continue to A4 |
| Android 10 or below | ❌ Not supported | Hardware must be upgraded — escalate |
| LG webOS | ⚠️ Custom player required | Escalate — no setup guide exists yet |
| Samsung Tizen | ⚠️ SDK required | Escalate |
| BrightSign | ❌ Not supported for VAST | Escalate |

Reference: [[Device-Platform-Technical-Requirements]]

**→ Platform is NOT supported or requires custom setup:**
🔺 **ESCALATE** with device platform and SSP partner details. Do not attempt further config steps.

**→ Platform IS supported (Windows 10/11 or Android 11+):**
Go to **[A4]**

---

### A4 — Does the SSP inventory resolution exactly match the CMS player output resolution?

> This is the most common cause of programmatic failures. The resolution must match exactly — not approximately.
> **Critical:** For LED screens, use the player output resolution, NOT the LED panel resolution.

| Check | How to Verify |
|-------|--------------|
| CMS player output resolution | AnyDesk → display settings on device; or CMS device profile |
| SSP inventory resolution | SSP dashboard → Inventory → edit inventory → resolution field |
| LED sending card output | Verify from player display settings, not LED panel spec sheet |

**→ NO — resolutions do not match:**
1. Update the SSP inventory resolution to exactly match the CMS player output
2. Save in SSP
3. Monitor for delivery

✅ **RESOLVED** once resolution is corrected. See [[Programmatic-Resolution-Mismatch]].

**→ YES — resolutions match exactly:**
Go to **[A5]**

---

### A5 — Can the device reach the ad server URL from its current network?

> Open a browser on the device and attempt to access the ad server domain.
> Common ad server domains: `ads.doubleclick.net`, `securepubads.g.doubleclick.net`, Place Exchange / Hivestack API endpoints.

**→ NO — ad server URL is unreachable:**
The venue firewall is blocking programmatic ad server domains.
1. Ask on-site IT to whitelist the required ad server domains
2. See [[Firewall-and-Network-Requirements]] for guidance
3. Test again after whitelist is applied

✅ **RESOLVED** if ad server becomes reachable.

**→ YES — ad server is reachable:**
Go to **[A6]**

> RCA reference: [[VAST-Delivery-Failure-RCA]] — Root Cause #4

---

### A6 — For Android devices: Is Android WebView version 120 or above?

> Android: Settings → Apps → Android System WebView → version number.
> WebView below 120 cannot parse modern VAST 4.x tags or render HTML5 creatives.

**→ NO — WebView is below version 120:**
1. Open Google Play Store → search "Android System WebView" → Update
2. If Play Store is not available, sideload the latest WebView APK
3. Restart device and test

✅ **RESOLVED** if creative delivers after WebView update.

**→ YES — WebView is 120+ or this is a Windows device:**
Go to **[A7]**

> RCA reference: [[VAST-Delivery-Failure-RCA]] — Root Cause #3

---

### A7 — Is the device date and time correct?

> VAST impression tracking relies on accurate timestamps. Some VAST servers reject pings with timestamps more than 2 minutes off real time.

**→ NO — device clock is wrong:**
1. Enable "Set time automatically" (NTP)
2. Reboot device
3. Test programmatic delivery

✅ **RESOLVED** if delivery resumes.

**→ YES — device clock is correct:**
Go to **[A8]**

> RCA reference: [[VAST-Delivery-Failure-RCA]] — Root Cause #7

---

### A8 — Is the VAST tag valid?

> If using a custom VAST tag URL (not Place Exchange/Hivestack native widget):
> 1. Copy the VAST tag URL
> 2. Validate using a VAST validator (e.g., Google's VAST Inspector)
> 3. Check for: syntax errors, expired media URLs, missing required fields

**→ NO — VAST tag is invalid or malformed:**
1. Regenerate the VAST tag from the SSP or DSP
2. Re-test in a VAST validator
3. Re-enter the valid tag in the CMS widget

✅ **RESOLVED** if creative delivers with valid tag.

**→ YES — VAST tag validates correctly:**
🔺 **ESCALATE TO SSP PARTNER** with the information below. The issue is on the SSP/DSP side.

> RCA reference: [[VAST-Delivery-Failure-RCA]] — Root Cause #5

---

## BRANCH B — Resolution Mismatch

### B1 — Verify the exact player output resolution

> Do not use LED panel specs, media owner documentation, or physical screen measurements.

1. Remote into device via AnyDesk
2. Check display settings: what resolution does the OS report as the active output?
3. Compare to the SSP inventory resolution configured in the SSP dashboard

**→ They do not match:**
Update SSP inventory resolution to match player output exactly.
See [[Programmatic-Resolution-Mismatch]] for full procedure.

**→ They match but creative is still malformed:**
The creative itself may be built at a different resolution than the tag reports.
🔺 **ESCALATE TO SSP/CREATIVE TEAM** with: player resolution screenshot, SSP inventory resolution, screenshot of malformed output.

---

## BRANCH C — Filler Not Configured (Black Screen During Ad Slot)

> When VAST delivery fails and no filler is set, the screen goes black during the ad break.

### C1 — Add filler content to the SSP widget

1. CMS → open the playlist containing the SSP widget
2. Edit the SSP widget (Place Exchange / Hivestack / VAST widget)
3. Set **Filler Content** to an approved image or video
4. Save and publish

✅ **RESOLVED** — screen will now show filler when ad delivery fails instead of black screen.
Then continue with [[BRANCH A]] to fix the underlying delivery failure.

> RCA reference: [[VAST-Delivery-Failure-RCA]] — Root Cause #9

---

## BRANCH D — Wrong Creative

> Wrong creative playing (different brand or campaign than expected).

### D1 — Check SSP campaign targeting

1. Log into SSP → verify which campaign is assigned to this inventory
2. Check if multiple campaigns are targeting the same inventory
3. Verify campaign priority and start/end dates

**→ Multiple campaigns conflict:**
Adjust campaign priorities or flight dates in the SSP.

**→ Correct campaign is assigned but wrong creative plays:**
1. Check creative asset in SSP campaign — is the correct file attached?
2. Check if creative was updated but old version is cached on device
3. Force-stop and restart LMX app to clear creative cache

🔺 **ESCALATE to SSP partner** if creative conflict persists after cache clear.

---

## Escalation Criteria

Escalate immediately if **any** of the following are true:

| Condition | Escalate To |
|-----------|------------|
| Device platform does not support VAST (Android 10-, LG webOS, Tizen) | L2 + Engineering |
| VAST tag validates correctly, ad server reachable, resolution matches — still no delivery | SSP partner technical support |
| SSP dashboard confirms campaign is active and serving to other placements | SSP partner |
| All inventory on one SSP partner has stopped delivering | SSP partner → treat as [[Programmatic-Service-Outage-Incident]] |
| Creative conflict cannot be resolved via campaign settings | SSP partner + Account Manager |
| Impression data is wrong in SSP reporting | SSP partner |

---

## Information to Collect Before Escalating

```
Device Name:
Device ID:
OS + Version:
LMX App Version:
WebView Version (Android only):
SSP Partner: (Place Exchange / Hivestack / VAST / DV360)
SSP Campaign Name + ID:
SSP Inventory Name + Configured Resolution:
CMS Player Output Resolution:
LED Screen? (yes/no): If yes, what is the player output resolution vs panel size?
Ad Server URL Reachable? (yes/no):
VAST Tag URL (if applicable):
VAST Validation Result:
Filler Content Configured? (yes/no):
Device Date/Time Correct? (yes/no):
When Did Delivery Stop:
Has This Screen Ever Delivered Successfully? (yes/no):
Steps Already Taken:
Screenshot of SSP Campaign Status:
Screenshot of CMS LMX Integration Tab:
```

---

## Related Notes

- [[VAST-Delivery-Failure-RCA]]
- [[Programmatic-Resolution-Mismatch]]
- [[Programmatic-Service-Outage-Incident]]
- [[Pair-LMX-Inventory-to-Device]]
- [[Pull-To-Content-Guide]]
- [[Schedule-Place-Exchange-Widget]]
- [[Schedule-Hivestack-Widget]]
- [[Schedule-URL-and-VAST]]
- [[Device-Platform-Technical-Requirements]]
- [[Firewall-and-Network-Requirements]]
- [[How-to-Set-Device-Time]]
- [[AnyDesk-Remote-Access]]
