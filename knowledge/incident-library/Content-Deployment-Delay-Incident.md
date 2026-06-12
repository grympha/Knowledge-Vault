---
tags: [incident-library, content-sync, deployment, campaign-launch]
category: incident-library
---

# Incident — Content Deployment Delay: Campaign Not Live at Go-Live Time

**Severity:** High
**Impact:** Scheduled campaign content not appearing on screens at the confirmed go-live time

## Incident Summary

A campaign is scheduled and published in CMS for a specific start time. At the go-live moment, affected screens continue displaying previous content or the Default Playlist instead of the new campaign. Operators and clients observing the screens report the campaign is not running.

## Common Triggers

| Trigger | Description |
|---------|-------------|
| Content published too close to go-live | Insufficient sync time for large files to download |
| Publish step missed | Operator added content to playlist but did not click Publish |
| Slow or congested network at venue | Large file download throttled; sync incomplete at go-live |
| Incorrect schedule start date/time | Time zone mismatch or off-by-one date entry |
| Device offline at go-live | Device was offline during sync window; content not downloaded |
| Sync interval too long | Network-level sync interval delayed content refresh beyond go-live |

## Diagnosis Steps

### Step 1 — Confirm Publish Status in CMS
1. Log into CMS → navigate to the affected playlist
2. Verify the campaign content is in the playlist and status shows **Published**
3. If not published → publish immediately; allow sync time

### Step 2 — Check Device Online Status
1. CMS dashboard → locate affected devices
2. Confirm devices are **Online**
3. If offline → see [[Content-Sync-Failure-RCA]] and [[Device-Offline-Heartbeat-RCA]]

### Step 3 — Check Schedule Configuration
1. Open the schedule in CMS
2. Verify:
   - Start date and time are correct (check time zone)
   - Day preferences include the current day
   - Daypart timing covers the current hour
   - Spot settings are not set to a value that blocks play

### Step 4 — Verify Content on Device
1. Remote into the device via [[AnyDesk-Remote-Access]]
2. Check the LMX app's local content library for the expected files
3. If files not present → content not downloaded; check network at venue

### Step 5 — Force Sync
1. From CMS dashboard → select affected device(s)
2. Trigger a manual sync or republish the playlist
3. Monitor device status for sync confirmation

## Resolution Actions

| Scenario | Action |
|---------|--------|
| Publish missed | Publish playlist immediately; allow 10–30 min for sync |
| Files not on device | Verify network; reduce file size if bandwidth-constrained; republish |
| Time zone error | Correct schedule start time; republish |
| Device offline | Restore connectivity; device will sync on reconnect |
| Sync interval too long | Reduce network sync interval in Network settings |

## Post-Incident Actions

1. Confirm content is live on screens before closing incident
2. Capture the delay duration for client communication
3. Document the root cause for the processing report

## Prevention

- Publish content minimum **24 hours before go-live** to allow full sync
- Run a test deployment on a pilot device before the campaign launch
- Use the pre-go-live checklist in [[Pull-To-Content-Guide]] for programmatic campaigns
- Set sync interval ≤ 15 minutes for time-sensitive campaigns
- Schedule a "dry run" review 1 hour before go-live

## Related Notes

- [[Content-Not-Syncing]]
- [[Content-Sync-Failure-RCA]]
- [[Content-Scheduling-Best-Practices]]
- [[How-to-Schedule-Content]]
- [[Auto-Sync-Explained]]
- [[AnyDesk-Remote-Access]]
