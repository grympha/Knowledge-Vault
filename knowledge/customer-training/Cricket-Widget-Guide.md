---
tags: [customer-training, cricket-widget, live-scores, goalserve]
category: customer-training
source: Cricket+Widget+Guide.doc
---

# Cricket Widget Guide

The Cricket Widget displays live cricket scores and match schedules on the player using a valid **GoalServe API key**.

## Getting a GoalServe API Key

1. Go to the [GoalServe website](https://www.goalserve.com/) and register an account
2. Log in and follow instructions to generate your cricket API key
3. Once the API key is validated, live cricket scores display automatically on the player

## Scheduling the Cricket Widget

### Step 1 — Navigate to the Widget

Go to **Storage → Widgets** → select the **"CRICKET"** widget → click **"Schedule content"**

### Step 2 — Enter the API Key

- Input the valid GoalServe API key
- Click **Search** to validate

### Step 3 — Select League and Match

- Once the API key is verified, **League** and **Match** selection options become available
- Select a **League** from the dropdown
- The system displays matches for that league
- Select a specific match — live updates will show during broadcast

> **Note:** No updates will show if the match has not started yet.

## Optional Display Settings

### Upcoming Matches Info

Set the number of upcoming matches to display on the player (e.g., input `3` → shows 3 upcoming matches).

If no upcoming matches exist, the widget displays: *"Upcoming match list not found under the selected league."*

### Points Table Info

Enables a page showing team standings in a table format.

### Loop Duration

`Loop_sec` — sets the loop duration between the different info pages (matches, points table, etc.)

### Custom Sponsor

Sets a sponsor logo displayed at the bottom of the statistics page.

## Related Notes

- [[Schedule-Weather-Temperature-Triggers]]
- [[How-to-Schedule-Content]]
- [[Storage-Overview]]
