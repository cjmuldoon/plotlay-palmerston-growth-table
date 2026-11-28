# Palmerston: half of the growth

**Palmerston added 20,681 of the 42,016 people Darwin and Palmerston gained between 2001 and 2025: 49%.**
In 2001 its nine statistical areas held 24% of the people; in 2025, 32%.

- Palmerston - South had 7 residents in 2011 and 9,070 in 2025, the most of the 39 areas.
- Rosebery - Bellamack went from 955 people to 7,223.
- Four older Palmerston areas, Moulden, Driver, Woodroffe and Gray, had 756 fewer people between them in 2025 than in 2001.

Made with [Plotlay](https://www.getplotlay.com/showcase/palmerston-growth-table/): open the
[story on a table](https://app.plotlay.io/?example=palmerston-growth-table&story=st_palmerston_growth) (no account needed; AR on a phone).

![Darwin and Palmerston on a table, Palmerston lifted](visuals/still-half.jpg)

## What is here

| File | What |
|---|---|
| `data/erp_sa2_2001_2025_long.csv` | People by area and year, one row each (for Power BI or Python) |
| `data/erp_sa2_2001_2025_wide.csv` | The same, a column a year, with the people added since 2001 |
| `data/sa2_darwin_palmerston.geojson` | The 39 areas' shapes with 2001, 2025 and the change (ABS boundaries, simplified) |
| `data/numbers.json` | Every number on the page |
| `python/palmerston_growth.ipynb` | A notebook that works them out again (outputs kept) |

## Read it carefully

- **Estimates, not counts.** Estimated resident population at 30 June, from the Census and births, deaths and migration.
  2025 is preliminary and will be revised.
- **Today's boundaries.** The ABS gives every year on the 2021 SA2 boundaries, so an area is the same ground in each year.
- **Darwin and Palmerston here** are the ABS SA3s Darwin City, Darwin Suburbs and Palmerston (39 SA2s). Litchfield's rural
  areas, the rest of Greater Darwin, are left out: they added 8,988 people, which puts Palmerston at 40.5% of Greater
  Darwin's growth.
- **Why** an area grew or shrank is not in this data.

## Sources and licences

Population: Australian Bureau of Statistics, Regional population 2024-25, estimated resident population by SA2, 2001 to
2025, CC BY 4.0, through Plotlay's public data library. Areas: ABS ASGS Edition 3 (2021) SA2s, CC BY 4.0, simplified by
Plotlay. Our tables are CC BY 4.0 and the code is MIT. Independent work using open data, not endorsed by the ABS.
