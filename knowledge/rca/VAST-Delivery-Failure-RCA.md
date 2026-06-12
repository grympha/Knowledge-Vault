---
tags: [rca, vast, programmatic, max-dsp, delivery-failure, root-cause]
category: rca
---

# RCA — VAST / Programmatic Ad Delivery Failure

This document identifies root causes behind VAST ads and programmatic campaign creatives failing to deliver or render on LMX Content player devices.

## Root Causes

### 1. Resolution Mismatch Between SSP Inventory and CMS Player
- **Cause:** The resolution configured in SSP inventory does not match the actual output resolution of the CMS player
- **Effect:** Player receives a creative sized for a different resolution; renders incorrectly, partially, or shows black
- **Example:** SSP inventory set to 1920×1080; CMS player outputs 768×320 via LED sending card → creative does not render
- **Fix:** Always verify player output resolution, not LED panel specs — see [[Programmatic-Resolution-Mismatch]]

### 2. Device Platform Does Not Support VAST
- **Cause:** Device OS or platform lacks VAST parsing capability without a custom player
- **Effect:** VAST tag received but cannot be parsed; creative not rendered; filler content plays
- **Platform matrix:**
  - ✅ Windows 10/11 — full VAST support
  - ✅ Android 11+ — full VAST support (WebView 120+)
  - ⚠️ LG webOS — requires custom VAST player
  - ❌ Android 10 and below — not supported
  - ⚠️ Samsung Tizen — requires SDK-based integration
- **Reference:** [[Device-Platform-Technical-Requirements]]

### 3. WebView Version Outdated on Android
- **Cause:** Android WebView (used to render VAST XML and HTML creatives) is below the required version
- **Effect:** VAST tag cannot be parsed; creative fails silently; filler triggered
- **Minimum version:** WebView 120+
- **Example:** Android device on WebView 90 cannot process modern VAST 4.0 tags

### 4. Network Blocking Ad Server URLs
- **Cause:** Venue or corporate firewall blocks outbound HTTPS requests to VAST ad server domains
- **Effect:** VAST tag fetched from SSP but creative media URL unreachable; no creative loads
- **Example:** Ad creative hosted on `ads.doubleclick.net`; venue firewall blocks Google ad network domains

### 5. VAST Tag Invalid or Malformed
- **Cause:** SSP generates a VAST XML tag with syntax errors, missing required fields, or expired media URLs
- **Effect:** VAST parser encounters an error and serves filler instead
- **Example:** Impression tracking URL in VAST tag contains an unescaped `&` character; XML parsing fails

### 6. Inventory Not Mapped to Device
- **Cause:** SSP inventory has not been linked to the corresponding LMX Content device
- **Effect:** Campaigns book against the inventory but Pull to Content cannot route creatives to the player
- **Example:** New device added to CMS but not paired in SSP → Pull to Content has no delivery target
- **Fix:** See [[Pair-LMX-Inventory-to-Device]]

### 7. Incorrect or Missing Date/Time on Device
- **Cause:** Device clock is wrong; VAST impression tracking relies on accurate timestamps
- **Effect:** Impression events fire with incorrect timestamps; campaign reporting is corrupted; some VAST servers reject pings with invalid timestamps
- **Fix:** Enable NTP auto-sync — see [[How-to-Set-Device-Time]]

### 8. Hardware Acceleration Disabled or Unavailable
- **Cause:** Device does not support or has disabled GPU-accelerated decoding required for VAST video rendering
- **Effect:** VAST video ad cannot be decoded in real time; creative drops or stutters
- **Example:** Virtual machine used as a player has no GPU assigned; VAST video decode fails

### 9. Filler Content Not Configured
- **Cause:** No filler content set for the SSP widget; when VAST delivery fails, there is nothing to fall back to
- **Effect:** Black screen during ad break instead of filler
- **Fix:** Always configure filler content when scheduling VAST or SSP widgets

### 10. Campaign Not Approved or Inactive in SSP
- **Cause:** Campaign status in SSP dashboard is pending, paused, or expired
- **Effect:** SSP does not serve any creative; Pull to Content receives empty response
- **Example:** Campaign approval pending on SSP side; LMX player receives no ad; filler plays instead

## Prevention

- Verify platform VAST compatibility before inventory onboarding — see [[Device-Platform-Technical-Requirements]]
- Always set SSP inventory resolution to match CMS player output (not LED panel)
- Keep Android WebView updated to 120+ on all Android players
- Configure filler content on all SSP and VAST widgets
- Whitelist ad server domains in venue firewalls — see [[Firewall-and-Network-Requirements]]
- Verify campaign status in SSP dashboard before launch

## Related Notes

- [[Programmatic-Resolution-Mismatch]]
- [[Device-Platform-Technical-Requirements]]
- [[Schedule-URL-and-VAST]]
- [[Pair-LMX-Inventory-to-Device]]
- [[Pull-To-Content-Guide]]
- [[Firewall-and-Network-Requirements]]
- [[How-to-Set-Device-Time]]
