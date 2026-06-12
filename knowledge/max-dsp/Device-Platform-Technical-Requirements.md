---
tags: [max-dsp, faq, technical-requirements, programmatic, devices]
category: max-dsp
source: Device+&+Platform+Technical+Requirements.doc
---

# Device & Platform Technical Requirements

Use this as reference for device onboarding, procurement, troubleshooting, and client communication.

## 1. General Mandatory Requirements (All Platforms)

| Requirement | Details |
|-------------|---------|
| **Stable Internet Connection** | Min: 10 Mbps / Recommended: 20 Mbps+ (programmatic ads load from remote servers) |
| **Hardware Acceleration** | Must support MP4 H.264/H.265, HTML animations, Canvas/WebGL rendering |
| **Modern Browser Engine / WebView** | Required for VAST XML parsing, HTML ZIP rendering, URL-based creatives, DV360 ads |
| **Accurate Date & Time** | Critical for VAST impression tracking, scheduling accuracy, NTP auto-sync recommended |

## 2. Android TV & Media Players

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Android 11 | Android 11 or 12 |
| WebView | 120+ | - |
| RAM | 4 GB | 3–4 GB |
| Storage | 32 GB | 32 GB |
| CPU | Quad-core | Octa-core |
| GPU | Basic Mali / Adreno | Mali-G52 or better |

**Mandatory Features:** Auto-boot, auto-launch, RTC clock support, hardware decoding (H.264/H.265), stable WiFi or LAN

**Supported Formats:** ✔ VAST, ✔ DV360, ✔ Web URLs, ✔ HTML/ZIP, ✔ MP4

## 3. LG webOS (Signage Versions Only)

**Supported Versions:** webOS 4.1, webOS 6.0

**Limitations:**
- Heavy HTML may lag
- VAST not natively supported → requires custom player
- No Google WebView
- DV360 HTML5 creatives may partially fail

**Supported Formats:**
- ✔ Web URLs, ✔ Lightweight HTML, ✔ MP4
- ⚠ ZIP HTML (must be optimized & unzipped)
- ⚠ VAST (custom player required)
- ❌ DV360 complex creatives

## 4. Samsung Tizen (Smart Signage)

**Supported Versions:** Tizen 6.5, Tizen 7.0

**Limitations:**
- Slower browser engine vs Android
- VAST requires SDK-based integration
- DV360 support varies by creative type

**Supported Formats:**
- ✔ Basic HTML, ✔ MP4, ✔ Web URLs
- ⚠ ZIP HTML (limited), ⚠ VAST (via SDK)
- ⚠ DV360 (partial support)

## 5. Windows (10/11)

**Best performance across all platforms.**

**Supported Formats:** ✔ Full HTML, ✔ VAST, ✔ ZIP HTML, ✔ DV360, ✔ MP4 (1080p/4K)

## 6. Programmatic Compatibility Summary

| Platform | VAST | URL | HTML | ZIP | DV360 |
|----------|:----:|:---:|:----:|:---:|:-----:|
| Windows 10/11 | ✔ Full | ✔ | ✔ | ✔ | ✔ Full |
| Android 11+ | ✔ Full | ✔ | ✔ | ✔ | ✔ |
| Android 10 & below | ❌ | ❌ | ❌ | ✔ Limited | ❌ |
| LG webOS | ⚠ Limited | ✔ | ⚠ Lightweight | ⚠ Optimized | ❌ Partial |
| Samsung Tizen | ⚠ SDK | ✔ | ⚠ Limited | ⚠ Limited | ❌ Partial |

## 7. Procurement Recommendations

For **programmatic-heavy networks** (DV360, VAST):

| Priority | Device |
|----------|--------|
| **Priority 1** | Windows Player (Best Performance) |
| **Priority 2** | Android 11 / 12 Media Player |
| **Avoid** | Android 10 and below |

## Related Notes

- [[MW-Content-System-Requirements]]
- [[Schedule-URL-and-VAST]]
- [[Schedule-Place-Exchange-Widget]]
- [[Schedule-Hivestack-Widget]]
- [[Recommended-Windows-Devices]]
- [[Recommended-Android-Devices]]
