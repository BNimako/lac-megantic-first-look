# Lac-Mégantic: a first look from public data

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BNimako/lac-megantic-first-look/blob/main/lac_megantic_first_look.ipynb)

I wanted to get a feel for the downtown Lac-Mégantic microgrid before working with any real project data, so I pulled together what is publicly available: building footprints from OpenStreetMap, two days of the hourly load Hydro-Québec shows on its live page, and ERA5 weather. This is a rough first look, not a model of the system. The last table in the notebook lists every input and whether it was measured, taken from a public source, or assumed by me.

![Measured days](outputs/measured_day.png)

## What's in the notebook

1. The buildings within 600 m of the rebuilt downtown, extruded into a simple LOD1 block model. I also checked whether the sports centre roof is big enough for the 1,700 panels Hydro-Québec says are on it.
2. The two days of measured load and solar I copied from Hydro-Québec's page, next to what the panels should have produced given the weather.
3. An estimate of what 800 kW of panels would give over 2025, using pvlib and ERA5.

## What I found

- Over the 48 hours I have (20–21 and 22–23 December), the town centre used about 807 kW on average. The lowest hour was 659 kW and the highest 954 kW.
- The load hardly drops overnight. Between midnight and 5 am it averaged around 720 kW, compared with about 860 kW from 9 am to 5 pm. My guess is that most of the winter demand is heating and equipment that runs all the time, not people coming and going.
- The panels gave almost nothing on either day, 3 kWh and 0.2 kWh in total. That surprised me, because the weather data suggest a few hundred kW should have been possible around midday. It could be snow on the panels, or the array was off, or the page doesn't report all of the solar. I can't tell from public data, but the team's records would show it.
- OpenStreetMap doesn't have heights or storey counts for these buildings, so every block in the 3D model is an assumed two storeys. Proper heights would have to come from somewhere else, for example aerial LiDAR.

## Limits

- I used a 600 m circle around downtown because I don't have the real boundary of the roughly 30 buildings on the microgrid.
- Hydro-Québec's page only shows the last 24 hours, so I only have the two days I copied.
- The solar estimate ignores snow and shading, and the two-sided panels on the fire station. I assumed the tilt, direction and losses.
- There's no battery, no power flow and no per-building demand yet.

## Next steps

- A building-by-building demand estimate based on archetypes, the way the Tools4Cities hub does it, checked against the microgrid's measured history.
- The real list of microgrid buildings and their actual heights.
- Snow losses for the panels, then a simple battery model, then the network in pandapower.

## Running it

To run it, click the Colab badge above and choose *Runtime > Run all*. The notebook copies this repository to get the files in `data/`. If a file is missing it downloads it from the original source. `data/SOURCES.md` has the direct links if you prefer to download the files yourself.

Outputs, including an interactive 3D map (`outputs/lac_megantic_3d.html`), are saved to `outputs/`.

## Data and licences

- Buildings: © OpenStreetMap contributors, available under the Open Database Licence.
- Weather: [Open-Meteo](https://open-meteo.com) (CC BY 4.0), with ERA5 data generated using Copernicus Climate Change Service information.
- Microgrid measurements: [Hydro-Québec, real-time data from the microgrid](https://hydroquebec.com/microgrid-lac-megantic/data.html).
- System figures: [Hydro-Québec press release, July 2021](https://news.hydroquebec.com/news/press-releases/all-quebec/the-lac-megantic-microgrid-a-window-on-the-technologies-of-the-future.html) and the [microgrid tour page](https://hydroquebec.com/facility-tours/tours-general-public/lac-megantic-estrie.html).

This is an independent exercise and is not affiliated with Hydro-Québec or the Ville de Lac-Mégantic.
