---
tags: [customer-training, device-management, replace-device, maintenance]
category: customer-training
source: Step+by+step+to+replace+devices+in+LMX+Content.doc
---

# How to Replace a Device in LMX Content

## Common Reasons to Replace a Device

- Hardware issues: faulty, unresponsive, or display/playback problems
- Device upgrade: newer hardware for better performance
- Relocation: device reassigned to a different site
- Security & compliance: old device doesn't meet current standards
- Operational cleanup: fixing naming, grouping, or misconfigured devices
- New screen onboarding: swapping hardware without changing campaign assignments

## Pre-Replacement Checklist

- [ ] Record current Device Name, Group, Network, Campaign, Location
- [ ] Note active playlists or scheduled campaigns
- [ ] Set old device status to **Inactive** or **Unassigned**
- [ ] Remove from campaign targeting if necessary
- [ ] Ensure new device is powered on, connected to internet, with LMX Player App installed
- [ ] Get verification code from the platform
- [ ] Confirm correct network/location for new device
- [ ] Match content assignments (campaigns, playlists, scheduling)

## Step-by-Step Instructions

### Step 1 — Download Playlogs from Old Device

1. Go to **Device Manager** in LMX Content
2. Select the old device
3. Navigate to **Playlogs / Logs**
4. Export/download all historical playlogs for audit

See [[How-to-Download-Playlogs-Inactive-Devices]]

### Step 2 — Create New Device Entry

1. Go to **Devices → Add Device**
2. Fill in: Device Name, Network & Location, screen time, and resolution

See [[Create-a-Device]]

### Step 3 — Install LMX Content App on New Device

Download and install the LMX Content Player App. Ensure internet connectivity.

See [[Installation-Guide-Android-Windows]]

### Step 4 — Enter Verification Code

1. Launch LMX app on the new device
2. Note the **verification code** displayed
3. In CMS → Device Manager → select the new device → copy the verification code
4. Enter code on the device to complete pairing

> Verification codes are **one-time use only**.

### Step 5 — Validate All Content

- Assign the correct playlist/campaign to the new device
- Confirm all media assets downloaded successfully
- Verify content starts playing correctly
- Check in CMS Device Monitoring:
  - Online status
  - Last heartbeat
  - Current playing file

## Related Notes

- [[Create-a-Device]]
- [[How-to-Download-Playlogs-Inactive-Devices]]
- [[Installation-Guide-Android-Windows]]
- [[Impact-of-Deleting-Devices]]
- [[Device-Mapping-Issue-Remap]]
