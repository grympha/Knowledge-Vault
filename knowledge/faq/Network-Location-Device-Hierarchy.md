---
tags: [faq, network, location, device, hierarchy, cms-structure]
category: faq
---

# Network vs Location vs Device — Understanding the CMS Hierarchy

The LMX Content CMS uses a three-level hierarchy to organise screens. Understanding this structure is essential for correct content routing, user access control, and reporting.

## The Three Levels

```
Tenant
  └── Network
        └── Location
              └── Device (Screen / Player)
```

| Level | What It Is | Analogy |
|-------|-----------|---------|
| **Tenant** | Your organisation's CMS account | A company |
| **Network** | A grouping of screens under one operational or commercial unit | A branch or client |
| **Location** | A physical place within a network | A building or floor |
| **Device** | An individual screen/player registered in the CMS | A single TV or display |

## Network

A **Network** is the top-level grouping below your tenant. It controls:

- Which users have access to manage content and devices in that group
- Volume and brightness default settings
- Playlog sync interval
- Content routing for programmatic campaigns (SSP inventory maps to devices within a network)

**When to create a new Network:**
- A new client (each client should have their own network for isolation)
- A new geographic region with separate management
- A new operational zone with different access control requirements

**Example:** "Pavilion KL" is a network. "KLCC" is a separate network. Each has its own users, devices, and playlists.

See [[Create-a-Network]] for setup steps.

## Location

A **Location** is a physical address or zone within a Network. It controls:

- Geographic grouping of devices
- Time zone settings (affects schedule accuracy)
- Sub-grouping for reporting and targeting

**Location hierarchy:** Country → Region → Zone → Sub-zone (configurable depth)

**When to create a new Location:**
- A new floor, wing, or building within an existing Network
- A sub-zone that needs its own scheduling or time zone

**Example:** Within the "Pavilion KL" network: "Ground Floor Entrance", "Level 3 Atrium", "Basement Car Park" are separate locations.

See [[Create-a-Location]] for setup steps.

## Device

A **Device** is an individual physical screen or media player registered in the CMS. It:

- Receives its content from the playlist assigned at its Location
- Reports its online/offline status via the heartbeat mechanism
- Has its own playlog (play history)
- Can be individually targeted for content scheduling

**Each device must be assigned to exactly one Location.**

See [[Create-a-Device]] for setup steps.

## How Content Flows Through the Hierarchy

```
Playlist (content + schedule)
    ↓ Published to
Network → Location → Device
    ↓ Downloaded by
LMX Player App → Displayed on Screen
```

A playlist is published to a network and location. All devices within that location receive the playlist. For programmatic delivery, SSP inventory is mapped to specific devices within a network — see [[Pair-LMX-Inventory-to-Device]].

## Common Mistakes

| Mistake | Effect | Fix |
|---------|--------|-----|
| All devices in one network with one location and one playlist | Campaign published for one screen plays on all screens | Create separate networks/locations per client site |
| Wrong time zone on Location | Schedules run at wrong local time | Edit Location → set correct time zone |
| Device registered to wrong location | Wrong content plays on screen | Remap device — see [[Device-Mapping-Issue-Remap]] |
| SSP inventory mapped to wrong device | Wrong campaign on wrong screen | Update LMX Integration mapping — [[Pair-LMX-Inventory-to-Device]] |

## Access Control and the Hierarchy

User roles are scoped to the Network level. A **Project Admin** can only manage devices within the networks they are assigned to. A **Tenant Admin** can access all networks.

| Role | Network Access |
|------|---------------|
| Tenant Admin | All networks |
| Project Admin | Assigned networks only |
| Content Creator / Approver | Assigned networks only |
| Media Partner / Monitor | View only |

See [[User-Roles-and-Permissions]] for full role definitions.

## Related Notes

- [[Create-a-Network]]
- [[Create-a-Location]]
- [[Create-a-Device]]
- [[User-Roles-and-Permissions]]
- [[Pair-LMX-Inventory-to-Device]]
- [[Device-Mapping-Issue-Remap]]
- [[Pull-To-Content-Guide]]
