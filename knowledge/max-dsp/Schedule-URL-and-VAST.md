---
tags: [max-dsp, vast, url, programmatic, scheduling]
category: max-dsp
source: How+to+Schedule+URL+&+Google+IMA(VAST).doc
---

# Schedule URL & Google IMA (VAST)

## Overview

Schedule dynamic web-based content (URLs) or programmatic ads (VAST/Google IMA) directly from the CMS.

## Steps

1. Go to **Schedule Content** on the dashboard
2. Select **Network** and **Location**
3. Click **Create** (top right)
4. Select **Widget**
5. Select either **VAST** or **URL**

---

## URL Scheduling

1. Fill in the **URL Name** (appears in Schedule Content dashboard)
2. Paste the **URL link** in the URL box
3. Save and select for content approval

---

## VAST (Google IMA) Scheduling

1. Select **Filler Content** — plays if the VAST link does not trigger
2. Fill in the **content name**
3. Select **Environment**:

| Environment | Configuration |
|-------------|--------------|
| **Live Environment** | Enter **LMX ID Deal** and **LMX Inventory ID** (Reference ID / UUID) |
| **Custom Environment** | Enter the **VAST Tag URL** directly |

4. Save the configuration

---

## Filler Content

Always configure filler content — it plays if the VAST link:
- Does not trigger
- Returns no fill
- Has connectivity issues

## Platform Requirements for VAST

VAST requires modern OS/WebView:
- **Windows 10/11** — Full support
- **Android 11+** — Full support (WebView v100+)
- **LG webOS** — Limited (custom player required)
- **Android 10 and below** — Not supported

See [[Device-Platform-Technical-Requirements]] for full programmatic compatibility matrix.

## Related Notes

- [[Device-Platform-Technical-Requirements]]
- [[Schedule-Place-Exchange-Widget]]
- [[Schedule-Hivestack-Widget]]
- [[Storage-Overview]]
- [[How-to-Schedule-Content]]
