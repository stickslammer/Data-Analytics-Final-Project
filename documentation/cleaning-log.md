# Data Cleaning Log

## Dataset
California Association of REALTORS® historical median prices of existing single-family detached homes.

## Analysis Scope
- Geography: Monterey County, California
- Period: January 2015 through December 2025
- Frequency: Monthly

## Cleaning Decisions

### 1. Restrict analysis period
The raw dataset contains observations outside the project scope.

**Action:** Retain only observations from January 2015 through December 2025.

**Reason:** The project charter defines 2015–2025 as the primary analysis period.

### 2. Isolate Monterey County
The raw dataset contains statewide and county-level housing data.

**Action:** Retain the date field and Monterey County median-price field for the initial housing-price analysis.

### 3. Standardize dates
Most observations use the first day of each month. Three 2023 records use inconsistent dates:

- 2023-03-04
- 2023-06-03
- 2023-08-04

These observations occur in the expected monthly sequence and contain valid price values.

**Action:** Standardize them in the cleaned dataset to:

- 2023-03-01
- 2023-06-01
- 2023-08-01

**Reason:** This preserves the monthly observation while making the date format consistent with the remainder of the dataset.

The raw source file will remain unchanged.

### 4. Missing values
No missing Monterey County median-price observations were identified for the 2015–2025 period.

**Action:** No imputation required.

### 5. Duplicate values
No duplicate monthly observations were identified.

**Action:** No duplicate records removed.

## Planned Cleaned Dataset

The cleaned dataset will contain:

| Column | Description |
|---|---|
| date | Monthly observation date |
| median_home_price | Monterey County median price of an existing single-family detached home |

The cleaned dataset will contain 132 monthly observations.