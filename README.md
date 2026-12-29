# India Road Safety Dashboard — Excel Data Analysis

![India Road Safety Dashboard](DashBoard.png)

An interactive Excel dashboard analysing road accidents, deaths and injuries in India from 2019 to 2024. I built it to understand where accidents happen the most, which states are the most dangerous, and what causes the most deaths on Indian roads.

## Key Numbers (2019–2024)

| KPI | Value |
|---|---|
| Total Accidents | 2,670,750 |
| Total Deaths | 956,412 |
| Total Injured | 2,512,964 |
| Deaths Per Hour | 18 |
| Accident Severity | 36 deaths per 100 accidents |

## What the Dashboard Shows

- **Accidents Trend (2019–2024)** — Accidents and deaths by year. Accidents fell sharply in 2020 during Covid, then rose again to the highest level in 2024.
- **Accidents by State (Heat Map)** — A filled map of India showing total reported accidents in every state, from low (blue) to high (red).
- **Most Dangerous States** — Deaths per 100 accidents by state. Bihar is the most dangerous at 80 deaths per 100 accidents, followed by Jharkhand (78) and Punjab (77). This shows where an accident is most likely to be fatal, not just where accidents are most common. Only states with more than 10,000 accidents are included, so small states with very few accidents do not distort the ranking.
- **Fatalities by Road User Type** — Two-wheeler riders account for the largest share at 44%, followed by car/taxi at 24%.
- **Accidents by Time of Day** — Accidents are highest in the evening slot, 6 PM – 12 AM, with 862,001 accidents.
- **Top Causes of Accidents** — Over-speeding is by far the biggest cause with 692,093 deaths, far ahead of other causes (102,431), wrong-side driving (66,514), distracted driving (47,706) and drunk driving (47,668).

## Interactive Filters

The dashboard is fully interactive. Use the slicers to filter every KPI and chart at the same time:

- **Year** — 2019 to 2024
- **Vehicle** — Bus, Car/Taxi, Other Vehicle, Truck, Two-Wheeler
- **State** — all 36 States and UTs
- **Time** — four time slots of the day

## How I Built It

1. Started with a messy dataset of 21,850 rows with inconsistent state names, vehicle and cause labels, text years, numbers stored as text, blank values and duplicate rows.
2. Cleaned the data with Excel formulas — `TRIM`, `PROPER`, `XLOOKUP`, `IFS`, `VALUE`, `SUBSTITUTE` and `RIGHT` — and removed 250 duplicate rows, leaving 21,600 clean records.
3. Built PivotTables for KPIs, year trend, state, cause, vehicle, time and accident severity.
4. Connected slicers to all PivotTables so one click updates the whole dashboard.
5. Created PivotCharts, a filled map of India using a helper table, and KPI cards linked to the calculation sheet.
6. Designed the dashboard in a dark navy theme with custom icons.

## Tools Used

- Microsoft Excel
- PivotTables and PivotCharts
- Slicers
- Excel formulas and data cleaning
- Filled Map

## Data Source

State and year totals are based on official figures published by the Ministry of Road Transport and Highways (MoRTH), Government of India. The vehicle, cause and time-of-day breakdown is modelled practice data created for learning data cleaning and dashboard building, so it should not be quoted as official statistics.

## Key Insights

- About **18 people die every hour** in road accidents in India.
- For every **100 accidents, about 36 people die**.
- **Over-speeding** is the single biggest cause of road deaths.
- **Two-wheeler riders** are the most vulnerable road users.
- The **evening hours (6 PM – 12 AM)** are the most accident-prone time of day.
- Accidents dropped in **2020** and have been rising again since then.

## Author

**Mradul Yadav**
- GitHub: [mradul0412](https://github.com/mradul0412)

