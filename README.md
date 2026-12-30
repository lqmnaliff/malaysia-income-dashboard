# Real Median Income and Socioeconomic Indicators in Malaysia

A one-page Power BI dashboard about household income, inflation and poverty in Malaysia.
It was made for the **Malaysia Data Innovation Talent x DOSM Datathon 2025** by Mavericks UTM, a team of 4.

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
3. Checked the data for missing values and duplicates, and made the state names consistent.
4. Used the Consumer Price Index (CPI) to turn nominal income into real income.
5. Grouped household income into three resilience levels.
6. Built one page with cards, charts, a map and a state selector.

**Real income formula**

> Real income = Nominal income ÷ CPI × 100

The CPI is set at 100 for the year 2010, so real income is shown in 2010 prices.

**Resilience levels**

| Level | Rule |
|---|---|
| Vulnerable | Income below the state's Poverty Line Income (PLI) |
| Moderate | Income between the PLI and the state's median income |
| Resilient | Income above the state's median income |

Example: for Johor, the PLI used was RM2,589 and the 2022 median income was RM6,879.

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

- The dashboard shows past data only. It does not predict the future. The team's entry also had a separate web app called MYKos, which estimated living costs five years ahead. The app is not included here.
- The cards show 2022 data. The charts over time cover 2012 to 2022, but not every year has income data.
- The map is titled "CPI Indicator by States", but its colours are based on the inflation rate.
- The ring chart shows the **highest income** in each resilience group for the selected state. It does not show how many households are in each group.
- Some source tables are not in the `data` folder, so refreshing the data in Power BI may not work.

## My role

I am Muhammad Luqman Aliff bin Khairul Fauzi. In this project, I:

- chose the data
- made the Power BI dashboard

## Credit

This was a group project by 4 people. The other three members wrote the competition report, and one of them also built the MYKos web app. The report and the app are not included here.

Data source: OpenDOSM, Department of Statistics Malaysia.
