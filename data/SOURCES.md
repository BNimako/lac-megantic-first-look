# Data files

The notebook reads these files from this folder if they are here, and downloads them if they are not. To download them yourself, open each link in your browser and save the file under the name given.

## Microgrid measurements

Two 24-hour windows copied by hand from Hydro-Québec's [real-time data page](https://hydroquebec.com/microgrid-lac-megantic/data.html), in Montréal local time:

- `hq_microgrid_2026-12-21.csv`: captured at about 7 pm on 21 December 2026, covering 20 December 7 pm to 21 December 6 pm.
- `hq_microgrid_2026-12-23.csv`: captured at about 7:45 am on 23 December 2026, covering 22 December 8 am to 23 December 7 am.

The page shows only the last 24 hours and has no download. To add another day, copy its table into a new file named `hq_microgrid_YYYY-MM-DD.csv` with the same columns:

```
hour_start_local,main_grid_kw,solar_kw,battery_kw,consumption_kw
```

Write the hours in Montréal time, for example `2026-12-21 19:00`. If you add a day, the notebook downloads matching weather for it.

## Weather for 2025 (ERA5)

Save as `weather_era5_2025.csv`:

https://archive-api.open-meteo.com/v1/archive?latitude=45.57778&longitude=-70.885&start_date=2025-01-01&end_date=2025-12-31&hourly=temperature_2m,shortwave_radiation,direct_normal_irradiance,diffuse_radiation,wind_speed_10m&wind_speed_unit=ms&timezone=GMT&format=csv&models=era5

## Weather for the measured day

Save as `weather_recent_2026-12-20_2026-12-24.csv`:

https://api.open-meteo.com/v1/forecast?latitude=45.57778&longitude=-70.885&start_date=2026-12-20&end_date=2026-12-24&hourly=temperature_2m,shortwave_radiation,direct_normal_irradiance,diffuse_radiation,wind_speed_10m,cloud_cover,snowfall,snow_depth&wind_speed_unit=ms&timezone=GMT&format=csv

## Buildings

Save as `buildings.geojson`. Go to [overpass-turbo.eu](https://overpass-turbo.eu), paste this query, click *Run*, then *Export > GeoJSON > download*:

```
[out:json][timeout:60];
(
  way["building"](around:600,45.57778,-70.885);
  relation["building"](around:600,45.57778,-70.885);
);
out geom;
```

Building data © OpenStreetMap contributors, ODbL. Weather data from Open-Meteo (CC BY 4.0) and the Copernicus Climate Change Service.
