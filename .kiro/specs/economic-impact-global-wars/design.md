# Design Document: Economic Impact of Global Wars on Financial Markets and Global Economy

## Overview

This design document outlines the technical architecture and implementation approach for a data visualization system that analyzes the economic impact of global wars on financial markets and the global economy. The system consists of three main components:

1. **Data Preprocessing Pipeline (R)**: Ingests, cleans, transforms, and integrates data from multiple sources
2. **Exploratory Data Analysis Module (R + ggplot2)**: Generates statistical summaries and visualizations
3. **Interactive Dashboard (Power BI)**: Provides multi-page interactive visualizations for stakeholder analysis

The system follows a batch processing architecture where R scripts prepare analysis-ready datasets that are then consumed by Power BI for visualization. This design prioritizes data quality, reproducibility, and user-friendly visual analytics.

## Architecture

### System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                        DATA SOURCES LAYER                        │
├─────────────┬──────────────┬─────────────────┬─────────────────┤
│ UCDP War    │ World Bank   │ Yahoo Finance   │ Commodity APIs  │
│ Data (CSV)  │ API (JSON)   │ API (CSV)       │ (JSON/CSV)      │
└─────────────┴──────────────┴─────────────────┴─────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                    DATA INGESTION LAYER (R)                      │
│  • API clients with rate limiting and error handling             │
│  • CSV readers with encoding detection                           │
│  • Raw data storage in staging directory                         │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                 DATA PREPROCESSING LAYER (R)                     │
│  • Data cleaning (missing values, duplicates, outliers)          │
│  • Data transformation (normalization, aggregation)              │
│  • Data validation (type checking, range validation)             │
│  • Dataset alignment and merging                                 │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                    UNIFIED DATASET LAYER                         │
│  • Single integrated dataset (CSV, RData, Parquet)               │
│  • Year-aligned with all data domains                            │
│  • Quality scores and provenance metadata                        │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────┬──────────────────────────────────────┐
│   EDA MODULE (R)         │   POWER BI DASHBOARD                 │
│  • Summary statistics    │  • Data model with relationships     │
│  • Correlation analysis  │  • 5 analytical pages                │
│  • Time series plots     │  • Interactive filters               │
│  • Export visualizations │  • Cross-filtering and drill-down    │
└──────────────────────────┴──────────────────────────────────────┘
```

### Technology Stack

- **Data Processing**: R 4.x with tidyverse (dplyr, tidyr, readr)
- **Data Visualization**: ggplot2, scales, RColorBrewer
- **Data Storage**: CSV (interoperability), RData (R-native), Parquet (efficient storage)
- **Dashboard**: Power BI Desktop / Power BI Service
- **Version Control**: Git for R scripts and documentation
- **Documentation**: R Markdown for reproducible reports


## Components and Interfaces

### Component 1: Data Ingestion Module

**Purpose**: Fetch data from external sources and store in raw format

**Key Functions**:

```r
# Fetch war data from UCDP CSV file
fetch_war_data(file_path) -> data.frame
  Input: file_path (string)
  Output: data.frame with columns: conflict_id, year, country, conflict_type, intensity_level
  Error handling: Return empty data.frame with warning if file not found

# Fetch economic indicators from World Bank API
fetch_world_bank_data(indicator_codes, start_year, end_year) -> data.frame
  Input: indicator_codes (vector of strings), start_year (integer), end_year (integer)
  Output: data.frame with columns: country_code, year, indicator_code, value
  Error handling: Retry up to 3 times with exponential backoff, log failures

# Fetch financial market data from Yahoo Finance
fetch_yahoo_finance_data(symbols, start_date, end_date) -> data.frame
  Input: symbols (vector of strings), start_date (Date), end_date (Date)
  Output: data.frame with columns: date, symbol, open, high, low, close, volume
  Error handling: Skip failed symbols, log errors, continue with available data

# Fetch commodity prices from FRED API
fetch_commodity_data(series_ids, start_date, end_date) -> data.frame
  Input: series_ids (vector of strings), start_date (Date), end_date (Date)
  Output: data.frame with columns: date, series_id, value
  Error handling: Retry with exponential backoff, cache successful responses
```

**Dependencies**:
- `httr` for HTTP requests
- `jsonlite` for JSON parsing
- `readr` for CSV reading
- `lubridate` for date handling

**Configuration**:
- API keys stored in environment variables or config file
- Rate limits: World Bank (no limit), Yahoo Finance (2000 requests/hour)
- Timeout: 30 seconds per request
- Retry policy: 3 attempts with 2^n second delays

### Component 2: Data Cleaning Module

**Purpose**: Clean and validate raw data to ensure quality

**Key Functions**:

```r
# Handle missing values using appropriate strategy
handle_missing_values(df, strategy = "auto") -> data.frame
  Input: df (data.frame), strategy (string: "auto", "forward_fill", "mean", "remove")
  Output: data.frame with missing values handled
  Logic:
    - For time series: forward fill
    - For numeric cross-sectional: mean imputation
    - If > 30% missing: flag and exclude column
    - Document all imputation in metadata

# Remove duplicate records
remove_duplicates(df, key_columns) -> data.frame
  Input: df (data.frame), key_columns (vector of column names)
  Output: data.frame with duplicates removed (keeping most recent)
  Logic: Group by key_columns, keep row with latest timestamp or highest data quality

# Standardize date formats
standardize_dates(df, date_columns) -> data.frame
  Input: df (data.frame), date_columns (vector of column names)
  Output: data.frame with dates in ISO 8601 format (YYYY-MM-DD)
  Logic: Parse multiple date formats, convert to Date class

# Detect and flag outliers
detect_outliers(df, numeric_columns, method = "iqr") -> data.frame
  Input: df (data.frame), numeric_columns (vector), method (string: "iqr", "zscore")
  Output: data.frame with outlier_flag column added
  Logic: IQR method: flag values < Q1 - 1.5*IQR or > Q3 + 1.5*IQR

# Validate data types and ranges
validate_data(df, schema) -> list(valid_df, validation_report)
  Input: df (data.frame), schema (list with column specs)
  Output: list containing validated data.frame and validation report
  Logic: Check data types, value ranges, required fields
```

**Data Quality Metrics**:
- Completeness: percentage of non-missing values
- Uniqueness: percentage of unique records
- Validity: percentage of values passing validation rules
- Consistency: percentage of records with consistent cross-field values

### Component 3: Data Transformation Module

**Purpose**: Transform and normalize data for analysis

**Key Functions**:

```r
# Normalize numeric columns to [0, 1] range
normalize_columns(df, columns, method = "minmax") -> data.frame
  Input: df (data.frame), columns (vector), method (string: "minmax", "zscore")
  Output: data.frame with normalized columns
  Logic: minmax: (x - min) / (max - min)

# Convert currencies to USD
convert_to_usd(df, amount_column, currency_column, date_column) -> data.frame
  Input: df (data.frame), amount_column, currency_column, date_column
  Output: data.frame with amounts in USD
  Logic: Use historical exchange rates from external API or lookup table

# Calculate year-over-year growth rates
calculate_yoy_growth(df, value_column, group_columns) -> data.frame
  Input: df (data.frame), value_column, group_columns (vector)
  Output: data.frame with yoy_growth column added
  Logic: ((value_t - value_t-1) / value_t-1) * 100

# Calculate annual returns for stock indices
calculate_annual_returns(df, close_column, date_column, symbol_column) -> data.frame
  Input: df (data.frame), close_column, date_column, symbol_column
  Output: data.frame with annual_return column
  Logic: ((close_end_year - close_start_year) / close_start_year) * 100

# Aggregate daily data to yearly
aggregate_to_yearly(df, date_column, value_columns, agg_functions) -> data.frame
  Input: df (data.frame), date_column, value_columns (vector), agg_functions (list)
  Output: data.frame aggregated by year
  Logic: Extract year from date, group by year, apply aggregation functions (mean, sum, last)

# Create war intensity score
calculate_war_intensity(df) -> data.frame
  Input: df (data.frame with conflict data)
  Output: data.frame with war_intensity column (0-10 scale)
  Logic: Score based on conflict type (interstate=10, civil=7, minor=3) and duration
```

### Component 4: Dataset Integration Module

**Purpose**: Merge datasets from different domains into unified dataset

**Key Functions**:

```r
# Align datasets to common time dimension (year)
align_to_yearly(datasets_list) -> list of aligned data.frames
  Input: datasets_list (list of data.frames with date columns)
  Output: list of data.frames all aggregated to yearly level
  Logic: Extract year, aggregate using appropriate functions per dataset

# Merge datasets using composite keys
merge_datasets(war_df, economic_df, financial_df, commodity_df) -> data.frame
  Input: Four data.frames (war, economic, financial, commodity)
  Output: Single unified data.frame
  Logic:
    1. Start with war_df as base (left join to preserve all conflicts)
    2. Left join economic_df on (year, country)
    3. Left join financial_df on (year)
    4. Left join commodity_df on (year)
    5. Add data quality score column
    6. Add source provenance columns

# Calculate data quality score for each record
calculate_quality_score(df) -> data.frame
  Input: df (data.frame)
  Output: data.frame with data_quality_score column (0-1)
  Logic: (count of non-missing fields) / (total fields)

# Add provenance metadata
add_provenance(df, source_info) -> data.frame
  Input: df (data.frame), source_info (list with source details)
  Output: data.frame with provenance columns
  Logic: Add columns indicating which sources contributed to each record
```

**Unified Dataset Schema** (as defined in requirements):
- 25+ columns covering war events, economic indicators, financial markets, commodities
- Primary key: (Year, Country)
- All numeric values in consistent units (USD, percentages as decimals)
- Missing values represented as NA
- Data quality score for each record

### Component 5: Exploratory Data Analysis Module

**Purpose**: Generate statistical summaries and visualizations

**Key Functions**:

```r
# Generate summary statistics for all variables
generate_summary_stats(df) -> data.frame
  Input: df (data.frame)
  Output: data.frame with columns: variable, mean, median, sd, min, max, q25, q75, missing_pct
  Logic: Use summary() and custom calculations for each numeric column

# Generate correlation matrix
generate_correlation_matrix(df, numeric_columns) -> matrix
  Input: df (data.frame), numeric_columns (vector)
  Output: correlation matrix
  Logic: Use cor() with pairwise.complete.obs for missing values

# Create time series plot with war periods highlighted
plot_timeseries_with_wars(df, y_var, title) -> ggplot object
  Input: df (data.frame), y_var (string), title (string)
  Output: ggplot object
  Logic:
    - Line plot of y_var over time
    - Add shaded rectangles for war periods (geom_rect with alpha)
    - Use consistent theme and colors

# Create comparison plot (war vs peace)
plot_war_peace_comparison(df, metric, title) -> ggplot object
  Input: df (data.frame), metric (string), title (string)
  Output: ggplot object
  Logic:
    - Calculate average metric for war years vs peace years
    - Create grouped bar chart or line chart
    - Use red for war, blue for peace

# Create scatter plot with correlation
plot_correlation(df, x_var, y_var, title) -> ggplot object
  Input: df (data.frame), x_var (string), y_var (string), title (string)
  Output: ggplot object
  Logic:
    - Scatter plot with geom_point
    - Add regression line with geom_smooth(method="lm")
    - Display correlation coefficient in subtitle

# Export all visualizations
export_visualizations(plot_list, output_dir, formats = c("png", "pdf")) -> NULL
  Input: plot_list (list of ggplot objects), output_dir (string), formats (vector)
  Output: NULL (side effect: saves files)
  Logic: Use ggsave() with specified DPI and dimensions
```

**Visualization Standards**:
- Theme: `theme_minimal()` with custom modifications
- Colors: Red (#D32F2F) for war, Blue (#1976D2) for peace, Gold (#FFD700) for commodities
- Fonts: Arial or Helvetica, 12pt for labels, 14pt for titles
- Dimensions: 10 inches wide x 6 inches tall
- Resolution: 300 DPI for PNG exports

### Component 6: Power BI Data Model

**Purpose**: Structure data for efficient dashboard queries

**Tables**:

1. **FactUnifiedData** (main fact table)
   - All columns from Unified Dataset
   - Grain: One row per (Year, Country) combination
   - Measures: Calculated in DAX

2. **DimDate**
   - Year (primary key)
   - Quarter (Q1, Q2, Q3, Q4)
   - Decade (1950s, 1960s, etc.)
   - IsWarYear (boolean, TRUE if any country had conflict)

3. **DimCountry**
   - Country_Code (primary key, ISO 3166-1 alpha-3)
   - Country_Name
   - Region (e.g., Europe, Asia, Americas)
   - Continent
   - TotalConflictYears (count)

4. **DimConflict**
   - Conflict_Type (primary key: interstate, civil, internationalized_civil)
   - Conflict_Description
   - Typical_Intensity_Range

**Relationships**:
- DimDate[Year] → FactUnifiedData[Year] (one-to-many)
- DimCountry[Country_Code] → FactUnifiedData[Country] (one-to-many)
- DimConflict[Conflict_Type] → FactUnifiedData[Conflict_Type] (one-to-many)

**DAX Measures**:

```dax
// Average GDP Growth during wars
GDP_Growth_War = 
CALCULATE(
    AVERAGE(FactUnifiedData[GDP_Growth]),
    FactUnifiedData[Conflict_Active] = TRUE
)

// Average GDP Growth during peace
GDP_Growth_Peace = 
CALCULATE(
    AVERAGE(FactUnifiedData[GDP_Growth]),
    FactUnifiedData[Conflict_Active] = FALSE
)

// Difference between war and peace GDP growth
GDP_Growth_Difference = [GDP_Growth_War] - [GDP_Growth_Peace]

// Count of conflicts
Conflict_Count = 
CALCULATE(
    COUNTROWS(FactUnifiedData),
    FactUnifiedData[Conflict_Active] = TRUE
)

// Average market return during wars
Market_Return_War = 
CALCULATE(
    AVERAGE(FactUnifiedData[SP500_Return]),
    FactUnifiedData[Conflict_Active] = TRUE
)

// Market volatility (standard deviation of returns)
Market_Volatility = STDEV.P(FactUnifiedData[SP500_Return])

// Percentage change in commodity prices
Gold_Price_Change_Pct = 
DIVIDE(
    [Gold_Price_War] - [Gold_Price_Peace],
    [Gold_Price_Peace],
    0
) * 100
```

### Component 7: Power BI Dashboard Pages

**Page 1: Global War Overview**

Layout:
```
┌─────────────────────────────────────────────────────────┐
│  Title: Global War Overview        Last Updated: [Date] │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  [Filled Map - Countries by Conflict Years]             │
│  (Full width, 40% height)                                │
│                                                          │
├──────────┬──────────┬──────────┬──────────┬─────────────┤
│ KPI Card │ KPI Card │ KPI Card │ KPI Card │             │
│ Total    │ Countries│ Avg      │ Most     │             │
│ Conflicts│ Affected │ Duration │ Recent   │             │
├──────────┴──────────┴──────────┴──────────┴─────────────┤
│                                                          │
│  [Column Chart - Wars by Year]  [Stacked Bar - Types]   │
│  (50% width)                    (50% width)              │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

Visuals:
- Filled Map: Countries colored by total conflict years (gradient red)
- KPI Cards: Total conflicts, countries affected, average duration, most recent year
- Column Chart: Number of conflicts per year (x: year, y: count)
- Stacked Bar Chart: Conflict types by decade

**Page 2: Economic Impact Analysis**

Layout:
```
┌─────────────────────────────────────────────────────────┐
│  Title: Economic Impact Analysis    Last Updated: [Date]│
├──────────┬──────────┬──────────┬──────────┬─────────────┤
│ KPI      │ KPI      │ KPI      │ KPI      │             │
│ GDP War  │ GDP Peace│ Inflation│ Inflation│             │
│          │          │ War      │ Peace    │             │
├──────────┴──────────┴──────────┴──────────┴─────────────┤
│                                                          │
│  [Line Chart - GDP Growth: War vs Peace]                │
│  (Full width, 30% height)                                │
│                                                          │
├──────────────────────────┬──────────────────────────────┤
│ [Line Chart - Inflation] │ [Clustered Column - Compare] │
│ War vs Peace             │ All Indicators               │
│ (50% width)              │ (50% width)                  │
└──────────────────────────┴──────────────────────────────┘
```

Visuals:
- KPI Cards: Average GDP growth (war), average GDP growth (peace), average inflation (war), average inflation (peace)
- Line Charts: Time series comparing war vs peace periods
- Clustered Column Chart: Side-by-side comparison of all economic indicators

**Page 3: Financial Market Impact**

Layout:
```
┌─────────────────────────────────────────────────────────┐
│  Title: Financial Market Impact     Last Updated: [Date]│
├──────────┬──────────┬──────────┬──────────┬─────────────┤
│ KPI      │ KPI      │ KPI      │ KPI      │             │
│ Return   │ Return   │ Volatility│ Volatility│            │
│ War      │ Peace    │ War      │ Peace    │             │
├──────────┴──────────┴──────────┴──────────┴─────────────┤
│                                                          │
│  [Line Chart - S&P 500 Returns with War Shading]        │
│  (Full width, 25% height)                                │
│                                                          │
├──────────────────────────────────────────────────────────┤
│  [Line Chart - NASDAQ Returns with War Shading]         │
│  (Full width, 25% height)                                │
│                                                          │
├──────────────────────────┬──────────────────────────────┤
│ [Clustered Column -      │ [Scatter Plot - Intensity    │
│  Index Comparison]       │  vs Returns]                 │
│ (50% width)              │ (50% width)                  │
└──────────────────────────┴──────────────────────────────┘
```

Visuals:
- KPI Cards: Average returns and volatility for war vs peace
- Line Charts: Index returns over time with war periods shaded
- Clustered Column: Compare all indices during war vs peace
- Scatter Plot: War intensity vs market returns with trend line

**Page 4: Commodity Price Analysis**

Layout:
```
┌─────────────────────────────────────────────────────────┐
│  Title: Commodity Price Analysis    Last Updated: [Date]│
├──────────┬──────────┬──────────┬──────────┬─────────────┤
│ KPI      │ KPI      │ KPI      │ KPI      │             │
│ Gold War │ Gold     │ Oil War  │ Oil      │             │
│          │ Peace    │          │ Peace    │             │
├──────────┴──────────┴──────────┴──────────┴─────────────┤
│                                                          │
│  [Line Chart - Gold Price with War Shading]             │
│  (Full width, 25% height)                                │
│                                                          │
├──────────────────────────────────────────────────────────┤
│  [Line Chart - Oil Price with War Shading]              │
│  (Full width, 25% height)                                │
│                                                          │
├──────────────────────────┬──────────────────────────────┤
│ [Clustered Column -      │ [Scatter Plot - Intensity    │
│  Commodity Comparison]   │  vs Gold Price]              │
│ (50% width)              │ (50% width)                  │
└──────────────────────────┴──────────────────────────────┘
```

**Page 5: Global Trade Impact**

Layout:
```
┌─────────────────────────────────────────────────────────┐
│  Title: Global Trade Impact         Last Updated: [Date]│
├──────────┬──────────┬──────────┬──────────┬─────────────┤
│ KPI      │ KPI      │ KPI      │ KPI      │             │
│ Trade War│ Trade    │ % Change │ Most     │             │
│          │ Peace    │          │ Affected │             │
├──────────┴──────────┴──────────┴──────────┴─────────────┤
│                                                          │
│  [Line Chart - Trade Volume with War Shading]           │
│  (Full width, 30% height)                                │
│                                                          │
├──────────────────────────┬──────────────────────────────┤
│ [Map - Trade Volume by   │ [Clustered Column - War vs   │
│  Country]                │  Peace Comparison]           │
│ (50% width)              │ (50% width)                  │
└──────────────────────────┴──────────────────────────────┘
```

### Component 8: Dashboard Interactivity

**Global Filters** (synced across all pages):
- Year Range Slicer: Slider from 1950 to 2024
- Country Multi-Select Slicer: Dropdown with search
- Conflict Type Slicer: Radio buttons (All, Interstate, Civil, Internationalized Civil)
- Decade Slicer: Buttons (1950s, 1960s, ..., 2020s)

**Cross-Filtering**:
- Clicking any data point filters related visuals on the same page
- Clicking a country on the map filters all visuals to that country
- Clicking a year in a chart filters all visuals to that year

**Drill-Down**:
- Time-based charts support drill-down from decade → year
- Geographic visuals support drill-down from continent → region → country

**Tooltips**:
- All visuals display custom tooltips showing: Year, Country, Conflict Status, Metric Value
- Tooltips include sparklines showing trends


## Data Models

### R Data Structures

**Raw Data Storage**:
```r
# War data structure
war_data <- data.frame(
  conflict_id = character(),
  year = integer(),
  country = character(),
  conflict_type = character(),
  intensity_level = integer(),
  start_date = Date(),
  end_date = Date()
)

# Economic indicators structure
economic_data <- data.frame(
  country_code = character(),
  year = integer(),
  indicator_code = character(),
  value = numeric()
)

# Financial market data structure
financial_data <- data.frame(
  date = Date(),
  symbol = character(),
  open = numeric(),
  high = numeric(),
  low = numeric(),
  close = numeric(),
  volume = numeric()
)

# Commodity data structure
commodity_data <- data.frame(
  date = Date(),
  commodity_name = character(),
  price_usd = numeric(),
  volume = numeric()
)
```

**Unified Dataset Structure**:
```r
unified_dataset <- data.frame(
  # Temporal and geographic keys
  Year = integer(),
  Country = character(),
  Country_Name = character(),
  
  # War indicators
  Conflict_Active = logical(),
  Conflict_Type = character(),
  War_Intensity = integer(),
  
  # Economic indicators
  GDP_Growth = numeric(),
  Inflation_Rate = numeric(),
  Unemployment_Rate = numeric(),
  Trade_Balance = numeric(),
  Trade_Volume = numeric(),
  
  # Commodity prices
  Gold_Price = numeric(),
  Silver_Price = numeric(),
  Oil_Price_WTI = numeric(),
  Oil_Price_Brent = numeric(),
  
  # Financial market indices
  SP500_Close = numeric(),
  SP500_Return = numeric(),
  NASDAQ_Close = numeric(),
  NASDAQ_Return = numeric(),
  NIFTY50_Close = numeric(),
  NIFTY50_Return = numeric(),
  Shanghai_Close = numeric(),
  Shanghai_Return = numeric(),
  
  # Metadata
  Data_Quality_Score = numeric(),
  Source_War = logical(),
  Source_Economic = logical(),
  Source_Financial = logical(),
  Source_Commodity = logical()
)
```

### Power BI Data Model

**Star Schema Design**:

```
         DimDate                    DimCountry              DimConflict
    ┌──────────────┐           ┌──────────────┐        ┌──────────────┐
    │ Year (PK)    │           │ Country (PK) │        │ Type (PK)    │
    │ Quarter      │           │ Country_Name │        │ Description  │
    │ Decade       │           │ Region       │        │ Intensity    │
    │ IsWarYear    │           │ Continent    │        └──────────────┘
    └──────────────┘           └──────────────┘                │
            │                          │                       │
            │                          │                       │
            └──────────────┬───────────┴───────────────────────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │ FactUnifiedData │
                  ├─────────────────┤
                  │ Year (FK)       │
                  │ Country (FK)    │
                  │ Conflict_Type(FK)│
                  │ [All Measures]  │
                  └─────────────────┘
```

**Cardinality**:
- DimDate to FactUnifiedData: 1:Many
- DimCountry to FactUnifiedData: 1:Many
- DimConflict to FactUnifiedData: 1:Many

**Filter Direction**:
- All relationships: Single direction (dimension → fact)
- Cross-filtering: Both directions enabled for interactive exploration


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Data Import and Integration Properties

**Property 1: Data Import Integrity**
*For any* CSV file with mixed data types (numeric, character, date, logical), importing the file should preserve the original data structure and correctly infer or assign data types to all columns.
**Validates: Requirements 1.1, 1.3**

**Property 2: Import Summary Completeness**
*For any* set of data sources imported, the import summary report should contain entries for all sources with fields: source name, record count, timestamp, and success status.
**Validates: Requirements 1.9**

### Data Cleaning Properties

**Property 3: Missing Value Imputation Strategy**
*For any* dataset with missing numeric values, applying the missing value handler should result in: (1) time-series data using forward-fill, (2) cross-sectional data using mean imputation, and (3) columns with >30% missing values being flagged for exclusion.
**Validates: Requirements 2.1**

**Property 4: Duplicate Removal Consistency**
*For any* dataset with duplicate records based on composite key (year, country), removing duplicates should keep exactly one record per key combination, specifically the record with the most recent timestamp or highest data quality score.
**Validates: Requirements 2.3**

**Property 5: Date Format Standardization**
*For any* dataset with date fields in various formats (MM/DD/YYYY, DD-MM-YYYY, YYYY/MM/DD, etc.), standardizing dates should convert all date fields to ISO 8601 format (YYYY-MM-DD) without changing the actual date values.
**Validates: Requirements 2.4**

**Property 6: Outlier Detection Accuracy**
*For any* numeric column, detecting outliers using the IQR method should flag all values that fall below Q1 - 1.5*IQR or above Q3 + 1.5*IQR, and no other values.
**Validates: Requirements 2.6**

**Property 7: Required Field Validation**
*For any* record in a dataset, validation should reject records that are missing required fields (year, country) and accept records that have all required fields present.
**Validates: Requirements 2.7**

**Property 8: Data Quality Report Completeness**
*For any* cleaned dataset, the data quality report should contain metrics for: missing value counts per column, total duplicate count, outlier counts per numeric column, and validation error counts.
**Validates: Requirements 2.10**

### Data Transformation Properties

**Property 9: Min-Max Normalization Bounds**
*For any* numeric column, applying min-max normalization should result in all values falling within the [0, 1] range, with the original minimum value mapping to 0 and the original maximum value mapping to 1.
**Validates: Requirements 3.1**

**Property 10: Percentage Format Standardization**
*For any* percentage value stored as either a decimal (0.05) or whole number (5), standardizing should convert all values to decimal representation (0.05 for 5%).
**Validates: Requirements 3.3**

**Property 11: Derived Metric Calculation Accuracy**
*For any* time-series dataset with consecutive years, calculating derived metrics should: (1) compute year-over-year growth as ((value_t - value_t-1) / value_t-1) * 100, and (2) compute annual returns as ((close_end - close_start) / close_start) * 100.
**Validates: Requirements 3.4, 3.5**

**Property 12: War Intensity Score Range**
*For any* conflict record, the calculated War_Intensity score should fall within the range [0, 10] and should be determined by conflict type (interstate=10, civil=7, minor=3) adjusted by duration.
**Validates: Requirements 3.8**

### Dataset Integration Properties

**Property 13: Temporal Aggregation Consistency**
*For any* dataset with daily or monthly granularity, aggregating to yearly level should: (1) group all records by year, (2) apply appropriate aggregation functions (mean for prices, sum for volumes, last for closing values), and (3) produce exactly one record per year.
**Validates: Requirements 4.1**

**Property 14: Composite Key Join Correctness**
*For any* two datasets being merged on composite key (year, country), the join operation should match records where both year and country values are identical, and preserve all records from the left dataset (left join behavior).
**Validates: Requirements 4.2**

**Property 15: Data Quality Score Calculation**
*For any* record in the Unified Dataset, the Data_Quality_Score should equal (count of non-missing fields) / (total number of fields), resulting in a value between 0 and 1.
**Validates: Requirements 4.7**

### Statistical Analysis Properties

**Property 16: Summary Statistics Correctness**
*For any* numeric variable, calculated descriptive statistics should satisfy: (1) min ≤ Q1 ≤ median ≤ Q3 ≤ max, (2) mean is the arithmetic average of all values, and (3) standard deviation is non-negative.
**Validates: Requirements 5.1**

**Property 17: Correlation Matrix Bounds**
*For any* set of numeric variables, the correlation matrix should have: (1) all values between -1 and 1 inclusive, (2) diagonal values equal to 1, and (3) symmetric values (corr(X,Y) = corr(Y,X)).
**Validates: Requirements 5.4**

### Visualization Properties

**Property 18: Visualization Theme Consistency**
*For any* set of generated ggplot visualizations, all plots should use the same theme (theme_minimal), the same color palette (red #D32F2F for war, blue #1976D2 for peace, gold #FFD700 for commodities), and the same font specifications.
**Validates: Requirements 6.9**

**Property 19: Visualization Export Specifications**
*For any* ggplot object exported as PNG, the resulting file should have: (1) 300 DPI resolution, (2) dimensions of 10 inches width by 6 inches height, and (3) valid PNG format.
**Validates: Requirements 6.11**

**Property 20: War Period Overlay Presence**
*For any* time-series visualization, war periods should be represented as shaded rectangular regions (geom_rect) with semi-transparent fill, spanning from war start year to war end year.
**Validates: Requirements 7.5**

### Dashboard Calculation Properties

**Property 21: Statistical Metric Calculations**
*For any* dataset split into war and peace periods, calculated metrics should satisfy: (1) market volatility equals the standard deviation of returns, (2) percentage price change equals ((price_war - price_peace) / price_peace) * 100, and (3) all percentage changes are properly bounded.
**Validates: Requirements 11.6, 12.5, 13.6**

**Property 22: KPI Aggregation Accuracy**
*For any* filtered dataset, KPI calculations should correctly aggregate: (1) total conflicts as count of distinct conflict_id, (2) countries affected as count of distinct countries with Conflict_Active=TRUE, (3) average duration as mean of (end_year - start_year), and (4) most recent conflict year as max(year) where Conflict_Active=TRUE.
**Validates: Requirements 9.6**

### Data Export Properties

**Property 23: CSV Export Format Compliance**
*For any* dataset exported as CSV, the resulting file should: (1) use UTF-8 encoding, (2) have comma delimiters, (3) include header row with column names, and (4) properly escape special characters.
**Validates: Requirements 15.1**

**Property 24: Data Dictionary Completeness**
*For any* Unified Dataset, the generated data dictionary should contain one row per column with fields: Field_Name, Data_Type, Description, Source, and Example_Value all populated.
**Validates: Requirements 15.10**

**Property 25: Filename Timestamp Format**
*For any* exported file, the filename should include a timestamp in the format YYYYMMDD_HHMMSS (e.g., unified_dataset_20240115_143022.csv).
**Validates: Requirements 15.11**

### Data Governance Properties

**Property 26: Data Catalog Completeness**
*For any* set of data sources used in the pipeline, the data catalog should contain one entry per source with fields: Source_Name, Source_URL, Data_Type, Update_Frequency, and Last_Access_Date all populated.
**Validates: Requirements 17.1**

**Property 27: Version History Tracking**
*For any* modification to the Unified Dataset, the version history should record: (1) incremented version number (semantic versioning), (2) timestamp of change, (3) description of changes made, and (4) previous version reference.
**Validates: Requirements 17.4**


## Error Handling

### Data Ingestion Errors

**API Connection Failures**:
- Strategy: Retry with exponential backoff (2^n seconds, max 3 attempts)
- Fallback: Use cached data if available, otherwise log error and continue with other sources
- User notification: Warning message indicating which sources failed

**CSV File Not Found**:
- Strategy: Check alternative file paths, log error with full path attempted
- Fallback: Skip the file and continue processing other files
- User notification: Error message with missing file path

**API Rate Limiting**:
- Strategy: Implement rate limiting with delays between requests
- Fallback: Queue requests and process with appropriate delays
- User notification: Info message about rate limiting delays

**Invalid API Credentials**:
- Strategy: Validate credentials before making requests
- Fallback: Prompt user for valid credentials or skip source
- User notification: Error message requesting credential update

### Data Cleaning Errors

**Excessive Missing Values (>30%)**:
- Strategy: Flag column for exclusion, document in quality report
- Fallback: Exclude column from Unified Dataset
- User notification: Warning listing excluded columns

**Unparseable Date Formats**:
- Strategy: Try multiple date parsing patterns
- Fallback: Set value to NA and log the original value
- User notification: Warning with count of unparseable dates

**Invalid Data Types**:
- Strategy: Attempt type coercion with as.numeric(), as.character(), etc.
- Fallback: Set value to NA if coercion fails
- User notification: Warning with count of coercion failures

**Outlier Threshold Exceeded**:
- Strategy: Flag outliers but retain in dataset
- Fallback: Provide option to winsorize or remove outliers
- User notification: Info message with outlier count and percentage

### Data Transformation Errors

**Division by Zero in Calculations**:
- Strategy: Check for zero denominators before division
- Fallback: Return NA for undefined calculations
- User notification: Warning with count of undefined calculations

**Negative Values in Log Transformations**:
- Strategy: Check for negative values before log transformation
- Fallback: Apply log(x + 1) or skip transformation
- User notification: Warning about negative values

**Empty Groups in Aggregation**:
- Strategy: Check for empty groups before aggregation
- Fallback: Return NA for empty groups
- User notification: Info message about empty groups

### Dataset Integration Errors

**Mismatched Keys in Joins**:
- Strategy: Validate key columns exist and have compatible types
- Fallback: Perform join with available keys, document mismatches
- User notification: Warning with count of unmatched records

**Conflicting Values in Merge**:
- Strategy: Use conflict resolution rules (e.g., keep left value, average, most recent)
- Fallback: Document conflicts in metadata
- User notification: Info message with conflict resolution strategy used

**Insufficient Data for Analysis**:
- Strategy: Validate minimum record count (1000) and time span (50 years)
- Fallback: Proceed with warning if thresholds not met
- User notification: Warning about insufficient data

### Visualization Errors

**Empty Data for Plotting**:
- Strategy: Check for empty data frames before plotting
- Fallback: Generate placeholder plot with message
- User notification: Warning about empty data

**Invalid ggplot Aesthetics**:
- Strategy: Validate column names exist in data frame
- Fallback: Use default aesthetics or skip plot
- User notification: Error message with invalid column names

**File Write Permissions**:
- Strategy: Check write permissions before saving files
- Fallback: Save to alternative directory (temp folder)
- User notification: Error message with permission issue

### Power BI Errors

**Data Model Relationship Errors**:
- Strategy: Validate cardinality and key columns before creating relationships
- Fallback: Create relationships manually or use auto-detect
- User notification: Error message in Power BI with relationship details

**DAX Calculation Errors**:
- Strategy: Validate DAX syntax and column references
- Fallback: Use simpler calculations or default values
- User notification: Error message in Power BI with DAX error details

**Performance Degradation**:
- Strategy: Monitor query execution times
- Fallback: Optimize data model (remove unused columns, aggregate data)
- User notification: Warning about slow performance

### General Error Handling Principles

1. **Fail Gracefully**: Never crash the entire pipeline due to a single error
2. **Log Everything**: Record all errors with timestamps, context, and stack traces
3. **Provide Context**: Error messages should include relevant data (file names, record counts, etc.)
4. **Enable Recovery**: Allow users to fix errors and resume processing
5. **Document Assumptions**: When making fallback decisions, document the assumptions made


## Testing Strategy

### Dual Testing Approach

This project employs both unit testing and property-based testing to ensure comprehensive coverage:

- **Unit tests**: Verify specific examples, edge cases, and error conditions
- **Property tests**: Verify universal properties across all inputs using randomized testing

Both approaches are complementary and necessary. Unit tests catch concrete bugs in specific scenarios, while property tests verify general correctness across a wide range of inputs.

### Unit Testing

**Scope**: Unit tests focus on specific examples, integration points, and edge cases.

**Framework**: `testthat` for R testing

**Test Categories**:

1. **Data Ingestion Tests**:
   - Test CSV import with sample files (valid, empty, malformed)
   - Test API mocking with successful and failed responses
   - Test error handling for missing files and invalid credentials

2. **Data Cleaning Tests**:
   - Test missing value handling with specific patterns (all missing, 50% missing, 10% missing)
   - Test duplicate removal with known duplicate records
   - Test date parsing with specific date formats (MM/DD/YYYY, DD-MM-YYYY, etc.)
   - Test outlier detection with known outlier values

3. **Data Transformation Tests**:
   - Test normalization with specific numeric ranges
   - Test growth rate calculation with known values
   - Test war intensity scoring with specific conflict types

4. **Integration Tests**:
   - Test end-to-end pipeline with small sample datasets
   - Test data flow from ingestion through export
   - Test Power BI data model import with sample data

5. **Edge Case Tests**:
   - Empty datasets
   - Single-row datasets
   - Datasets with all missing values
   - Datasets with extreme outliers
   - Datasets with special characters in text fields

**Example Unit Tests**:

```r
test_that("CSV import handles empty files", {
  empty_file <- tempfile(fileext = ".csv")
  write.csv(data.frame(), empty_file, row.names = FALSE)
  result <- fetch_war_data(empty_file)
  expect_equal(nrow(result), 0)
  expect_true(is.data.frame(result))
})

test_that("Duplicate removal keeps most recent record", {
  df <- data.frame(
    year = c(2020, 2020, 2021),
    country = c("USA", "USA", "USA"),
    value = c(100, 200, 300),
    timestamp = as.POSIXct(c("2020-01-01", "2020-06-01", "2021-01-01"))
  )
  result <- remove_duplicates(df, c("year", "country"))
  expect_equal(nrow(result), 2)
  expect_equal(result$value[result$year == 2020], 200)
})

test_that("Min-max normalization handles single value", {
  df <- data.frame(value = c(5))
  result <- normalize_columns(df, "value", method = "minmax")
  expect_true(is.na(result$value) || result$value == 0)
})
```

### Property-Based Testing

**Scope**: Property tests verify universal properties that should hold for all valid inputs.

**Framework**: `hedgehog` or `quickcheck` for R property-based testing

**Configuration**:
- Minimum 100 iterations per property test (due to randomization)
- Each test tagged with feature name and property number
- Tag format: **Feature: economic-impact-global-wars, Property {number}: {property_text}**

**Generator Strategies**:

1. **Data Frame Generators**:
   - Generate random data frames with specified column types
   - Generate data frames with controlled missing value percentages
   - Generate data frames with known duplicates

2. **Numeric Generators**:
   - Generate random numeric values within specified ranges
   - Generate values with known statistical properties (mean, sd)
   - Generate outliers and edge values (0, negative, very large)

3. **Date Generators**:
   - Generate random dates within specified ranges
   - Generate dates in various formats
   - Generate invalid date strings

4. **String Generators**:
   - Generate random country codes (ISO 3166-1 alpha-3)
   - Generate random conflict types
   - Generate strings with special characters

**Example Property Tests**:

```r
# Property 1: Data Import Integrity
test_that("Feature: economic-impact-global-wars, Property 1: Data import preserves structure", {
  forall(
    gen_dataframe(
      cols = list(
        year = gen_int(1950, 2024),
        country = gen_country_code(),
        value = gen_double(0, 1000)
      ),
      nrows = gen_int(10, 100)
    ),
    function(df) {
      temp_file <- tempfile(fileext = ".csv")
      write.csv(df, temp_file, row.names = FALSE)
      result <- import_csv(temp_file)
      
      expect_equal(ncol(result), ncol(df))
      expect_equal(colnames(result), colnames(df))
      expect_equal(sapply(result, class), sapply(df, class))
    },
    tests = 100
  )
})

# Property 9: Min-Max Normalization Bounds
test_that("Feature: economic-impact-global-wars, Property 9: Normalization bounds [0,1]", {
  forall(
    gen_dataframe(
      cols = list(value = gen_double(-1000, 1000)),
      nrows = gen_int(10, 100)
    ),
    function(df) {
      result <- normalize_columns(df, "value", method = "minmax")
      
      expect_true(all(result$value >= 0, na.rm = TRUE))
      expect_true(all(result$value <= 1, na.rm = TRUE))
      expect_equal(min(result$value, na.rm = TRUE), 0)
      expect_equal(max(result$value, na.rm = TRUE), 1)
    },
    tests = 100
  )
})

# Property 15: Data Quality Score Calculation
test_that("Feature: economic-impact-global-wars, Property 15: Quality score in [0,1]", {
  forall(
    gen_dataframe(
      cols = list(
        a = gen_maybe(gen_double()),
        b = gen_maybe(gen_int()),
        c = gen_maybe(gen_string())
      ),
      nrows = gen_int(10, 100)
    ),
    function(df) {
      result <- calculate_quality_score(df)
      
      expect_true(all(result$data_quality_score >= 0))
      expect_true(all(result$data_quality_score <= 1))
      
      # Verify calculation
      for (i in 1:nrow(result)) {
        non_missing <- sum(!is.na(df[i, ]))
        expected_score <- non_missing / ncol(df)
        expect_equal(result$data_quality_score[i], expected_score)
      }
    },
    tests = 100
  )
})

# Property 17: Correlation Matrix Bounds
test_that("Feature: economic-impact-global-wars, Property 17: Correlation in [-1,1]", {
  forall(
    gen_dataframe(
      cols = list(
        x = gen_double(-100, 100),
        y = gen_double(-100, 100),
        z = gen_double(-100, 100)
      ),
      nrows = gen_int(20, 100)
    ),
    function(df) {
      corr_matrix <- generate_correlation_matrix(df, c("x", "y", "z"))
      
      expect_true(all(corr_matrix >= -1))
      expect_true(all(corr_matrix <= 1))
      expect_true(all(diag(corr_matrix) == 1))
      expect_true(isSymmetric(corr_matrix))
    },
    tests = 100
  )
})
```

### Power BI Testing

**Manual Testing Checklist**:
- [ ] Data model imports successfully
- [ ] Relationships are correctly established
- [ ] DAX measures calculate correctly
- [ ] All visualizations render without errors
- [ ] Filters apply correctly across pages
- [ ] Cross-filtering works as expected
- [ ] Drill-down functionality works
- [ ] Tooltips display correct information
- [ ] Performance meets requirements (<5s load, <2s filter)
- [ ] Dashboard is responsive on 1920x1080 resolution

**DAX Formula Validation**:
- Test DAX measures with sample data in Power BI Desktop
- Verify calculations match expected results from R analysis
- Test edge cases (empty filters, single value, all values)

### Integration Testing

**End-to-End Pipeline Tests**:
1. Run complete pipeline with small sample datasets
2. Verify all intermediate files are created
3. Verify Unified Dataset has expected structure
4. Verify all visualizations are generated
5. Verify Power BI can import the Unified Dataset
6. Verify dashboard displays data correctly

**Performance Testing**:
- Test with datasets of varying sizes (1K, 10K, 100K records)
- Measure execution time for each pipeline stage
- Verify Power BI performance with 100K records
- Identify bottlenecks and optimize as needed

### Test Data

**Sample Datasets**:
- Small dataset: 100 records, 10 years, 5 countries
- Medium dataset: 1,000 records, 50 years, 20 countries
- Large dataset: 10,000 records, 70 years, 50 countries

**Test Data Characteristics**:
- Include missing values (10%, 30%, 50% missing)
- Include duplicates (5% duplicate rate)
- Include outliers (5% outlier rate)
- Include various date formats
- Include special characters in text fields
- Include edge values (0, negative, very large numbers)

### Continuous Testing

**Test Execution**:
- Run unit tests on every code change
- Run property tests nightly (due to longer execution time)
- Run integration tests before releases
- Run performance tests monthly

**Test Coverage Goals**:
- Unit test coverage: >80% of functions
- Property test coverage: All 27 correctness properties
- Integration test coverage: All major pipeline stages
- Edge case coverage: All identified edge cases

### Test Documentation

**Test Reports**:
- Generate HTML test reports using `testthat`
- Include test coverage metrics
- Include execution time for each test
- Include failure details with stack traces

**Property Test Reports**:
- Document generated test cases that found bugs
- Document shrinking process for failed properties
- Include counterexamples for failed properties
   
