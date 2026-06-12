# LMX Knowledge Vault — Home

Welcome to the LMX Content Knowledge Base. Use the categories below to navigate all notes.

**Last updated:** 2026-06-12 | **Total notes:** 92

---

## Customer Training

Step-by-step guides for using the LMX Content / MW Content CMS platform.

### Platform Setup & Onboarding
- [[Dashboard-Overview]] — Dashboard panels, device status, storage, notifications
- [[Account-Creation-Info-for-CSMs]] — Info needed from CSMs to create a CMS account
- [[Create-a-Network]] — Create and configure a network
- [[Create-a-Location]] — Create locations and assign to networks
- [[Create-a-Device]] — Register, verify, and manage devices
- [[How-to-Create-a-User]] — Create users and assign roles
- [[Enable-MFA-Tenant-Level]] — Set up Multi-Factor Authentication (Google or Email)

### Content & Scheduling
- [[Playlist-Creation]] — Create playlists with types and settings
- [[Layout-Creation]] — Divide screens into multi-zone layouts
- [[How-to-Schedule-Content]] — Schedule content and publish to screens
- [[How-to-Add-Remove-Content-Default-Playlist]] — Manage the fallback Default Playlist
- [[Scheduling-Bundles]] — Schedule multiple content items at once
- [[Content-Scheduling-Best-Practices]] — Avoid black screen and sync failures; auto-sync limits
- [[How-to-Stream-YouTube-in-LMX]] — Stream YouTube live links via URL widget

### Storage Management
- [[How-to-Delete-Content-in-Storage]] — Safely delete unused storage content

### Device Management
- [[How-to-Delete-Inactive-Devices]] — Remove inactive devices from CMS
- [[How-to-Replace-a-Device]] — Step-by-step device replacement guide
- [[How-to-Set-Device-Time]] — Set startup/shutdown times for devices
- [[Auto-Boot-Shutdown-Configuration]] — Configure auto power on/off (Windows)

### Playlogs & Reporting
- [[How-to-Generate-Device-Playlog]] — Generate and download a device playlog
- [[How-to-Download-Playlogs-Inactive-Devices]] — Get playlogs from old/inactive devices

### App Installation
- [[Download-MW-Content-App]] — Download the MW Content player app
- [[Installation-Guide-Android-Windows]] — Install on Android and Windows
- [[Linux-Installation-Guide]] — Install on Ubuntu/Linux

### Widget Scheduling
- [[Schedule-Weather-Temperature-Triggers]] — Weather and temperature trigger widgets
- [[Cricket-Widget-Guide]] — Display live cricket scores via GoalServe API

### Remote Access & Debugging
- [[AnyDesk-Remote-Access]] — Set up AnyDesk unattended access for MW support
- [[ADB-Connect-to-Android-Devices]] — ADB from PC — USB, Wi-Fi, and Scrcpy
- [[ADB-Over-WiFi-Unrooted-Android-TV]] — ADB over Wi-Fi for unrooted Android TVs via Termux

### Recommended Hardware
- [[Recommended-Android-Devices]] — Recommended Android media players
- [[Recommended-Windows-Devices]] — Recommended Windows mini PCs
- [[Recommended-Linux-Devices]] — Recommended Linux devices
- [[Recommended-LG-webOS-Devices]] — Recommended LG webOS displays
- [[Recommended-BrightSign-Devices]] — Recommended BrightSign players

---

## FAQ

Reference guides for common platform questions.

- [[User-Roles-and-Permissions]] — All 6 roles and their permissions
- [[Network-Location-Device-Hierarchy]] — What networks, locations, and devices are and how they relate
- [[Playlogs-General-and-Device-Level]] — Accessing and exporting playlogs
- [[Proof-of-Play-Explained]] — How LMX records playback; generating PoP reports for clients
- [[Storage-Overview]] — Storage types, file formats, upload process
- [[Supported-Content-Formats-and-Limits]] — Supported file types, encoding specs, and size limits per platform
- [[Playlist-Management]] — Managing, approving, and scheduling playlists
- [[Playlist-Metrics]] — Understanding scheduled content metrics
- [[Placeholder-Feature]] — Reserve playlist slots before final content is ready
- [[Auto-Sync-Explained]] — How auto-sync works, what it handles, and what it does not
- [[Heartbeat-Mechanism]] — How CMS heartbeat and socket connections work
- [[Firewall-and-Network-Requirements]] — Ports, protocols, bandwidth, and firewall whitelist for IT teams
- [[Impact-of-Deleting-Devices]] — What happens when you delete a device
- [[MW-Content-System-Requirements]] — Supported OS, hardware, and media formats
- [[Playlog-Template-Options]] — Aggregate vs Daily Breakdown report types

---

## Troubleshooting

Guides for diagnosing and fixing common issues.

- [[Unable-to-Publish-Error]] — Fix for "Default Playlist" publish-blocking error
- [[Black-Screen-Logo-Issue]] — Causes and fixes for black screen / logo display
- [[Content-Not-Syncing]] — Step-by-step sync diagnostics for Windows and Android
- [[CMS-Platform-Stuck-on-Loading]] — Browser and network fixes for stuck CMS loading
- [[Android-APK-Troubleshooting]] — Android APK issues — crashes, freezes, sync failures
- [[Devices-Offline-but-Playing-Content]] — Device shows offline in CMS but content plays
- [[Device-Mapping-Issue-Remap]] — Fix devices mapped to wrong network/location
- [[Fluctuating-Device-Status]] — Why online/offline status flickers on dashboard
- [[Unable-to-Add-Sub-Content]] — "Maximum -1 sub contents" error fix
- [[Unable-to-Delete-Content]] — Content that won't delete — causes and fixes
- [[Missing-Playlog-Windows]] — Empty playlog details on Windows player
- [[Programmatic-Resolution-Mismatch]] — Pull to Content resolution fix for VAST campaigns
- [[Weather-Widget-Troubleshooting]] — Common weather widget API and config issues
- [[Linux-Installation-Troubleshooting]] — AppImage issues on Ubuntu 22/24

---

## RCA (Root Cause Analysis)

Post-incident analysis and root cause documentation.

- [[Publishing-Error-RCA]] — Root cause of the Default Playlist publish error
- [[Old-Content-Still-Playing-RCA]] — 10 root causes for old content persisting on screens
- [[Black-Screen-RCA]] — 11 root causes for black screen or logo displayed instead of content
- [[Device-Offline-Heartbeat-RCA]] — Root causes for devices showing offline in CMS dashboard
- [[Content-Sync-Failure-RCA]] — Root causes for new content failing to reach devices
- [[VAST-Delivery-Failure-RCA]] — Root causes for VAST and programmatic ad delivery failures
- [[Android-APK-Compatibility-RCA]] — Root causes for Android APK crashes and compatibility issues
- [[Storage-Exhaustion-RCA]] — Root causes for device and tenant storage limits being reached
- [[CMS-Authentication-RCA]] — Root causes for CMS login and authentication failures

---

## Incident Library

Documented incidents with timelines and resolutions.

- [[Default-Playlist-Missing-Content]] — Publishing blocked due to empty Default Playlist
- [[CMS-Platform-Downtime-Backend-Error]] — Backend server/MongoDB outage from Ping Server disk full
- [[Mass-Device-Offline-Incident]] — All or most devices on a network go offline simultaneously
- [[Content-Deployment-Delay-Incident]] — Campaign content not live at confirmed go-live time
- [[Platform-Login-Failure-Incident]] — Users unable to authenticate and access the CMS
- [[Programmatic-Service-Outage-Incident]] — SSP/VAST delivery fails; filler content plays instead
- [[Wrong-Content-Display-Incident]] — Incorrect creative or campaign playing on a screen

---

## SSP (Supply-Side Platform)

Programmatic ad serving via SSP integrations.

- [[Schedule-Place-Exchange-Widget]] — Configure and schedule Place Exchange SSP widget
- [[Schedule-Hivestack-Widget]] — Configure and schedule Hivestack SSP widget

---

## MAX DSP

Programmatic delivery, inventory management, and device technical requirements.

- [[Schedule-URL-and-VAST]] — Schedule URL-based content and VAST/Google IMA ads
- [[Pair-LMX-Inventory-to-Device]] — Link SSP billboard inventory to a CMS device
- [[Pull-To-Content-Guide]] — Full operational guide: workflow, setup, best practices, troubleshooting
- [[Device-Platform-Technical-Requirements]] — Programmatic compatibility by platform (VAST, DV360, HTML, ZIP)
- [[Programmatic-Resolution-Mismatch]] — Fix resolution mismatches for Pull to Content campaigns

---

## Support Playbooks

Decision-tree playbooks for support engineers. Each playbook uses Yes/No branching, links to RCA notes and incident library, and includes escalation criteria and required info collection templates.

- [[Playbook-Device-Offline-Investigation]] — Branch by scope (single/network-wide/platform-wide); covers time drift, app crash, VPN, firewall, storage, Ping Server
- [[Playbook-Content-Not-Playing-Investigation]] — Branch by symptom (black screen / old content / wrong content / wrong time); covers publish, schedule, format, sync, and device mapping
- [[Playbook-Programmatic-Delivery-Failure]] — Branch by screen state; covers SSP activation, inventory mapping, platform compatibility, resolution, WebView, VAST validation
- [[Playbook-New-Site-Go-Live-Verification]] — 5-phase gate checklist: CMS config → network → device registration → content verification → programmatic verification
- [[Playbook-Campaign-Launch-Verification]] — Time-boxed T−48h/T−24h/T−2h/T=0/T+1h gates for campaign launch; covers content approval, sync, schedule, playlog, and SSP impressions

---

## Quick Links

| I want to… | Go to |
|------------|-------|
| Add a new screen | [[Create-a-Device]] |
| Replace a device | [[How-to-Replace-a-Device]] |
| Schedule content | [[How-to-Schedule-Content]] |
| Fix publish error | [[Unable-to-Publish-Error]] |
| Fix black screen | [[Black-Screen-Logo-Issue]] |
| Export playlog report | [[Playlogs-General-and-Device-Level]] |
| Check VAST compatibility | [[Device-Platform-Technical-Requirements]] |
| Fix programmatic resolution | [[Programmatic-Resolution-Mismatch]] |
| Set up Place Exchange | [[Schedule-Place-Exchange-Widget]] |
| Set up Hivestack | [[Schedule-Hivestack-Widget]] |
| Pair inventory to device | [[Pair-LMX-Inventory-to-Device]] |
| Understand user roles | [[User-Roles-and-Permissions]] |
| Understand network hierarchy | [[Network-Location-Device-Hierarchy]] |
| Fix content not syncing | [[Content-Not-Syncing]] |
| Generate proof of play report | [[Proof-of-Play-Explained]] |
| Check firewall requirements | [[Firewall-and-Network-Requirements]] |
| Understand auto-sync | [[Auto-Sync-Explained]] |
| Check supported file formats | [[Supported-Content-Formats-and-Limits]] |
| Fix CMS login issue | [[CMS-Authentication-RCA]] |
| Delete unused content | [[How-to-Delete-Content-in-Storage]] |
| Install on Linux | [[Linux-Installation-Guide]] |
| Debug Android device | [[ADB-Connect-to-Android-Devices]] |
| Remote access device | [[AnyDesk-Remote-Access]] |
| Investigate device offline | [[Playbook-Device-Offline-Investigation]] |
| Investigate black screen / no content | [[Playbook-Content-Not-Playing-Investigation]] |
| Fix programmatic delivery failure | [[Playbook-Programmatic-Delivery-Failure]] |
| Verify a new site go-live | [[Playbook-New-Site-Go-Live-Verification]] |
| Verify a campaign launch | [[Playbook-Campaign-Launch-Verification]] |
