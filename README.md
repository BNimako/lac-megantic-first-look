# Lac-Mégantic: a first look from public data

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BNimako/lac-megantic-first-look/blob/main/lac_megantic_first_look.ipynb)

I put this notebook together to get a feel for the downtown Lac-Mégantic microgrid using only public data. It is a sketch, not a model of the real system. Every input is tagged as measured, public or assumed, and the notebook ends with a table of where each one comes from.

![Measured days](outputs/measured_day.png)

## What it does

1. **Buildings.** It takes the building footprints within 600 m of the rebuilt downtown from OpenStreetMap and extrudes them into a simple block model (LOD1). It uses the height or number of storeys where OpenStreetMap has them, and assumes two storeys where it does not. It also checks whether the sports centre roof is big enough for the 1,700 panels said to be on it.
2. **Measured days.** Hydro-Québec publishes the last 24 hours of the microgrid on a live page. I copied two 24-hour windows by hand and compare the measured solar output with what the panels should have produced given the weather.
3. **A year of solar.** It estimates the output of an 800 kW array from 2025 ERA5 weather with pvlib, then compares a winter week with a summer week, and each month with the measured winter load.

## What I found

- Over the 48 hours I captured (20–21 and 22–23 December), the town centre drew about 807 kW on average, between 659 and 954 kW.
- The load barely drops at night: about 720 kW between midnight and 5 am, against about 860 kW from 9 am to 5 pm. Most of the winter demand seems to come from heating and constant loads rather than opening hours.

## Limits

- The study area is a circle around downtown, not the real boundary of the roughly 30 buildings on the microgrid.
- The live page shows only the last 24 hours, so the measured data covers two winter days.
- The solar estimate ignores snow, shading and the two-sided panels on the fire station. Tilt, direction and losses are assumed.
- There is no battery dispatch, no power flow and no building-by-building demand yet.

## Next steps

- Use the real building list and boundary.
- Add snow losses, then a simple battery dispatch, then the network in pandapower.
- Estimate demand by building from archetypes, as the Tools4Cities hub does.

## Running it

Click the Colab badge above and choose *Runtime > Run all*. The notebook copies this repository to get the files in `data/`. If a file is missing it downloads it from the original source. `data/SOURCES.md` has the direct links if you prefer to download the files yourself.

Outputs, including an interactive 3D map (`outputs/lac_megantic_3d.html`), are saved to `outputs/`.

## Data and licences

- Buildings: © OpenStreetMap contributors, available under the Open Database Licence.
- Weather: [Open-Meteo](https://open-meteo.com) (CC BY 4.0), with ERA5 data generated using Copernicus Climate Change Service information.
- Microgrid measurements: [Hydro-Québec, real-time data from the microgrid](https://hydroquebec.com/microgrid-lac-megantic/data.html).
- System figures: [Hydro-Québec press release, July 2021](https://news.hydroquebec.com/news/press-releases/all-quebec/the-lac-megantic-microgrid-a-window-on-the-technologies-of-the-future.html) and the [microgrid tour page](https://hydroquebec.com/facility-tours/tours-general-public/lac-megantic-estrie.html).

This is an independent exercise and is not affiliated with Hydro-Québec or the Ville de Lac-Mégantic.
