# Real Median Income and Socioeconomic Indicators in Malaysia

A one-page Power BI dashboard about household income, inflation and poverty in Malaysia.
It was made for a competition by a group of 4.

![Dashboard screenshot](images/dashboard.png)

## Problem

When income goes up, prices usually go up too. This dashboard asks:

**Is household income in Malaysia really growing after we account for rising prices?**

- **Nominal income** is the actual ringgit amount people earn.
- **Real income** is that amount after removing the effect of price increases.

## Data

The data comes from [OpenDOSM](https://open.dosm.gov.my), the open data website of the Department of Statistics Malaysia.

The [`data`](data) folder has 16 CSV files about:

- household income and spending
- poverty
- income inequality
- consumer prices (CPI) for low-income households
- access to basic amenities
- number of households and living quarters

The dashboard also uses these tables, which are **not** in the `data` folder:

- Annual CPI by Division
- Annual CPI Inflation by Division
- Monthly CPI by State & Division
- Monthly CPI Inflation by State & Division
- Household Income by State & Percentile

## Tools

- Power BI Desktop (August 2025 version)

## Method

1. Chose the datasets from OpenDOSM.
2. Loaded them into Power BI.
3. Used CPI data to turn nominal income into real income.
4. Grouped income into three resilience levels (Resilient, Moderate, Vulnerable) using a Poverty Line Index.
5. Built one page with cards, charts, a map and a state selector.

## Results

Malaysia in 2022:

| Indicator | Value |
|---|---|
| Median household income (nominal) | RM6,338 |
| Median household income (real) | RM4,981.40 |
| Inflation rate | 3.38% |
| Poverty rate | 6.20% |

What the data shows:

- Nominal median income rose from RM3,626 in 2012 to RM6,338 in 2022.
- Real median income also rose over this period, but by less than nominal income.
- Nominal median income fell from RM5,873 in 2019 to RM5,209 in 2020, then rose again by 2022.
- In 2022, W.P. Kuala Lumpur had the highest state median income (RM10,234) and Kelantan had the lowest (RM3,614).

## How to open it

**Quick look:** open [`Dashboard.pdf`](Dashboard.pdf). You do not need Power BI for this.

**Interactive version:**

1. Install Power BI Desktop (free, for Windows).
2. Download [`Dashboard.pbix`](Dashboard.pbix) from this page.
3. Open the file in Power BI Desktop.
4. Click a state in the **States** list to change the two charts at the bottom.

## Limitations

- The dashboard shows past data only. It does not predict the future.
- The cards show 2022 data. The charts over time cover 2012 to 2022, but not every year has income data.
- The map is titled "CPI Indicator by States", but its colours are based on the inflation rate.
- The ring chart shows the **highest income** in each resilience group. It does not show how many households are in each group.
- Some source tables are not in the `data` folder, so refreshing the data in Power BI may not work.

## My role

I am Muhammad Luqman Aliff bin Khairul Fauzi. In this project, I:

- chose the data
- made the Power BI dashboard

## Credit

This was a group project by 4 people. The other three members wrote the competition report, which is not included here.

Data source: OpenDOSM, Department of Statistics Malaysia.
