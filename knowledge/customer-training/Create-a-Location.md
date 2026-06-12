---
tags: [customer-training, location, setup, cms]
category: customer-training
source: Create+a+Location.doc
---

# Create a Location

A **Location** in MW Content represents where a device is deployed — a building, floor, zone, or screen group. Locations are linked under Networks.

## How to Create a Location

1. Navigate to: **Setup → Location**
2. Click **Create**
3. Fill in required fields
4. Click **Add**

## Fields Explained

| Field | Required | Description |
|-------|----------|-------------|
| Location Name | ✓ | e.g., KL_Lobby, Mall_Entrance_1 |
| Country | ✓ | Country where the screen is located |
| Region | ✓ | State, province, or city |
| Time Zone | ✓ | Ensures schedules play at correct local time |
| Zone Name | ✓ | Zone within region/building (e.g., Ground Floor) |
| Sub Zone Name | ✓ | Further breakdown (e.g., "North Entrance") |
| Tag | ✗ | Optional — for filtering/search |
| Description | ✗ | Optional notes |
| Status | ✓ | Keep checked to activate immediately |

## Usage Examples

| Scenario | Setup |
|----------|-------|
| Office HQ | Location: HQ_Lobby / Zone: Main Building / Subzone: Ground Floor |
| Retail Chain | One location per outlet, grouped under region/zone |
| Mall Deployment | Locations by floor and entrances for better targeting |

## Best Practices

- Use naming standard: `COUNTRY_REGION_ZONE_SUBZONE` (e.g., `MY_KL_TowerA_GroundFloor`)
- Always select correct Time Zone to avoid scheduling issues
- Group screens by logical areas that share the same content playlist
- Add descriptions for easier future reference

## Related Notes

- [[Create-a-Network]]
- [[Create-a-Device]]
- [[Playlist-Creation]]
