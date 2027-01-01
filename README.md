# U.S. Ozone Air Quality Dashboard 2020

An interactive Power BI dashboard that turns 391,777 daily ozone readings from across the United States into clear answers about when and where air quality was at its worst.

![Dashboard overview](dashboard.png)

## Key findings

- **Summer is the worst season.** Average AQI rises from 29 in January to a peak of 44 in August, then falls to 28 in December.
- **The Southwest leads.** Arizona has the highest average AQI (49), followed by Colorado and California (45 each).
- **Most readings are good.** 90.6% fall in the Good category, and only 1.3% are unhealthy (AQI above 100).
- **Unhealthy air is concentrated.** California alone accounts for 65% of the 5,268 unhealthy readings.
- **Daily average and peak move together.** Cities with a higher average ozone level also have higher daily peaks (correlation 0.88).

## Questions the dashboard answers

1. How does the average AQI change throughout the year?
2. Which states have the highest average AQI?
3. How are readings distributed across the AQI categories?
4. How are the daily average and the daily peak of ozone related across cities?
5. Where are the high-pollution locations concentrated?

State and month filters update every chart on the page.

## Data

U.S. Environmental Protection Agency (EPA) daily ozone readings for 2020, from 1,233 monitoring sites. Month, AQI category and an unhealthy-reading flag (AQI above 100) were added during data preparation.

## Tools

Power BI, Power Query

## Open it

Download `ozone-dashboard.pbix` and open it in Power BI Desktop. The data is stored inside the file, so no extra download is needed.

## About

Course project in Data Visualization, built by a team of three.
