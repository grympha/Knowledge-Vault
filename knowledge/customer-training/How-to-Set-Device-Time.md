---
tags: [customer-training, device-management, device-time, scheduling]
category: customer-training
source: How+to+Set+Device+Time.doc
---

# How to Set Device Time

Set the correct Device Time in the CMS to enable automatic device startup and shutdown. Correct device time ensures screens power on and off at scheduled hours, improving stability and reducing manual intervention.

## For New Device Creation

1. Navigate to **Device Manager**
2. Click **Add Device**
3. In the creation form, go to the **Screen/User** section
4. Locate **Device Time** settings
5. Set the desired **Start Time** and **Close Time**
6. Save the configuration

## For Existing Devices

1. Go to **Device Manager**
2. Locate the device → click the **Edit** icon (Action column)
3. Find the **Screen/User** section
4. Update **Device Time** with preferred startup and shutdown times
5. Save changes

## Why Device Time Matters

- Incorrect system time can cause devices to appear **offline** in the CMS even while playing content — see [[Devices-Offline-but-Playing-Content]]
- Accurate time is mandatory for VAST impression tracking and scheduling accuracy — see [[Heartbeat-Mechanism]]
- Auto Boot / Shutdown relies on correct device time — see [[Auto-Boot-Shutdown-Configuration]]

## Related Notes

- [[Create-a-Device]]
- [[Auto-Boot-Shutdown-Configuration]]
- [[Devices-Offline-but-Playing-Content]]
- [[Heartbeat-Mechanism]]
