# California light-duty vehicles by fuel type and ZIP code (DMV, as of December 31, 2025)

How many light-duty vehicles are registered in each California ZIP code and county, broken down by fuel type - gasoline, hybrid, plug-in hybrid, battery electric, diesel and others - with EV and ZEV shares, the share of model-year 2015-and-older vehicles and battery-EV growth since January 1, 2021. Built from California DMV open data on data.ca.gov.

- **Dataset page:** https://www.irvineautosales.com/tools/california-vehicles-by-fuel-type-zip/
- **Publisher:** Irvine Used Cars (irvineautosales.com), Irvine, California
- **Source:** California Department of Motor Vehicles, Vehicle Fuel Type Count by Zip Code (data.ca.gov) - https://data.ca.gov/dataset/vehicle-fuel-type-count-by-zip-code
- **Source data as of / retrieved:** DMV registrations as of 2025-12-31 (comparison: 2021-01-01) / retrieved 2026-11-28
- **Coverage:** All California ZIP codes (1,802) and 58 counties; light-duty vehicles
- **License of this processed dataset:** CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/) - please credit "Irvine Used Cars, irvineautosales.com" and link to the dataset page.
- **License of the source:** California open data published by the DMV on data.ca.gov (no specific license stated on the dataset page; State of California open data terms apply)

## Files

- `california-vehicles-by-fuel-type-zip-2025-12.csv` - 1,802 rows, 155 KB
- `california-vehicles-by-fuel-type-zip-2025-12.json` - 1,802 rows, 880 KB
- `california-vehicles-by-fuel-type-county-2025-12.csv` - 58 rows, 5 KB
- `california-vehicles-by-fuel-type-county-2025-12.json` - 58 rows, 22 KB
- `build_dataset.py` + `common.py` - the scripts that download the official source files and rebuilds everything (Python 3, standard library only).

## Data dictionary

### `california-vehicles-by-fuel-type-zip-2025-12.csv` / `.json`

| Column | Description |
|---|---|
| `zip` | 5-digit ZIP code (registered owner address). |
| `county` | County from the ZIP code (U.S. Census 2020 ZCTA-county file, largest land share). |
| `light_duty_vehicles` | Registered light-duty vehicles, all fuel types. |
| `gasoline` | Gasoline vehicles. |
| `hybrid` | Hybrid gasoline (not plug-in). |
| `plug_in_hybrid` | Plug-in hybrids. |
| `battery_electric` | Battery-electric vehicles. |
| `diesel` | Diesel and diesel hybrid. |
| `flex_fuel` | Flex-fuel (gasoline/E85). |
| `hydrogen` | Hydrogen fuel cell (incl. DMV "plug-in hydrogen"). |
| `natural_gas` | Natural gas. |
| `other` | Other fuel types as coded by DMV. |
| `zev_share_pct` | Battery electric + plug-in hybrid + hydrogen, percent of light-duty vehicles. |
| `battery_electric_share_pct` | Battery electric, percent of light-duty vehicles. |
| `hybrid_share_pct` | Hybrid (not plug-in), percent of light-duty vehicles. |
| `tesla_share_of_bev_pct` | Tesla share of the battery-electric vehicles in the ZIP, percent. |
| `model_year_2015_or_older_pct` | Share of vehicles with model year 2015 or older (DMV "<2012" bucket included), percent. |
| `light_duty_vehicles_2021` | Light-duty vehicles in the ZIP as of January 1, 2021. |
| `battery_electric_2021` | Battery-electric vehicles as of January 1, 2021. |
| `battery_electric_change_since_2021` | Change in battery-electric vehicles from Jan 1, 2021 to Dec 31, 2025. |

### `california-vehicles-by-fuel-type-county-2025-12.csv` / `.json`

| Column | Description |
|---|---|
| `county` | County from the ZIP code (U.S. Census 2020 ZCTA-county file, largest land share). |
| `light_duty_vehicles` | Registered light-duty vehicles, all fuel types. |
| `gasoline` | Gasoline vehicles. |
| `hybrid` | Hybrid gasoline (not plug-in). |
| `plug_in_hybrid` | Plug-in hybrids. |
| `battery_electric` | Battery-electric vehicles. |
| `diesel` | Diesel and diesel hybrid. |
| `flex_fuel` | Flex-fuel (gasoline/E85). |
| `hydrogen` | Hydrogen fuel cell (incl. DMV "plug-in hydrogen"). |
| `natural_gas` | Natural gas. |
| `other` | Other fuel types as coded by DMV. |
| `zev_share_pct` | Battery electric + plug-in hybrid + hydrogen, percent of light-duty vehicles. |
| `battery_electric_share_pct` | Battery electric, percent of light-duty vehicles. |
| `battery_electric_2021` | Battery-electric vehicles as of January 1, 2021. |
| `battery_electric_growth_pct_since_2021` | Percent growth in battery-electric vehicles since January 1, 2021 (county table). |

## Method and caveats

- Light-duty vehicles only (DMV "Light" duty). Heavy-duty and unknown-duty rows are excluded.
- The newest DMV file is labelled "1/1/2026" and its rows are dated 12/31/2025; the comparison file is dated 1/1/2021.
- ZIP codes are DMV registration addresses; only ZIP codes that exist as Census ZCTAs in California are kept (PO-box-only and out-of-state ZIPs are dropped).
- ZEV here = battery electric + plug-in hybrid + hydrogen fuel cell, using DMV fuel categories.

## Key findings (computed from this release)

1. California had 28,821,680 light-duty vehicles registered in 1,802 ZIP codes as of December 31, 2025; 1,727,374 (6.0%) are battery electric, 456,429 (1.6%) plug-in hybrids and 2,031,133 (7.0%) conventional hybrids.
2. Battery-electric registrations grew from 369,231 (Jan 1, 2021) to 1,727,374 - about 4.7x in five years (same ZIP codes).
3. Orange County: 2,417,335 light-duty vehicles, 8.6% battery electric and 10.6% ZEV overall - #6 of 58 counties by ZEV share.
4. Irvine ZIP codes (92602, 92603, 92604, 92606, 92612, 92614, 92617, 92618, 92620): 40,959 battery EVs out of 222,860 light-duty vehicles (18.4%).
5. OC ZIP codes with the highest battery-EV share (5,000+ vehicles): 92618 (24.3%), 92657 (21.9%), 92602 (21.6%), 92603 (20.0%), 92620 (19.5%).
6. 46.5% of California light-duty vehicles are model year 2015 or older.

## How to cite

Irvine Used Cars (2026). *California light-duty vehicles by fuel type and ZIP code (DMV, as of December 31, 2025)* (release 2026-11-28). Based on California Department of Motor Vehicles, Vehicle Fuel Type Count by Zip Code (data.ca.gov). https://www.irvineautosales.com/tools/california-vehicles-by-fuel-type-zip/

This dataset is provided as-is for information; it is not legal, tax or safety advice. Always confirm with the official source.
