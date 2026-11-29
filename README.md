# Colorado 14er Afternoon Storm Timing

Hourly chance of rain on six Colorado 14er ranges in July and August, 2015–2024.

**Full write-up, charts and takeaways:** https://corbinoutdoors.com/colorado-14er-afternoon-storms/
**Plan a hike with the live forecast:** https://corbinoutdoors.com/tools/14er-start-time-calculator/

## Key finding

Averaged across the six ranges, measurable rain falls in about 6% of summer hours at 9 AM, 11% at noon and 19% at 3 PM. Rain is about 3.3 times as likely at 3 PM as at 9 AM, which supports the Colorado rule of being off the summit by noon.

## Files

| File | Contents |
|---|---|
| `storm-timing.csv` | One row per range and hour of day: range, lat, lon, grid elevation (m), hour (MDT, 0–23), % of hours with rain |
| `storm-timing.json` | The same data, one array of 24 hourly values per range |

## Ranges (one point each)

| Range | Reference peaks | Lat, Lon |
|---|---|---|
| Front Range | Grays & Torreys | 39.634, -105.818 |
| Tenmile & Mosquito | Quandary, Decalibron | 39.397, -106.106 |
| Sawatch | Elbert, Collegiates | 39.118, -106.445 |
| Elk Mountains | Maroon Bells, Capitol | 39.071, -106.989 |
| San Juans | Handies, Wetterhorn | 37.913, -107.504 |
| Sangre de Cristo | Crestones, Blanca | 37.967, -105.586 |

## Method

- **Source:** NASA POWER hourly `PRECTOTCORR` (corrected total precipitation), based on the MERRA-2 reanalysis, July 1 – August 31, 2015–2024 (620 days per range).
- **"Hour with rain":** at least 0.2 mm of precipitation in the hour.
- **Clock:** POWER's local solar time shifted one hour to Mountain Daylight Time.
- **Limits:** grid cells are roughly 50 km across, so this is a regional pattern, not one summit's weather. It measures precipitation, not lightning. The Elk Mountains point shows a weaker daily cycle, likely because its grid cell averages very different terrain.

## License and credit

Data and derived values: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit "Corbin Outdoors (corbinoutdoors.com)" with a link to https://corbinoutdoors.com/colorado-14er-afternoon-storms/.

These data were obtained from the NASA Langley Research Center (LaRC) POWER Project funded through the NASA Earth Science/Applied Science Program.
