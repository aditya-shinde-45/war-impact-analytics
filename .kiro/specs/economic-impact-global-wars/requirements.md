# Requirements Document

## Introduction

This project aims to analyze and visualize the economic impact of global wars on financial markets and the global economy. The system will collect, preprocess, analyze, and visualize data from multiple domains (war events, economic indicators, financial markets, and commodities) to provide interactive insights through exploratory data analysis and dashboard visualization using R and Power BI.

## Project Scope

### In Scope
- Data collection from public APIs and datasets covering war events, economic indicators, financial markets, and commodities
- Data preprocessing and cleaning using R to create analysis-ready datasets
- Exploratory data analysis using R and ggplot2 to identify patterns and trends
- Interactive dashboard development in Power BI with multiple analytical views
- Data export capabilities for reproducibility and further analysis
- Documentation of data sources, transformations, and analytical methods

### Out of Scope
- Predictive modeling or machine learning forecasting
- Real-time data streaming or live market data feeds
- Automated trading systems or investment recommendations
- Causal inference or econometric modeling
- Natural language processing of war-related news articles
- Social media sentiment analysis

## Glossary

- **System**: The complete data visualization pipeline including data ingestion, preprocessing, analysis, and dashboard components
- **War_Data**: Historical records of global conflicts including dates, locations, conflict types, and intensity measures
- **Economic_Indicators**: Measurable economic metrics including GDP growth, inflation rate, unemployment rate, and trade balance
- **Financial_Market_Data**: Historical price and performance data for global stock market indices
- **Commodity_Data**: Historical price data for commodities including gold, silver, and crude oil
- **Preprocessing_Module**: R-based component responsible for data cleaning, transformation, normalization, and integration
- **EDA_Module**: Exploratory Data Analysis component that generates statistical visualizations and summary reports using R and ggplot2
- **Dashboard**: Power BI interactive visualization interface with multiple analytical pages and filtering capabilities
- **Unified_Dataset**: Merged and aligned dataset combining all data domains with common time dimension (year-based)
- **Data_Model**: Power BI data model defining tables, relationships, and measures for dashboard visualizations
- **War_Intensity**: Quantitative measure of conflict severity based on duration, casualties, or geographic scope
- **Time_Alignment**: Process of synchronizing datasets with different temporal granularities to a common time dimension


## Data Architecture

The system follows a layered data architecture:

1. **Data Sources Layer**: External data providers (World Bank, IMF, FRED, Yahoo Finance, UCDP)
2. **Data Ingestion Layer**: R scripts that fetch data via APIs or import CSV files
3. **Data Preprocessing Layer**: R-based cleaning, transformation, normalization, and validation
4. **Unified Dataset Layer**: Integrated dataset with aligned time dimensions stored as CSV and RData
5. **Visualization Layer**: Power BI dashboard consuming the Unified Dataset

**Data Flow:**
```
Data Sources → R Ingestion Scripts → Raw Data Storage → 
R Preprocessing Scripts → Unified Dataset → 
Power BI Data Model → Interactive Dashboard
```

## Data Sources

### War Data
- **Source**: Uppsala Conflict Data Program (UCDP)
- **Format**: CSV
- **Key Fields**: conflict_id, year, country, conflict_type, intensity_level, start_date, end_date
- **Update Frequency**: Annual

### Economic Indicators
- **Source**: World Bank Open Data API, IMF Data API, FRED API
- **Format**: JSON/CSV
- **Key Fields**: country_code, year, gdp_growth, inflation_rate, unemployment_rate, trade_balance
- **Update Frequency**: Quarterly/Annual

### Financial Market Data
- **Source**: Yahoo Finance API, Kaggle datasets
- **Format**: CSV
- **Key Fields**: date, index_name, open, high, low, close, volume
- **Indices**: S&P 500, NASDAQ, NIFTY 50, Shanghai Composite
- **Update Frequency**: Daily (aggregated to monthly/yearly)

### Commodity Data
- **Source**: World Gold Council, Yahoo Finance, FRED
- **Format**: CSV/JSON
- **Key Fields**: date, commodity_name, price_usd, volume
- **Commodities**: Gold, Silver, Crude Oil (WTI, Brent)
- **Update Frequency**: Daily (aggregated to monthly/yearly)

## Unified Dataset Schema

The Unified Dataset SHALL contain the following columns:

| Column Name | Data Type | Description | Source |
|------------|-----------|-------------|--------|
| Year | Integer | Calendar year (1950-2024) | All sources |
| Country | String | ISO 3166-1 alpha-3 country code | War_Data, Economic_Indicators |
| Country_Name | String | Full country name | All sources |
| Conflict_Active | Boolean | Whether country was in conflict during year | War_Data |
| Conflict_Type | String | Type of conflict (interstate, civil, etc.) | War_Data |
| War_Intensity | Integer | Conflict intensity score (0-10) | War_Data |
| GDP_Growth | Float | Annual GDP growth rate (%) | Economic_Indicators |
| Inflation_Rate | Float | Annual inflation rate (%) | Economic_Indicators |
| Unemployment_Rate | Float | Annual unemployment rate (%) | Economic_Indicators |
| Trade_Balance | Float | Trade balance in billions USD | Economic_Indicators |
| Gold_Price | Float | Average annual gold price (USD/oz) | Commodity_Data |
| Silver_Price | Float | Average annual silver price (USD/oz) | Commodity_Data |
| Oil_Price_WTI | Float | Average annual WTI crude oil price (USD/barrel) | Commodity_Data |
| Oil_Price_Brent | Float | Average annual Brent crude oil price (USD/barrel) | Commodity_Data |
| SP500_Close | Float | Year-end S&P 500 index value | Financial_Market_Data |
| SP500_Return | Float | Annual return (%) | Financial_Market_Data |
| NASDAQ_Close | Float | Year-end NASDAQ index value | Financial_Market_Data |
| NASDAQ_Return | Float | Annual return (%) | Financial_Market_Data |
| NIFTY50_Close | Float | Year-end NIFTY 50 index value | Financial_Market_Data |
| NIFTY50_Return | Float | Annual return (%) | Financial_Market_Data |
| Shanghai_Close | Float | Year-end Shanghai Composite value | Financial_Market_Data |
| Shanghai_Return | Float | Annual return (%) | Financial_Market_Data |
| Trade_Volume | Float | Global trade volume in trillions USD | Economic_Indicators |
| Data_Quality_Score | Float | Completeness score (0-1) | System-generated |

## Requirements

### Requirement 1: Data Ingestion and Import

### Requirement 1: Data Ingestion and Import

**User Story:** As a data engineer, I want to ingest data from multiple sources and formats, so that I can build a comprehensive dataset for analysis.

#### Acceptance Criteria

1. WHEN CSV files are provided, THE Preprocessing_Module SHALL import them into R data frames with correct data types
2. WHEN API endpoints are configured with valid credentials, THE Preprocessing_Module SHALL retrieve data programmatically and handle API rate limits
3. WHEN multiple datasets are imported, THE Preprocessing_Module SHALL preserve original data structure and store raw data in a staging directory
4. THE Preprocessing_Module SHALL import War_Data from UCDP format with fields: conflict_id, year, country, conflict_type, intensity_level
5. THE Preprocessing_Module SHALL import Economic_Indicators from World Bank API with fields: country_code, year, indicator_code, value
6. THE Preprocessing_Module SHALL import Financial_Market_Data from Yahoo Finance with fields: date, symbol, open, high, low, close, volume
7. THE Preprocessing_Module SHALL import Commodity_Data with fields: date, commodity_name, price_usd
8. WHEN data import fails, THE Preprocessing_Module SHALL log the error with timestamp and continue processing remaining sources
9. THE Preprocessing_Module SHALL generate an import summary report showing record counts and import timestamps for each source

### Requirement 2: Data Cleaning and Quality Assurance

### Requirement 2: Data Cleaning and Quality Assurance

**User Story:** As a data engineer, I want to clean and validate imported data, so that analysis results are accurate and reliable.

#### Acceptance Criteria

1. WHEN missing values are detected in numeric fields, THE Preprocessing_Module SHALL apply forward-fill for time-series data or mean imputation for cross-sectional data
2. WHEN missing values exceed 30% for any field, THE Preprocessing_Module SHALL flag the field and exclude it from the Unified_Dataset
3. WHEN duplicate records are identified based on primary keys (year, country), THE Preprocessing_Module SHALL keep the most recent record and remove duplicates
4. WHEN date fields are encountered in formats other than ISO 8601, THE Preprocessing_Module SHALL convert them to YYYY-MM-DD format
5. WHEN data type inconsistencies are found, THE Preprocessing_Module SHALL convert fields to appropriate types (numeric, character, date, logical)
6. WHEN outliers are detected using IQR method (values beyond 1.5 * IQR), THE Preprocessing_Module SHALL flag them in a separate outlier report
7. THE Preprocessing_Module SHALL validate that required fields (year, country) are present in all records
8. THE Preprocessing_Module SHALL validate that year values fall within the expected range (1950-2024)
9. THE Preprocessing_Module SHALL validate that country codes conform to ISO 3166-1 alpha-3 standard
10. THE Preprocessing_Module SHALL generate a data quality report documenting: missing value counts, duplicate counts, outlier counts, and validation errors

### Requirement 3: Data Transformation and Normalization

### Requirement 3: Data Transformation and Normalization

**User Story:** As a data engineer, I want to transform and normalize data, so that datasets from different sources can be compared meaningfully.

#### Acceptance Criteria

1. WHEN Economic_Indicators have different scales, THE Preprocessing_Module SHALL apply min-max normalization to scale values to [0, 1] range
2. WHEN currency values are in different denominations, THE Preprocessing_Module SHALL convert them to USD using historical exchange rates
3. WHEN percentage values are stored as decimals or whole numbers, THE Preprocessing_Module SHALL standardize them to decimal representation (e.g., 5% as 0.05)
4. THE Preprocessing_Module SHALL calculate year-over-year growth rates for GDP, inflation, and unemployment from absolute values
5. THE Preprocessing_Module SHALL calculate annual returns for all stock indices from closing prices
6. THE Preprocessing_Module SHALL aggregate daily Financial_Market_Data to yearly averages and year-end closing values
7. THE Preprocessing_Module SHALL aggregate daily Commodity_Data to yearly averages
8. THE Preprocessing_Module SHALL create a War_Intensity score (0-10) based on conflict duration and type
9. THE Preprocessing_Module SHALL create a binary Conflict_Active flag indicating whether a country was in conflict during each year
10. WHEN transformations are applied, THE Preprocessing_Module SHALL document the transformation logic in a metadata file

### Requirement 4: Dataset Alignment and Merging

### Requirement 4: Dataset Alignment and Merging

**User Story:** As a data engineer, I want to merge datasets using a common time dimension, so that I can analyze relationships across different data domains.

#### Acceptance Criteria

1. WHEN datasets have different time granularities (daily, monthly, yearly), THE Preprocessing_Module SHALL aggregate them to yearly level
2. WHEN merging War_Data with Economic_Indicators, THE Preprocessing_Module SHALL use (year, country) as composite join key
3. WHEN merging Financial_Market_Data with Commodity_Data, THE Preprocessing_Module SHALL align dates to calendar years
4. THE Preprocessing_Module SHALL perform left outer joins to preserve all war events even when economic data is missing
5. THE Preprocessing_Module SHALL create the Unified_Dataset containing all columns defined in the schema
6. WHEN time periods do not overlap between datasets, THE Preprocessing_Module SHALL fill missing values with NA and document gaps
7. THE Preprocessing_Module SHALL add a Data_Quality_Score column indicating the completeness of each record (ratio of non-missing fields)
8. THE Preprocessing_Module SHALL add source provenance columns indicating which datasets contributed to each record
9. THE Preprocessing_Module SHALL validate that the Unified_Dataset contains at least 1000 records spanning at least 50 years
10. THE Preprocessing_Module SHALL export the Unified_Dataset as both CSV and RData formats

### Requirement 5: Exploratory Data Analysis Visualizations

### Requirement 5: Exploratory Data Analysis - Summary Statistics

**User Story:** As a data analyst, I want to generate summary statistics for all variables, so that I can understand data distributions and identify anomalies.

#### Acceptance Criteria

1. THE EDA_Module SHALL calculate descriptive statistics (mean, median, standard deviation, min, max, quartiles) for all numeric variables
2. THE EDA_Module SHALL generate frequency tables for categorical variables (Conflict_Type, Country)
3. THE EDA_Module SHALL calculate missing value percentages for all variables
4. THE EDA_Module SHALL generate a correlation matrix for all numeric variables
5. THE EDA_Module SHALL identify and report the top 10 countries by number of conflict years
6. THE EDA_Module SHALL calculate average economic indicators during war periods versus peacetime
7. THE EDA_Module SHALL export summary statistics as a formatted HTML report
8. THE EDA_Module SHALL export summary statistics as a CSV file for further analysis

### Requirement 6: Exploratory Data Analysis - Visualizations

**User Story:** As a data analyst, I want to generate exploratory visualizations in R, so that I can identify patterns and trends in the data.

#### Acceptance Criteria

1. THE EDA_Module SHALL generate a bar chart showing the number of wars by year with x-axis (year) and y-axis (count)
2. THE EDA_Module SHALL generate line charts comparing GDP growth trends during war periods (red line) versus peacetime (blue line)
3. THE EDA_Module SHALL generate line charts comparing inflation trends during conflict periods (red line) versus peacetime (blue line)
4. THE EDA_Module SHALL generate line charts showing S&P 500, NASDAQ, NIFTY 50, and Shanghai Composite movements during major war periods with shaded regions indicating war years
5. THE EDA_Module SHALL generate line charts showing gold, silver, and oil price trends with shaded regions indicating major war periods
6. THE EDA_Module SHALL generate scatter plots showing correlations between War_Intensity and GDP_Growth with fitted regression lines
7. THE EDA_Module SHALL generate scatter plots showing correlations between War_Intensity and Inflation_Rate with fitted regression lines
8. THE EDA_Module SHALL generate scatter plots showing correlations between War_Intensity and stock market returns with fitted regression lines
9. WHEN generating visualizations, THE EDA_Module SHALL use ggplot2 with consistent theme and color palette
10. WHEN generating visualizations, THE EDA_Module SHALL include descriptive titles, axis labels with units, and legends
11. THE EDA_Module SHALL export all visualizations as PNG files (300 DPI, 10x6 inches)
12. THE EDA_Module SHALL export all visualizations as PDF files for publication quality

### Requirement 7: Exploratory Data Analysis - Time Series Analysis

**User Story:** As a data analyst, I want to analyze time series patterns, so that I can understand temporal trends and seasonality.

#### Acceptance Criteria

1. THE EDA_Module SHALL generate time series plots for GDP_Growth showing trends from 1950 to 2024
2. THE EDA_Module SHALL generate time series plots for Inflation_Rate showing trends from 1950 to 2024
3. THE EDA_Module SHALL generate time series plots for all stock indices showing long-term trends
4. THE EDA_Module SHALL generate time series plots for commodity prices showing long-term trends
5. THE EDA_Module SHALL overlay war periods as shaded regions on all time series plots
6. THE EDA_Module SHALL calculate and display moving averages (5-year and 10-year) for economic indicators
7. THE EDA_Module SHALL identify and annotate major war events on time series plots

### Requirement 8: Power BI Data Model Design

**User Story:** As a BI developer, I want to design an efficient data model in Power BI, so that dashboards perform well and support complex analysis.

#### Acceptance Criteria

1. THE Dashboard SHALL import the Unified_Dataset as the primary fact table
2. THE Dashboard SHALL create a separate Date dimension table with columns: Year, Quarter, Decade
3. THE Dashboard SHALL create a separate Country dimension table with columns: Country_Code, Country_Name, Region, Continent
4. THE Dashboard SHALL create a separate Conflict dimension table with columns: Conflict_Type, Conflict_Description
5. THE Dashboard SHALL establish a one-to-many relationship between Date dimension and Unified_Dataset on Year
6. THE Dashboard SHALL establish a one-to-many relationship between Country dimension and Unified_Dataset on Country
7. THE Dashboard SHALL establish a one-to-many relationship between Conflict dimension and Unified_Dataset on Conflict_Type
8. THE Dashboard SHALL create calculated measures for: Average GDP Growth, Average Inflation Rate, Average Market Return, War Count
9. THE Dashboard SHALL create calculated measures for: GDP Growth During Wars, GDP Growth During Peace, Inflation During Wars, Inflation During Peace
10. THE Dashboard SHALL optimize the data model by removing unused columns and setting appropriate data types

### Requirement 9: Power BI Dashboard - Global War Overview Page

**User Story:** As a stakeholder, I want to view global war patterns on an interactive map, so that I can understand the geographic distribution and temporal patterns of conflicts.

#### Acceptance Criteria

1. THE Dashboard SHALL display a filled map visualization showing countries colored by total number of conflict years (gradient from light to dark red)
2. WHEN a country is clicked on the map, THE Dashboard SHALL filter all other visuals to show data for that country
3. THE Dashboard SHALL display a column chart showing war frequency by year with x-axis (year) and y-axis (number of conflicts)
4. THE Dashboard SHALL display a stacked bar chart showing conflict types by decade
5. THE Dashboard SHALL display a timeline visualization using a line chart showing cumulative conflicts over time
6. THE Dashboard SHALL display KPI cards showing: Total Conflicts, Total Countries Affected, Average Conflict Duration, Most Recent Conflict Year
7. THE Dashboard SHALL use a consistent color scheme: red tones for war-related visuals, blue tones for peace-related comparisons
8. THE Dashboard SHALL arrange visuals in a grid layout: map (top, full width), KPI cards (middle row), charts (bottom row)
9. WHEN the page loads, THE Dashboard SHALL display data for all years and all countries by default

### Requirement 10: Power BI Dashboard - Economic Impact Analysis Page

**User Story:** As an economist, I want to analyze economic indicators during war periods, so that I can quantify the economic impact of conflicts.

#### Acceptance Criteria

1. THE Dashboard SHALL display a line chart comparing average GDP growth during war years (red line) versus peace years (blue line) over time
2. THE Dashboard SHALL display a line chart comparing average inflation rates during war years (red line) versus peace years (blue line) over time
3. THE Dashboard SHALL display a line chart showing unemployment rate trends with war periods highlighted as shaded regions
4. THE Dashboard SHALL display a line chart showing trade balance changes with war periods highlighted as shaded regions
5. THE Dashboard SHALL display a clustered column chart comparing average economic indicators (GDP growth, inflation, unemployment) for war versus peace periods
6. WHEN a specific country is selected via slicer, THE Dashboard SHALL update all charts to show that country's data
7. WHEN a specific war period is selected via slicer, THE Dashboard SHALL highlight that period in all time series charts
8. THE Dashboard SHALL display KPI cards showing: Average GDP Growth (War), Average GDP Growth (Peace), Difference, Percentage Change
9. THE Dashboard SHALL display KPI cards showing: Average Inflation (War), Average Inflation (Peace), Difference, Percentage Change
10. THE Dashboard SHALL arrange visuals in a 2-column layout with KPI cards at top and comparison charts below
11. THE Dashboard SHALL use conditional formatting to highlight negative economic impacts in red and positive impacts in green

### Requirement 11: Power BI Dashboard - Financial Market Impact Page

**User Story:** As a financial analyst, I want to analyze stock market behavior during wars, so that I can understand market reactions to geopolitical events.

#### Acceptance Criteria

1. THE Dashboard SHALL display a line chart showing S&P 500 annual returns with war periods highlighted as shaded regions
2. THE Dashboard SHALL display a line chart showing NASDAQ annual returns with war periods highlighted as shaded regions
3. THE Dashboard SHALL display a line chart showing NIFTY 50 annual returns with war periods highlighted as shaded regions
4. THE Dashboard SHALL display a line chart showing Shanghai Composite annual returns with war periods highlighted as shaded regions
5. THE Dashboard SHALL display a clustered column chart comparing average annual returns for all indices during war versus peace periods
6. THE Dashboard SHALL calculate and display market volatility (standard deviation of returns) for war versus peace periods
7. THE Dashboard SHALL display a scatter plot showing the relationship between War_Intensity and market returns
8. WHEN a market index is selected via slicer, THE Dashboard SHALL highlight that index in all comparison charts
9. THE Dashboard SHALL display KPI cards showing: Average Market Return (War), Average Market Return (Peace), Volatility (War), Volatility (Peace)
10. THE Dashboard SHALL display a table showing the top 10 best and worst performing years for each index with war status indicator
11. THE Dashboard SHALL use a 2-column layout with time series charts on left and comparison/analysis charts on right

### Requirement 12: Power BI Dashboard - Commodity Price Analysis Page

**User Story:** As a commodities analyst, I want to analyze commodity price movements during wars, so that I can understand how conflicts affect commodity markets.

#### Acceptance Criteria

1. THE Dashboard SHALL display a line chart showing gold price trends over time with war periods highlighted as shaded regions
2. THE Dashboard SHALL display a line chart showing silver price trends over time with war periods highlighted as shaded regions
3. THE Dashboard SHALL display a line chart showing crude oil (WTI and Brent) price trends over time with war periods highlighted as shaded regions
4. THE Dashboard SHALL display a clustered column chart comparing average commodity prices during war versus peace periods
5. THE Dashboard SHALL calculate and display percentage price changes for each commodity during major war periods
6. THE Dashboard SHALL display a line chart showing the gold-to-oil ratio over time with war periods highlighted
7. THE Dashboard SHALL display a scatter plot showing the correlation between War_Intensity and gold prices
8. THE Dashboard SHALL display a scatter plot showing the correlation between War_Intensity and oil prices
9. WHEN a commodity is selected via slicer, THE Dashboard SHALL highlight that commodity in all comparison charts
10. THE Dashboard SHALL display KPI cards showing: Average Gold Price (War), Average Gold Price (Peace), Percentage Increase, Peak War Price
11. THE Dashboard SHALL display KPI cards showing: Average Oil Price (War), Average Oil Price (Peace), Percentage Increase, Peak War Price
12. THE Dashboard SHALL use a 3-row layout: commodity time series (top), comparison charts (middle), correlation analysis (bottom)

### Requirement 13: Power BI Dashboard - Global Trade Impact Page

**User Story:** As a trade policy analyst, I want to analyze trade pattern changes during wars, so that I can understand how conflicts disrupt global commerce.

#### Acceptance Criteria

1. THE Dashboard SHALL display a line chart showing global trade volume trends over time with war periods highlighted as shaded regions
2. THE Dashboard SHALL display a line chart showing trade balance changes for selected countries with war periods highlighted
3. THE Dashboard SHALL display a clustered column chart comparing average trade volumes during war versus peace periods
4. THE Dashboard SHALL display a map visualization showing trade volume by country with color intensity indicating volume levels
5. WHEN a country is selected via slicer, THE Dashboard SHALL display that country's trade statistics during war and peace periods
6. THE Dashboard SHALL calculate and display percentage changes in trade volumes during major war periods
7. THE Dashboard SHALL display a scatter plot showing the correlation between War_Intensity and trade volume changes
8. THE Dashboard SHALL display KPI cards showing: Average Trade Volume (War), Average Trade Volume (Peace), Percentage Change, Most Affected Country
9. THE Dashboard SHALL display a table showing the top 10 countries with largest trade disruptions during wars
10. THE Dashboard SHALL use a 2-column layout with time series and maps on left, comparison and analysis on right

### Requirement 14: Dashboard Interactivity and Filtering

**User Story:** As a dashboard user, I want to filter and drill down into visualizations, so that I can explore specific aspects of the data.

#### Acceptance Criteria

1. THE Dashboard SHALL provide a year range slicer (1950-2024) that filters all visualizations across all pages
2. THE Dashboard SHALL provide a country multi-select slicer that filters all visualizations across all pages
3. THE Dashboard SHALL provide a conflict type slicer (interstate, civil, internationalized civil) that filters all visualizations across all pages
4. THE Dashboard SHALL provide a decade slicer that filters all visualizations across all pages
5. WHEN any filter is applied, THE Dashboard SHALL update all visualizations within 2 seconds
6. WHEN a data point is clicked in any visualization, THE Dashboard SHALL display a tooltip showing: Year, Country, Conflict Status, and relevant metric values
7. WHEN a bar or column is clicked in a chart, THE Dashboard SHALL cross-filter related visualizations
8. THE Dashboard SHALL support drill-down functionality on time-based charts allowing navigation from decade to year to quarter
9. THE Dashboard SHALL provide a "Reset All Filters" button on each page that clears all selections and returns to default view
10. THE Dashboard SHALL maintain filter state when navigating between dashboard pages
11. THE Dashboard SHALL display a filter summary panel showing currently active filters
12. THE Dashboard SHALL sync slicers across all dashboard pages for consistent filtering experience

### Requirement 15: Data Export and Reproducibility

**User Story:** As a researcher, I want to export processed data and analysis scripts, so that I can reproduce results and conduct further analysis.

#### Acceptance Criteria

1. THE Preprocessing_Module SHALL export the Unified_Dataset as a CSV file with UTF-8 encoding
2. THE Preprocessing_Module SHALL export the Unified_Dataset as an RData file for R users
3. THE Preprocessing_Module SHALL export the Unified_Dataset as a Parquet file for efficient storage and compatibility
4. THE System SHALL provide documented R scripts for all data ingestion operations with inline comments
5. THE System SHALL provide documented R scripts for all data cleaning operations with inline comments
6. THE System SHALL provide documented R scripts for all data transformation operations with inline comments
7. THE System SHALL provide documented R scripts for all exploratory data analysis visualizations with inline comments
8. THE EDA_Module SHALL export all generated visualizations in PNG format (300 DPI, 10x6 inches)
9. THE EDA_Module SHALL export all generated visualizations in PDF format for publication quality
10. THE System SHALL generate a data dictionary CSV file documenting all fields in the Unified_Dataset with columns: Field_Name, Data_Type, Description, Source, Example_Value
11. WHEN exports are generated, THE System SHALL include timestamps in filenames (e.g., unified_dataset_20240115_143022.csv)
12. WHEN exports are generated, THE System SHALL create a manifest file listing all exported files with checksums
13. THE System SHALL provide a README file documenting the complete data pipeline and how to reproduce results

### Requirement 16: Dashboard Performance and Usability

**User Story:** As a dashboard user, I want the dashboard to load quickly and respond smoothly, so that I can efficiently explore the data.

#### Acceptance Criteria

1. WHEN the Dashboard is opened, THE Dashboard SHALL load the initial view within 5 seconds on a standard business computer
2. WHEN filters are applied, THE Dashboard SHALL update all visualizations within 2 seconds
3. WHEN navigating between dashboard pages, THE Dashboard SHALL transition within 1 second
4. THE Dashboard SHALL display loading indicators (spinners) during data refresh operations
5. THE Dashboard SHALL be fully functional on screens with minimum resolution of 1920x1080 pixels
6. THE Dashboard SHALL use responsive design to adapt to different screen sizes
7. THE Dashboard SHALL provide clear navigation buttons or tabs between all dashboard pages
8. THE Dashboard SHALL include help tooltips (info icons) explaining key metrics and visualizations
9. THE Dashboard SHALL use consistent fonts (Segoe UI or Arial) and font sizes (titles: 16pt, labels: 10pt) across all pages
10. THE Dashboard SHALL use a consistent color palette: red tones (#D32F2F, #EF5350) for war-related data, blue tones (#1976D2, #42A5F5) for peace-related data, gold (#FFD700) for commodities
11. THE Dashboard SHALL include a title banner on each page with page name and last refresh timestamp
12. THE Dashboard SHALL handle datasets up to 100,000 records without performance degradation

### Requirement 17: Data Governance and Provenance

**User Story:** As a data governance officer, I want to track data sources and transformations, so that I can ensure data quality and compliance.

#### Acceptance Criteria

1. THE System SHALL maintain a data catalog CSV file documenting all data sources with columns: Source_Name, Source_URL, Data_Type, Update_Frequency, Last_Access_Date
2. THE System SHALL log each data import operation with timestamp, source name, record count, and success/failure status
3. THE System SHALL document all transformation operations in a transformation log with columns: Timestamp, Operation_Type, Input_Fields, Output_Fields, Parameters
4. THE System SHALL maintain version history of the Unified_Dataset with version numbers (v1.0, v1.1, etc.) and change descriptions
5. THE System SHALL calculate and store data quality metrics for each imported dataset including: completeness percentage, duplicate count, outlier count, validation error count
6. THE System SHALL generate a data lineage diagram showing how raw data flows through preprocessing to the Unified_Dataset to dashboard visualizations
7. THE System SHALL include metadata in all exported files documenting: creation date, data sources used, preprocessing steps applied, version number
8. THE System SHALL provide an audit trail showing who accessed or modified data files with timestamps
9. THE System SHALL validate that all data sources comply with usage licenses and terms of service
10. THE System SHALL document any assumptions or limitations in data processing in a separate assumptions document

