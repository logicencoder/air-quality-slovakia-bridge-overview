# Air Quality Slovakia

![Air Quality Slovakia map with the terrain of Slovakia and the stations coloured by class](assets/air-quality-slovakia-terrain-map-desktop.png)

Live: [logicencoder.com/air-quality-slovakia](https://logicencoder.com/air-quality-slovakia/)

I was trying out how to build a wrapper around publicly available data, and the air in Slovakia was one of the two I made. The other one is [European Electricity Monitor](https://github.com/logicencoder/elec-prices-bridge-overview).

Air Quality Slovakia takes the hourly readings of every station in the national monitoring network and puts them on one board and one map. One number from one station doesn't say much without the place, the time and what was there before, so here you see where the air is clean, where it is not, and how it changed over the last hours and days. It runs on [logicencoder.com](https://logicencoder.com) as a WordPress plugin and updates every hour, as often as the data are published.

## Tech stack

| Layer | Technologies |
|---|---|
| Data | SHMU public data, CAMS model forecast (Open-Meteo), Sensor.Community citizen sensors |
| Worker | Python, SQLite |
| Delivery | WordPress plugin in PHP |
| Interface | JavaScript, Slovak and English |
| Map | SVG, Natural Earth, AWS Terrain Tiles |
| Charts | JavaScript, SVG |

## Overview

![Air Quality Slovakia overview with the national median index, stations and regions](assets/air-quality-slovakia-desktop.png)

Five figures come first: how many of the 53 SHMU stations published an index this hour, the worst station and its pollutant, the share of stations in the two best classes, how many citizen sensors reported, and how fresh the data is.

Is it better or worse than usual? The national median index is compared with the 7-day and 30-day medians and put into words, for example "20 % below the 7-day median", with a recommendation for being outside. The chart goes from 1 day to 30 days back. When fewer than half of the stations reported in some hour, that hour stays empty, nothing is made up in between.

## Map

![Air Quality Slovakia map with SHMU stations coloured by class on the outline of Slovakia, region borders, the highest readings named and citizen sensors as a separate layer](assets/air-quality-slovakia-map-desktop.png)

Every SHMU station sits at its real place inside the outline of Slovakia, with the borders of the regions and the colour of its quality class. The stations with the highest readings now have their names written next to them. You can choose a plain or a terrain background. The terrain is worth turning on, because the mountains and valleys often explain where the bad air stays.

Citizen sensors from Sensor.Community are a layer you turn on. They are drawn as empty circles, so nobody takes them for official stations.

## Stations

![Air Quality Slovakia station table with index, class, region, PM2.5, PM10, NO2, O3, SO2 and source time, with class and region filters](assets/air-quality-slovakia-stations-desktop.png)

If you want the numbers for the station near you, this is the table. All 53 official stations are here with the latest published hour: index, class, region, and PM2.5, PM10, NO2, O3 and SO2 in micrograms per cubic metre, each with its source time. Filter it by class or by region with the chips, and click a column header to sort.

## Pollutants

![Air Quality Slovakia pollutants view for PM2.5 with the national mean against the WHO guideline, every station sorted highest first and the ten highest stations next to citizen sensor readings](assets/air-quality-slovakia-pollutants-desktop.png)

Here you take one pollutant at a time: PM2.5, PM10, NO2, O3 or SO2. How many stations measure it, how many have a 24-hour mean above the WHO guideline, what the highest mean is and which station is in the middle. Below is a bar for every station, highest first, with the guideline as a line across.

A station that has only the latest hour is dimmed, because one hour is only indicative. For PM2.5 and PM10 the medians of the citizen sensors are next to it, and they are never averaged together with SHMU data.

## Forecast

![Air Quality Slovakia four-day CAMS forecast with daily maximum PM2.5, the hourly forecast for one region with European AQI bands and all regions compared by day](assets/air-quality-slovakia-forecast-desktop.png)

What will the air be like in the next days? The forecast comes from the CAMS model, four days ahead, with one point per region at its capital. You get the daily maximum of PM2.5 with its European AQI band, an hourly curve for the region you choose, and a table that compares the regions day by day. It is a model, so the line is dashed and violet and it is labelled "a model, not a measurement" everywhere.

## History

![Air Quality Slovakia history with 7-day and 30-day medians, highest and lowest hour, the national median index over 30 days, daily medians, regions compared and the longest runs above a guideline value](assets/air-quality-slovakia-history-desktop.png)

Was it one bad hour, or is it like this for weeks? It has the 7-day and 30-day medians, the highest and the lowest hour, how many stations stayed above a guideline value for a while and the longest such run.

The charts show the national median index for up to 30 days, the daily median of the last 14 days, the regions next to each other and the biggest changes against the same hour yesterday. A day with fewer than 12 valid hours stays empty.

## Health and sources

Can the kids go out? The Health view turns the national class into a recommendation, one for everybody and one for sensitive groups, and says who belongs to them. It is about outdoor air at official stations for one hour, not about the air in your flat, and it is general information, not medical advice.

Sources & method is the list of every source: what it provides, what it is used for, how often it updates and its licence.

## Where the data comes from

The official figures are the published readings of the Slovak national monitoring network (SHMU), with their observation times and units. The CAMS forecast (Open-Meteo, CC BY 4.0) is marked as a model and the Sensor.Community sensors as not official, and neither of them enters the official statistics.

This page puts the observations together so you can look around in them. It does not replace the official bulletins, and for decisions about health follow the authorities. An hourly reading describes one hour; what you breathe over years is a different question.

---

Private code: [air-quality-bridge](https://github.com/logicencoder/air-quality-bridge)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)

