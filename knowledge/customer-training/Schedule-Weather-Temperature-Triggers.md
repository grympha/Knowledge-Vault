---
tags: [customer-training, weather-widget, triggers, api]
category: customer-training
source: How+to+Schedule+Weather_Temperature+Trigger+Widgets.doc
---

# Schedule Weather / Temperature Trigger Widgets

## Widget Types

### Weather Trigger
Activates content based on specific weather conditions:
- Rain
- Clear skies
- Cloudy or stormy weather

### Temperature Trigger
Activates content based on temperature thresholds:
- When temperature **exceeds** 30°C → show cold beverage ad
- When temperature **drops below** 15°C → show heater promotion

### Weather Update Widget
Displays **real-time weather information** on the screen (temperature, weather condition, location).

## Steps — Weather / Temperature Trigger

1. Login to CMS — `https://cms.movingwalls.com`
2. Go to **Storage Page** or **"Create"** in Scheduled Content
3. Go to the **Widget Tab** (top right)
4. Select the desired weather-based widget
5. On the Configuration Page:
   - Register for API: [OpenWeatherMap API](https://openweathermap.org/api)
   - Enter the **API Key** from OpenWeatherMap
   - Select the screen's location or desired address
6. Click **"Add Parameter"** → select preferred content for the widget type
   - Toggle **one content item as Default** (plays when no configured parameters are met or no connection is available)
7. Select the parameter (weather condition or temperature threshold)
8. Click **Save** to publish to the playlist
9. If widget was created from the playlist page → click **Publish** to push to the player

## Steps — Weather Update Widget

1. Follow steps 1–4 above
2. Register for API: [WeatherAPI.com](https://www.weatherapi.com/)
3. Enter the API Key in the **`api_key`** field
4. Set the **frequency of API polling** (lesser frequency = fewer API calls)
5. Select the screen location — the display will show current weather for that location
6. Save and publish

## Troubleshooting

See [[Weather-Widget-Troubleshooting]] for common issues.

## Related Notes

- [[Weather-Widget-Troubleshooting]]
- [[Storage-Overview]]
- [[How-to-Schedule-Content]]
