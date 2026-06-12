---
tags: [troubleshooting, weather-widget, api, triggers]
category: troubleshooting
source: How+to+Schedule+Weather_Temperature+Trigger+Widgets.doc
---

# Weather Widget Troubleshooting

Common issues and fixes for Weather Trigger and Temperature Trigger widgets.

## Common Issues

| Issue | Cause | Fix |
|-------|-------|-----|
| **Delayed API Updates** | Weather data not refreshing in real-time | Reduce polling frequency; check API rate limits |
| **Incorrect Location Mapping** | API not detecting correct location | Verify location coordinates in widget settings |
| **API Rate Limits Exceeded** | Too many API requests | Increase polling interval; upgrade API plan |
| **Trigger Misconfiguration** | Incorrect parameter setup | Re-check and re-save trigger parameters |
| **Network Connectivity Issues** | Poor internet connection | Check device internet connection and firewall |
| **Cache Retention Problems** | Old weather data persisting | Clear cache; check cache expiry settings |
| **Unsupported Weather Conditions** | API missing specific weather types | Review API documentation for available conditions |
| **Time Zone Mismatch** | Triggers firing at wrong time | Verify correct time zone in widget and device settings |

## API Registration

- **Weather/Temperature Trigger API:** [OpenWeatherMap](https://openweathermap.org/api)
- **Weather Update Widget API:** [WeatherAPI.com](https://www.weatherapi.com/)

## Related Notes

- [[Schedule-Weather-Temperature-Triggers]]
