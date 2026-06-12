---
tags: [customer-training, layout, setup, cms]
category: customer-training
source: Layout+Creation.doc
---

# Layout Creation

A **Layout** divides a digital signage screen into multiple sections (called **tags**), with each tag playing a different playlist. Ideal for showing video content, live news, promotions, or branding simultaneously on one screen.

## Concepts

- A **layout** = the total screen area of the display device
- Each **tag** (section) is linked to a specific playlist
- Layouts are assigned to locations and used as templates for rendering scheduled content

## Layout Scaling Methods

| Scaling Type | Description |
|--------------|-------------|
| **Percentage (%)** | Size as % of full screen. Responsive to different screen sizes |
| **Pixel (px)** | Fixed layout using exact pixel values. Best for known screen dimensions |

## Border Configuration (Optional)

When enabled:
- Define border position
- Set border width (thickness)
- Choose border color

## Tag Properties

| Field | Description |
|-------|-------------|
| Tag Name | Name for the screen section (e.g., Main Video, Footer Ticker) |
| Playlist | Assign a playlist to this tag |
| Left / Top | X and Y position relative to top-left of screen |
| Width / Height | Dimensions (in % or px) |
| Description | Optional explanation of the tag's purpose |

> Each tag must be linked to a playlist for the layout to function properly.

## How to Create a Layout

1. Navigate to **Setup → Layout**
2. Click **Create Layout**
3. Fill in:

| Field | Required | Description |
|-------|----------|-------------|
| Layout Name | ✓ | Unique name (e.g., Split_Screen_KL) |
| Location | ✓ | Assign to an existing network location |
| Layout Scale Type | ✓ | Percentage or Pixel |
| Screen Type | ✓ | Target display resolution (e.g., 1920×1080) |
| Is Default Layout? | ✗ | Set as default for the location |
| Tags | ✓ | Add and configure tags (zones) |

4. Click **Add Tag**, define tag name/playlist/size/position
5. Click **Save**

## Custom Resolution Layouts

| Field | Description |
|-------|-------------|
| Resolution Width/Height | Overall screen size |
| Width/Height (per tag) | Dimensions for each tag's layout area |

## Related Notes

- [[Playlist-Creation]]
- [[How-to-Schedule-Content]]
- [[Create-a-Location]]
