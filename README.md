# Ghaziabad Road Emission Map

I estimated road-traffic emissions of NOx and PM10 for Ghaziabad using OpenStreetMap road data in QGIS,
and mapped which roads contribute the most. I built it to learn GIS and emission estimation after my
[Emission Inventory Calculator](https://github.com/stutigupta1503/emission-inventory-calculator), using the
same *activity x emission factor* idea, but on a map.

## What it does

- Downloads the Ghaziabad road network from OpenStreetMap (QuickOSM plugin in QGIS)
- Reprojects it to UTM zone 43N (EPSG:32643) so lengths are in metres
- Joins a table of assumed traffic volume and emission factors by road class
- Calculates NOx and PM10 for every road segment
- Colours the roads by emission and summarises the totals by road class

## Method

For each road segment:

```
emission (kg/year) = length (km) x vehicles per day x 365 x emission factor (g/vehicle-km) / 1000
```

The emission factor is a weighted average for an assumed fleet mix, using measured per-vehicle values from
Saxena, Jain and Singhal (2002), as reproduced in the OSC India emissions report.

| Vehicle | Share | PM10 g/km | NOx g/km |
|---|---|---|---|
| Two-wheeler, 4-stroke | 55% | 0.06 | 0.3 |
| Car, petrol | 25% | 0.05 | 1.1 |
| Three-wheeler, 2-stroke | 5% | 0.15 | 0.09 |
| Bus | 5% | 1.6 | 16.8 |
| Truck | 10% | 0.8 | 8.4 |
| **Weighted** | | **0.213** | **2.12** |

Hand check: 1 km of residential road = 1 x 400 x 365 x 2.12 / 1000 = 309.5 kg NOx per year.

## Assumptions and limitations

- **Traffic volumes are my assumptions per road class, not traffic counts** (`data/road_class_table.csv`).
  The map shows a method and a pattern, not real totals.
- The emission factors come from measurements made between 1996 and 2000 and do not represent today's
  vehicles. The source lists "PM" without a size fraction, and I treated it as PM10.
- One fleet mix is used for every road class.
- Roads whose OSM class is not in the table (footways, service roads, tracks) have no estimate. They are
  left empty, not set to zero.
- Only exhaust emissions are covered, not road dust.

## How I checked it

- I calculated one road segment by hand and compared it with the value QGIS gave.
- I compared the QGIS total for one road class with a hand calculation using the class's total length.

## Repository contents

```
data/road_class_table.csv      traffic and emission factors by OSM road class (assumptions)
qgis/ghaziabad_emissions.qgz   QGIS project
```

The downloaded road data is not committed because of its size. Regenerate it as below.

## How to reproduce

Needs QGIS 3.34 or newer with the QuickOSM plugin.

1. Run QuickOSM with key `highway` and area `Ghaziabad` (or a smaller map extent if it is too large).
   Keep the lines layer.
2. Reproject the roads to EPSG:32643.
3. Add field `length_km` = `length($geometry) / 1000`.
4. Load `data/road_class_table.csv` (no geometry) and join it to the roads on `highway` with the prefix `j_`.
5. Add fields:
   - `nox_kg_yr` = `"length_km" * "j_vehicles_per_day" * 365 * "j_nox_g_per_km" / 1000`
   - `pm10_kg_yr` = `"length_km" * "j_vehicles_per_day" * 365 * "j_pm10_g_per_km" / 1000`
6. Style the roads with graduated colours on `nox_kg_yr`, and run *Statistics by categories* (category
   `highway`) to get totals per road class.

## What I would improve

- Replace the assumed traffic volumes with real counts and a fleet mix per road class
- Use current ARAI/CPCB emission factors
- Add a 1 km grid summary to find hotspots, and include road dust

## Data and references

- Road data: (c) OpenStreetMap contributors, ODbL licence
- Emission factors: Saxena, Jain and Singhal (2002), *Science and Culture* 68, as reproduced in the
  [OSC India emissions report](https://www.osc.edu/files/research/archive/pcrm/emissions/India_Report_1Pagelayout.pdf)
