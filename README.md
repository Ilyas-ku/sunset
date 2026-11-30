# Sunset after work — Europe, 21 December

Where in Europe can you leave work at 17:00 and still see the sun on the shortest day of the year?

**Live map:** https://ilyas-ku.github.io/sunset/

![Preview](preview.png)

Video (27 s, 1080p): sunrise, then sunset, across Europe on 21 December. Ten city clocks run in local time and stop at sunrise and sunset; in the evening each city also shows its sunrise time and hours of daylight: [sunset-europe-21-december.mp4](sunset-europe-21-december.mp4) (source: [video/final.html](video/final.html))

Chart: where you go to work and come home in daylight, and where December is sunniest: [commute-sunshine-chart.png](commute-sunshine-chart.png)

- Morning: land coloured by local sunrise time (coral = sun up before 9:00). Evening: by local sunset time (coral = sun sets after 17:00).
- The shadow shows where the sun has already set at the chosen UTC time.
- Frames show the moment it turns 9:00 and 17:00 in each time zone (UTC+4 → UTC+0).
- Scatter + bars: sunrise vs sunset per city, and mean December sunshine hours.
- The table lists sunrise, sunset and day length for 64 cities.

Method: NOAA solar equations for 21 Dec 2026, upper limb of the sun with refraction, flat horizon (accuracy about 1–2 minutes). Winter standard time. Borders: Natural Earth via `world-atlas` 50m. Sunshine hours: climate normals (mostly WMO 1991–2020) as compiled on Wikipedia.
