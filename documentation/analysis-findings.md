# Monterey County Housing Market Analysis Findings

## Analysis Period

2015–2025

## Annual Median Home Price

Annual median home prices were calculated from the 12 monthly median price observations for each calendar year.

| Year | Annual Median Price | YoY Change | YoY Change (%) |
|------|--------------------:|-----------:|---------------:|
| 2015 | $485,500 | — | — |
| 2016 | $515,000 | $29,500 | 6.08% |
| 2017 | $577,750 | $62,750 | 12.18% |
| 2018 | $622,000 | $44,250 | 7.66% |
| 2019 | $635,750 | $13,750 | 2.21% |
| 2020 | $744,750 | $109,000 | 17.15% |
| 2021 | $850,000 | $105,250 | 14.13% |
| 2022 | $870,000 | $20,000 | 2.35% |
| 2023 | $915,500 | $45,500 | 5.23% |
| 2024 | $932,250 | $16,750 | 1.83% |
| 2025 | $943,250 | $11,000 | 1.18% |

## Key Findings

From 2015 to 2025, Monterey County's annual median home price increased from $485,500 to $943,250.

This represents:

- Dollar increase: $457,750
- Total increase: 94.28%
- Compound annual growth rate (CAGR): 6.87%

The largest year-over-year increase occurred in 2020, when the annual median price increased 17.15%.

The second-largest increase occurred in 2021 at 14.13%.

Annual price growth slowed considerably after 2021. Growth was 2.35% in 2022, 5.23% in 2023, 1.83% in 2024, and 1.18% in 2025.

## Initial Interpretation

The data demonstrates substantial long-term appreciation in Monterey County housing prices between 2015 and 2025.

However, price growth was not evenly distributed across the period. The strongest acceleration occurred during 2020 and 2021, followed by a period of substantially slower growth.

At this stage, these results describe **what happened**, but they do not establish **why it happened**.

Additional economic and housing-market datasets will be analyzed to investigate potential relationships involving mortgage interest rates, inflation, unemployment, housing inventory, and other market conditions.

Correlation or timing relationships identified in later analysis will not automatically be interpreted as causal relationships.

## Mortgage Rate Analysis

Weekly 30-year fixed mortgage rates from FRED were aggregated into annual averages to allow comparison with annual Monterey County housing-price trends.

| Year | Average 30-Year Mortgage Rate |
|------|------------------------------:|
| 2015 | 3.85% |
| 2016 | 3.65% |
| 2017 | 3.99% |
| 2018 | 4.54% |
| 2019 | 3.94% |
| 2020 | 3.11% |
| 2021 | 2.96% |
| 2022 | 5.34% |
| 2023 | 6.81% |
| 2024 | 6.72% |
| 2025 | 6.60% |

### Initial Observations

Mortgage rates declined substantially during 2020 and 2021, reaching the lowest annual average in the analysis period in 2021 at 2.96%.

During the same period, Monterey County experienced its two largest annual home-price increases:

- 2020: 17.15%
- 2021: 14.13%

Mortgage rates then increased sharply, rising from 2.96% in 2021 to 5.34% in 2022 and 6.81% in 2023.

During this higher-rate period, annual home-price growth slowed:

- 2022: 2.35%
- 2023: 5.23%
- 2024: 1.83%
- 2025: 1.18%

These observations suggest that mortgage rates may be associated with changes in housing-market behavior. However, this comparison alone does not establish that changes in mortgage rates caused the observed changes in Monterey County home prices.

Further analysis will compare mortgage rates with home-price changes quantitatively and consider additional economic and housing-market variables.

### Mortgage Rate and Home Price Growth Correlation

A Pearson correlation analysis was performed using annual average 30-year
mortgage rates and Monterey County annual home-price growth for 2016–2025.

- Pearson correlation coefficient (r): -0.729
- R² from the linear trendline: 0.532
- Number of annual paired observations: 10

The results indicate a relatively strong negative linear association between
mortgage rates and annual home-price growth during the period analyzed.

In general, years with higher average mortgage rates tended to coincide with
slower home-price growth, while years with lower mortgage rates tended to
coincide with faster home-price growth.

The fitted linear relationship produced an R² of approximately 0.532,
indicating that about 53.2% of the observed variation in annual home-price
growth is statistically associated with mortgage-rate variation within this
simple two-variable model.

These results demonstrate association rather than causation. The analysis is
based on only 10 annual paired observations, and housing prices may also be
influenced by inventory, employment, income, inflation, population changes,
migration, and other economic and market conditions.

## Inflation Analysis

Monthly Consumer Price Index (CPIAUCSL) data from FRED were aggregated
into annual average CPI values for comparison with Monterey County
home-price trends.

Annual inflation was calculated as the percentage change in the annual
average CPI index from the previous year.

| Year | Average CPI Index | Annual Inflation |
|------|------------------:|-----------------:|
| 2015 | 237.002 | — |
| 2016 | 240.005 | 1.27% |
| 2017 | 245.121 | 2.13% |
| 2018 | 251.100 | 2.44% |
| 2019 | 255.653 | 1.81% |
| 2020 | 258.856 | 1.25% |
| 2021 | 270.973 | 4.68% |
| 2022 | 292.626 | 7.99% |
| 2023 | 304.703 | 4.13% |
| 2024 | 313.698 | 2.95% |
| 2025 | 321.962 | 2.63% |

### Inflation and Home Price Growth Correlation

A Pearson correlation analysis was performed using annual inflation and
Monterey County annual home-price growth for 2016–2025.

- Pearson correlation coefficient (r): -0.250
- R² from the linear relationship: 0.063
- Number of annual paired observations: 10

The results indicate a weak negative linear association between annual
inflation and Monterey County home-price growth during the period analyzed.

Inflation therefore exhibited a substantially weaker simple linear
relationship with annual home-price growth than the 30-year mortgage rate,
which produced a correlation of -0.729 and an R² of approximately 0.532.

These results describe statistical associations and do not establish
causation.

### Data Quality Note

The October 2025 CPI observation was missing from the source FRED dataset
used for this project. The missing value was preserved rather than estimated
or interpolated.

As a result, the 2025 annual average CPI value was calculated from the 11
available monthly observations. Annual averages for 2015–2024 were
calculated from 12 monthly observations each.

## Monterey County Unemployment Analysis

Monthly Monterey County unemployment-rate data were aggregated into annual
average unemployment rates for 2015–2025.

### Unemployment and Home Price Growth

A Pearson correlation analysis was performed between annual average Monterey
County unemployment rates and annual home-price growth for 2016–2025.

- Pearson correlation coefficient (r): +0.715
- R²: 0.512
- Number of annual paired observations: 10

The results indicate a relatively strong positive association between
unemployment and annual home-price growth during the period analyzed.
However, the 2020 pandemic year was an influential observation. In 2020,
average unemployment rose to approximately 11.21%, while annual home-price
growth reached approximately 17.15%.

To evaluate the influence of 2020, the correlation was recalculated after
excluding that year.

- Pearson correlation excluding 2020: +0.441
- R² excluding 2020: 0.194
- Number of paired observations excluding 2020: 9

Removing 2020 substantially weakened the observed relationship. This suggests
that the pandemic year materially influenced the full-period correlation,
although a moderate positive association remained in the reduced sample.

The positive relationship should not be interpreted as evidence that higher
unemployment causes home prices to increase. Housing-market conditions during
this period were affected by multiple overlapping factors, and the small
number of annual observations limits the conclusions that can be drawn from
correlation alone.

## Housing Inventory Analysis

Monthly active-listing data for Monterey County were aggregated into annual
average active-listing counts for 2017–2025. The inventory series begins in
July 2016, so 2017 was selected as the first year to ensure that every annual
average was based on a complete 12-month period.

| Year | Average Active Listings |
|------|------------------------:|
| 2017 | 719.33 |
| 2018 | 700.42 |
| 2019 | 735.17 |
| 2020 | 497.58 |
| 2021 | 296.92 |
| 2022 | 336.92 |
| 2023 | 330.92 |
| 2024 | 419.92 |
| 2025 | 498.17 |

Inventory contracted substantially during the pandemic-era housing market.
Average active listings declined from approximately 735 in 2019 to 297 in
2021, a decline of about 60%.

### Inventory and Home Price Growth Correlation

A Pearson correlation analysis was performed between annual average active
listings and Monterey County annual home-price growth for 2017–2025.

- Pearson correlation coefficient (r): +0.018
- R²: approximately 0.0003 (0.03%)
- Number of annual paired observations: 9

The results indicate essentially no same-year linear relationship between
annual average active listings and annual home-price growth during the period
analyzed.

This result does not demonstrate that housing supply is unimportant. Inventory
changed substantially during the analysis period, particularly from 2019
through 2021. However, annual average active listings alone did not exhibit a
meaningful same-year linear relationship with annual price growth in this
small sample.

Housing supply may interact with demand, mortgage rates, migration, sales
volume, and other market conditions, and supply effects may also occur with
time lags that are not captured by this simple correlation analysis.