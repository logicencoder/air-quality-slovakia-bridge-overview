# Air Quality Slovakia

![Air Quality Slovakia overview with the national median index, stations and regions](assets/air-quality-slovakia-desktop.png)

A single pollution reading means little without the station, the time and the surrounding history. The Air Quality Slovakia brings the hourly readings of every station in Slovakia's national monitoring network into one board and one map, so residents, parents, runners and anyone curious about the air can see where the air is clean, where it is not and how that changed over the last hours and days. It runs on [logicencoder.com](https://logicencoder.com) and updates every hour, matching the cadence of the published data.

## Tech stack

| Layer | Technologies |
|---|---|
| Data collection | Python worker that polls the public SHMU data once an hour, plus the CAMS model forecast (Open-Meteo) and Sensor.Community citizen sensors |
| History | SQLite with one reading per station and hour, source revisions merged into the existing record |
| Delivery | REST ingest with an API key into a WordPress plugin written in PHP |
| Interface | JavaScript single-page board with eight views, Slovak and English |
| Map | SVG outline of Slovakia with region borders (Natural Earth, public domain) and an optional terrain layer |
| Charts | Lightweight in-house chart script |

## Overview: the current picture

The Overview view opens with five figures: how many of the 52 SHMU stations published an index this hour, the worst station with its pollutant, the share of stations in the two best classes, how many citizen sensors reported, and how fresh the data is. Below them the national median index is put into words against the 7-day and 30-day medians, for example "20 % below the 7-day median", with a recommendation for outdoor activity. A chart shows the hourly national median over 1 day to 30 days; hours in which fewer than half of the stations reported are left as gaps, never interpolated.

## Map: air quality in its place

![Air Quality Slovakia map with SHMU stations coloured by class on the outline of Slovakia, region borders, the highest readings named and citizen sensors as a separate layer](assets/air-quality-slovakia-map-desktop.png)

The Map view draws every SHMU station on the real outline of Slovakia with its region borders, coloured by its quality class, and names the stations with the highest readings now. A plain or terrain background can be chosen. Citizen sensors from Sensor.Community are an optional layer drawn as empty circles, so they are never mistaken for official stations.

## Stations

![Air Quality Slovakia station table with index, class, region, PM2.5, PM10, NO2, O3, SO2 and source time, with class and region filters](assets/air-quality-slovakia-stations-desktop.png)

The Stations view lists all 52 official stations for the latest published hour with the index, class, region and the concentrations of PM2.5, PM10, NO2, O3 and SO2 in micrograms per cubic metre, each with its source time. Chips filter by class or by region, and every column header sorts.

## Pollutants

![Air Quality Slovakia pollutants view for PM2.5 with the national mean against the WHO guideline, every station sorted highest first and the ten highest stations next to citizen sensor readings](assets/air-quality-slovakia-pollutants-desktop.png)

The Pollutants view takes one pollutant at a time: PM2.5, PM10, NO2, O3 or SO2. It shows how many stations measure it, how many have a 24-hour mean above the WHO guideline, the highest mean and the median station, then a bar for every station, highest first, against the guideline line. Stations with only the latest hour are drawn dimmed as indicative. Citizen sensor medians for PM2.5 and PM10 are shown beside them and never averaged with SHMU data.

## Forecast

![Air Quality Slovakia four-day CAMS forecast with daily maximum PM2.5, the hourly forecast for one region with European AQI bands and all regions compared by day](assets/air-quality-slovakia-forecast-desktop.png)

The Forecast view shows four days ahead from the CAMS model, one forecast point per region at its capital: the daily maximum PM2.5 with its European AQI band, an hourly curve for the chosen region and a table that compares the regions day by day. The model is drawn as a dashed violet line and labelled "a model, not a measurement" everywhere.

## History

![Air Quality Slovakia history with 7-day and 30-day medians, highest and lowest hour, the national median index over 30 days, daily medians, regions compared and the longest runs above a guideline value](assets/air-quality-slovakia-history-desktop.png)

History looks beyond the latest hour: the 7-day and 30-day medians, the highest and lowest hour, how many stations had runs above a guideline value and the longest one. Charts show the national median index over up to 30 days, the daily median of the last 14 days (days with fewer than 12 valid hours stay empty), the regions compared and the biggest changes against the same hour yesterday.

## Health and sources

The Health view turns the national class into a recommendation for the general public and for sensitive groups, and says who counts as sensitive. It describes outdoor air at official stations for one hour, not indoor air or personal exposure, and is general information, not medical advice. Sources & method lists every source with what it provides, what it is used for, how often it updates and its licence.

## Where the data comes from

All official figures come from the published readings of the Slovak national monitoring network (SHMU), shown with their observation times and units. The CAMS forecast (Open-Meteo, CC BY 4.0) and Sensor.Community citizen sensors are labelled as a model and as not official, and never enter the official statistics. The dashboard organises these observations for exploration and does not replace the official bulletins; for health decisions, follow the guidance of the authorities. An hourly reading describes one hour, and long-term exposure is a different question from a single hour's value.

---

Private code: [air-quality-slovakia-bridge](https://github.com/logicencoder/air-quality-slovakia-bridge)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)

