---
tags: [troubleshooting, sub-content, scheduling, network-config]
category: troubleshooting
source: Troubleshooting+-+Unable+to+add+sub-content.doc
---

# Unable to Add Sub-Content

**Ticket ID:** #11423

## Issue Description

Users are unable to add sub-content in the CMS while scheduling content.

**Error message:**
> "Maximum -1 sub contents allowed"

## Root Cause

**Network Start & End Time Conflict:** If the network Start Time and End Time are set to the **same value**, the system does not allow sub-content to be added.

The sub-content option is linked to the network start/end time and the playlist duration. When these are identical, the system calculates zero available duration — blocking sub-content.

## Resolution

### Immediate Fix

Adjust the network **Start Time** and **End Time** so they are different, and ensure proper playlist duration is set.

Steps:
1. Go to **Setup → Network**
2. Edit the affected network
3. Verify **Start Time** and **End Time** are not identical
4. Save changes
5. Return to scheduling and retry adding sub-content

### Long-Term Action

Review CMS configurations to prevent similar conflicts. Update documentation for network time settings to flag this requirement.

## Related Notes

- [[Create-a-Network]]
- [[How-to-Schedule-Content]]
- [[Playlist-Management]]
