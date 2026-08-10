# Data Profile — C.A.R. Median Home Prices

## Dataset

California Association of REALTORS® historical median prices of existing single-family detached homes.

## Analysis Scope

* Geography: Monterey County, California
* Period: January 2015 through December 2025
* Frequency: Monthly
* Primary metric: Median home sale price

## Expected Observations

The analysis period covers 11 complete calendar years.

Expected observations:

11 years × 12 months = 132 monthly observations.

## Initial Profiling Results

* Records found: 132
* Missing Monterey County price values: 0
* Duplicate date values: 0
* Lowest observed median price: $420,000
* Highest observed median price: $1,122,500
* January 2015 median price: $420,000
* December 2025 median price: $900,000

## Data Quality Findings

### Date Consistency

Most monthly observations use the first day of the month as the date.

Example:

* 2023-01-01
* 2023-02-01
* 2023-04-01
* 2023-05-01

Three observations in 2023 use inconsistent day values:

* 2023-03-04
* 2023-06-03
* 2023-08-04

These records contain valid Monterey County price values but do not follow the date convention used by the rest of the monthly dataset.

This anomaly will be investigated before correction. If confirmed as a date-formatting inconsistency, the dates will be standardized to the first day of their respective months in the cleaned dataset while the original raw dataset remains unchanged.

## Initial Assessment

The Monterey County portion of the dataset appears highly complete for the project's 2015–2025 analysis period.

No missing price observations or duplicate dates were identified. The primary data-quality issue identified during initial profiling involves three inconsistent date values in 2023.

Further validation and cleaning will be documented in the project's cleaning log.
