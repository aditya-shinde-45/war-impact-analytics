# Implementation Plan: Economic Impact of Global Wars on Financial Markets and Global Economy

## Overview

This implementation plan breaks down the data visualization system into discrete coding tasks. The system will be implemented in R for data preprocessing and exploratory analysis, with Power BI for dashboard visualization. The implementation follows a staged approach: data ingestion → data cleaning → data transformation → dataset integration → exploratory analysis → Power BI dashboard.

## Tasks

- [ ] 1. Set up project structure and dependencies
  - Create directory structure: data/raw, data/processed, data/staging, scripts, outputs, tests
  - Create R project file and configure environment
  - Install required R packages: tidyverse, httr, jsonlite, lubridate, ggplot2, scales, RColorBrewer, testthat, hedgehog
  - Create configuration file for API keys and data source URLs
  - Create logging utility functions
  - _Requirements: 1.1, 1.2, 1.3_

- [ ] 2. Implement data ingestion module
  - [ ] 2.1 Implement CSV import function
    - Write fetch_war_data() function to import UCDP war data from CSV
    - Handle file not found errors and encoding detection
    - Validate column names and data types
    - _Requirements: 1.1, 1.3, 1.4_
  
  - [ ]* 2.2 Write property test for CSV import
    - **Property 1: Data Import Integrity**
    - **Validates: Requirements 1.1, 1.3**
  
  - [ ] 2.3 Implement World Bank API client
    - Write fetch_world_bank_data() function with API authentication
    - Implement rate limiting and retry logic with exponential backoff
    - Parse JSON responses and convert to data frames
    - _Requirements: 1.2, 1.5, 1.8_
  
  - [ ] 2.4 Implement Yahoo Finance API client
    - Write fetch_yahoo_finance_data() function for stock market data
    - Handle API rate limits and connection failures
    - Parse CSV responses from Yahoo Finance
    - _Requirements: 1.2, 1.6_
  
  - [ ] 2.5 Implement commodity data fetcher
    - Write fetch_commodity_data() function for FRED API
    - Implement caching for successful responses
    - Handle API errors gracefully
    - _Requirements: 1.2, 1.7_
  
  - [ ] 2.6 Implement import summary report generator
    - Write function to generate import summary with record counts and timestamps
    - Export summary as CSV and HTML
    - _Requirements: 1.9_
  
  - [ ]* 2.7 Write property test for import summary
    - **Property 2: Import Summary Completeness**
    - **Validates: Requirements 1.9**

- [ ] 3. Checkpoint - Verify data ingestion
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 4. Implement data cleaning module
  - [ ] 4.1 Implement missing value handler
    - Write handle_missing_values() function with strategy parameter
    - Implement forward-fill for time-series data
    - Implement mean imputation for cross-sectional data
    - Flag columns with >30% missing values
    - _Requirements: 2.1, 2.2_
  
  - [ ]* 4.2 Write property test for missing value handling
    - **Property 3: Missing Value Imputation Strategy**
    - **Validates: Requirements 2.1**
  
  - [ ] 4.3 Implement duplicate removal function
    - Write remove_duplicates() function with composite key support
    - Keep most recent record based on timestamp or quality score
    - _Requirements: 2.3_
  
  - [ ]* 4.4 Write property test for duplicate removal
    - **Property 4: Duplicate Removal Consistency**
    - **Validates: Requirements 2.3**
  
  - [ ] 4.5 Implement date standardization function
    - Write standardize_dates() function to parse multiple date formats
    - Convert all dates to ISO 8601 format (YYYY-MM-DD)
    - Handle unparseable dates by setting to NA and logging
    - _Requirements: 2.4_
  
  - [ ]* 4.6 Write property test for date standardization
    - **Property 5: Date Format Standardization**
    - **Validates: Requirements 2.4**
  
  - [ ] 4.7 Implement outlier detection function
    - Write detect_outliers() function using IQR method
    - Flag values beyond Q1 - 1.5*IQR and Q3 + 1.5*IQR
    - Generate outlier report
    - _Requirements: 2.5, 2.6_
  
  - [ ]* 4.8 Write property test for outlier detection
    - **Property 6: Outlier Detection Accuracy**
    - **Validates: Requirements 2.6**
  
  - [ ] 4.9 Implement data validation function
    - Write validate_data() function to check required fields
    - Validate year range (1950-2024) and country codes (ISO 3166-1 alpha-3)
    - Validate data types and value ranges
    - _Requirements: 2.7, 2.8, 2.9_
  
  - [ ]* 4.10 Write property test for required field validation
    - **Property 7: Required Field Validation**
    - **Validates: Requirements 2.7**
  
  - [ ] 4.11 Implement data quality report generator
    - Write function to generate quality report with missing values, duplicates, outliers, validation errors
    - Export report as CSV and HTML
    - _Requirements: 2.10_
  
  - [ ]* 4.12 Write property test for quality report
    - **Property 8: Data Quality Report Completeness**
    - **Validates: Requirements 2.10**

- [ ] 5. Checkpoint - Verify data cleaning
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 6. Implement data transformation module
  - [ ] 6.1 Implement normalization function
    - Write normalize_columns() function with min-max and z-score methods
    - Handle edge cases (single value, all same values)
    - _Requirements: 3.1_
  
  - [ ]* 6.2 Write property test for normalization
    - **Property 9: Min-Max Normalization Bounds**
    - **Validates: Requirements 3.1**
  
  - [ ] 6.3 Implement currency conversion function
    - Write convert_to_usd() function using historical exchange rates
    - Handle missing exchange rates
    - _Requirements: 3.2_
  
  - [ ] 6.4 Implement percentage standardization function
    - Write function to standardize percentage formats to decimal representation
    - Handle both decimal (0.05) and whole number (5) inputs
    - _Requirements: 3.3_
  
  - [ ]* 6.5 Write property test for percentage standardization
    - **Property 10: Percentage Format Standardization**
    - **Validates: Requirements 3.3**
  
  - [ ] 6.6 Implement derived metric calculators
    - Write calculate_yoy_growth() function for year-over-year growth rates
    - Write calculate_annual_returns() function for stock index returns
    - Handle division by zero and missing values
    - _Requirements: 3.4, 3.5_
  
  - [ ]* 6.7 Write property test for derived metrics
    - **Property 11: Derived Metric Calculation Accuracy**
    - **Validates: Requirements 3.4, 3.5**
  
  - [ ] 6.8 Implement temporal aggregation function
    - Write aggregate_to_yearly() function to aggregate daily/monthly data to yearly
    - Support multiple aggregation functions (mean, sum, last)
    - _Requirements: 3.6, 3.7_
  
  - [ ]* 6.9 Write property test for temporal aggregation
    - **Property 13: Temporal Aggregation Consistency**
    - **Validates: Requirements 4.1**
  
  - [ ] 6.10 Implement war intensity scoring function
    - Write calculate_war_intensity() function based on conflict type and duration
    - Ensure score is in range [0, 10]
    - _Requirements: 3.8, 3.9_
  
  - [ ]* 6.11 Write property test for war intensity scoring
    - **Property 12: War Intensity Score Range**
    - **Validates: Requirements 3.8**

- [ ] 7. Checkpoint - Verify data transformation
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 8. Implement dataset integration module
  - [ ] 8.1 Implement dataset alignment function
    - Write align_to_yearly() function to align datasets to common time dimension
    - Extract year from dates and aggregate appropriately
    - _Requirements: 4.1_
  
  - [ ] 8.2 Implement dataset merging function
    - Write merge_datasets() function to perform left joins on (year, country)
    - Merge war, economic, financial, and commodity datasets
    - Handle mismatched keys and missing values
    - _Requirements: 4.2, 4.3, 4.4, 4.5_
  
  - [ ]* 8.3 Write property test for composite key joins
    - **Property 14: Composite Key Join Correctness**
    - **Validates: Requirements 4.2**
  
  - [ ] 8.4 Implement data quality score calculator
    - Write calculate_quality_score() function to compute completeness ratio
    - Add Data_Quality_Score column to unified dataset
    - _Requirements: 4.7_
  
  - [ ]* 8.5 Write property test for quality score
    - **Property 15: Data Quality Score Calculation**
    - **Validates: Requirements 4.7**
  
  - [ ] 8.6 Implement provenance tracking
    - Add source provenance columns indicating which datasets contributed
    - Document data lineage
    - _Requirements: 4.8_
  
  - [ ] 8.7 Implement unified dataset validation
    - Validate minimum record count (1000) and time span (50 years)
    - Validate schema matches expected structure
    - _Requirements: 4.9_
  
  - [ ] 8.8 Implement unified dataset export
    - Export unified dataset as CSV, RData, and Parquet formats
    - Include timestamps in filenames
    - _Requirements: 4.10_
  
  - [ ]* 8.9 Write property test for CSV export
    - **Property 23: CSV Export Format Compliance**
    - **Validates: Requirements 15.1**
  
  - [ ]* 8.10 Write property test for filename timestamps
    - **Property 25: Filename Timestamp Format**
    - **Validates: Requirements 15.11**

- [ ] 9. Checkpoint - Verify dataset integration
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 10. Implement exploratory data analysis module
  - [ ] 10.1 Implement summary statistics generator
    - Write generate_summary_stats() function to calculate mean, median, sd, min, max, quartiles
    - Generate frequency tables for categorical variables
    - Export summary statistics as CSV and HTML
    - _Requirements: 5.1, 5.2, 5.3, 5.7, 5.8_
  
  - [ ]* 10.2 Write property test for summary statistics
    - **Property 16: Summary Statistics Correctness**
    - **Validates: Requirements 5.1**
  
  - [ ] 10.3 Implement correlation matrix generator
    - Write generate_correlation_matrix() function for numeric variables
    - Handle missing values with pairwise complete observations
    - _Requirements: 5.4_
  
  - [ ]* 10.4 Write property test for correlation matrix
    - **Property 17: Correlation Matrix Bounds**
    - **Validates: Requirements 5.4**
  
  - [ ] 10.5 Implement war vs peace comparison calculator
    - Calculate average economic indicators during war periods vs peacetime
    - _Requirements: 5.6_

- [ ] 11. Implement visualization functions
  - [ ] 11.1 Set up visualization theme and color palette
    - Define custom ggplot2 theme based on theme_minimal()
    - Define color palette: red (#D32F2F) for war, blue (#1976D2) for peace, gold (#FFD700) for commodities
    - _Requirements: 6.9_
  
  - [ ] 11.2 Implement bar chart generator for wars by year
    - Write function to create bar chart with x-axis (year) and y-axis (count)
    - Apply consistent theme and colors
    - _Requirements: 6.1_
  
  - [ ] 11.3 Implement line chart generators for economic indicators
    - Write functions to create line charts comparing GDP growth and inflation during war vs peace
    - Use red line for war periods, blue line for peace periods
    - _Requirements: 6.2, 6.3_
  
  - [ ] 11.4 Implement line chart generators for financial markets
    - Write functions to create line charts for stock indices with war period shading
    - Add shaded rectangles (geom_rect) for war periods
    - _Requirements: 6.4, 7.1, 7.2, 7.3, 7.4_
  
  - [ ]* 11.5 Write property test for war period overlays
    - **Property 20: War Period Overlay Presence**
    - **Validates: Requirements 7.5**
  
  - [ ] 11.6 Implement line chart generators for commodities
    - Write functions to create line charts for gold, silver, and oil prices with war period shading
    - _Requirements: 6.5, 7.1, 7.2, 7.3, 7.4_
  
  - [ ] 11.7 Implement scatter plot generators
    - Write functions to create scatter plots showing correlations between war intensity and economic indicators
    - Add regression lines with geom_smooth(method="lm")
    - Display correlation coefficient in subtitle
    - _Requirements: 6.6, 6.7, 6.8_
  
  - [ ] 11.8 Implement time series plot generator with moving averages
    - Write function to add 5-year and 10-year moving averages to time series plots
    - Annotate major war events on plots
    - _Requirements: 7.6, 7.7_
  
  - [ ] 11.9 Implement visualization export function
    - Write export_visualizations() function to save plots as PNG (300 DPI, 10x6 inches) and PDF
    - _Requirements: 6.11, 6.12_
  
  - [ ]* 11.10 Write property test for visualization export
    - **Property 19: Visualization Export Specifications**
    - **Validates: Requirements 6.11**
  
  - [ ]* 11.11 Write property test for theme consistency
    - **Property 18: Visualization Theme Consistency**
    - **Validates: Requirements 6.9**

- [ ] 12. Checkpoint - Verify exploratory analysis
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 13. Implement data export and documentation
  - [ ] 13.1 Implement data dictionary generator
    - Write function to generate data dictionary with Field_Name, Data_Type, Description, Source, Example_Value
    - Export as CSV
    - _Requirements: 15.6, 15.10_
  
  - [ ]* 13.2 Write property test for data dictionary
    - **Property 24: Data Dictionary Completeness**
    - **Validates: Requirements 15.10**
  
  - [ ] 13.3 Implement data catalog generator
    - Write function to generate data catalog documenting all data sources
    - Include Source_Name, Source_URL, Data_Type, Update_Frequency, Last_Access_Date
    - _Requirements: 17.1_
  
  - [ ]* 13.4 Write property test for data catalog
    - **Property 26: Data Catalog Completeness**
    - **Validates: Requirements 17.1**
  
  - [ ] 13.5 Implement version history tracker
    - Write function to track version history with version numbers and change descriptions
    - Use semantic versioning
    - _Requirements: 17.4_
  
  - [ ]* 13.6 Write property test for version history
    - **Property 27: Version History Tracking**
    - **Validates: Requirements 17.4**
  
  - [ ] 13.7 Implement manifest file generator
    - Write function to create manifest file listing all exported files with checksums
    - _Requirements: 15.12_
  
  - [ ] 13.8 Create README documentation
    - Document complete data pipeline and reproduction steps
    - Include setup instructions and dependencies
    - _Requirements: 15.13_

- [ ] 14. Implement Power BI data model
  - [ ] 14.1 Create dimension tables
    - Create DimDate table with Year, Quarter, Decade, IsWarYear columns
    - Create DimCountry table with Country_Code, Country_Name, Region, Continent columns
    - Create DimConflict table with Conflict_Type, Conflict_Description columns
    - _Requirements: 8.2, 8.3, 8.4_
  
  - [ ] 14.2 Import unified dataset into Power BI
    - Import unified dataset CSV as FactUnifiedData table
    - Set appropriate data types for all columns
    - _Requirements: 8.1_
  
  - [ ] 14.3 Create relationships in Power BI
    - Create one-to-many relationship: DimDate[Year] → FactUnifiedData[Year]
    - Create one-to-many relationship: DimCountry[Country_Code] → FactUnifiedData[Country]
    - Create one-to-many relationship: DimConflict[Conflict_Type] → FactUnifiedData[Conflict_Type]
    - Set filter direction to single direction
    - _Requirements: 8.5, 8.6, 8.7_
  
  - [ ] 14.4 Create DAX measures
    - Create measures: Average GDP Growth, Average Inflation Rate, Average Market Return, War Count
    - Create measures: GDP Growth During Wars, GDP Growth During Peace, Inflation During Wars, Inflation During Peace
    - Create measures: Market Volatility, Gold Price Change Percentage
    - _Requirements: 8.8, 8.9_
  
  - [ ] 14.5 Optimize data model
    - Remove unused columns
    - Set appropriate data types
    - Create hierarchies for drill-down (Decade → Year)
    - _Requirements: 8.10_

- [ ] 15. Create Power BI dashboard pages
  - [ ] 15.1 Create Global War Overview page
    - Add filled map visualization colored by conflict years
    - Add KPI cards: Total Conflicts, Countries Affected, Average Duration, Most Recent Year
    - Add column chart: wars by year
    - Add stacked bar chart: conflict types by decade
    - Apply consistent color scheme and layout
    - _Requirements: 9.1, 9.2, 9.3, 9.4, 9.6, 9.7, 9.8, 9.9_
  
  - [ ]* 15.2 Write unit test for KPI calculations
    - **Property 22: KPI Aggregation Accuracy**
    - **Validates: Requirements 9.6**
  
  - [ ] 15.3 Create Economic Impact Analysis page
    - Add KPI cards: GDP War, GDP Peace, Inflation War, Inflation Peace
    - Add line charts comparing GDP growth and inflation during war vs peace
    - Add clustered column chart comparing all economic indicators
    - Apply conditional formatting (red for negative, green for positive)
    - _Requirements: 10.1, 10.2, 10.3, 10.4, 10.5, 10.8, 10.9, 10.10, 10.11_
  
  - [ ] 15.4 Create Financial Market Impact page
    - Add KPI cards: Return War, Return Peace, Volatility War, Volatility Peace
    - Add line charts for S&P 500, NASDAQ, NIFTY 50, Shanghai Composite with war shading
    - Add clustered column chart comparing indices
    - Add scatter plot: war intensity vs market returns
    - _Requirements: 11.1, 11.2, 11.3, 11.4, 11.5, 11.6, 11.7, 11.9, 11.10, 11.11_
  
  - [ ]* 15.5 Write unit test for volatility calculation
    - **Property 21: Statistical Metric Calculations (volatility component)**
    - **Validates: Requirements 11.6**
  
  - [ ] 15.6 Create Commodity Price Analysis page
    - Add KPI cards: Gold War, Gold Peace, Oil War, Oil Peace
    - Add line charts for gold, silver, and oil prices with war shading
    - Add clustered column chart comparing commodities
    - Add scatter plots: war intensity vs commodity prices
    - _Requirements: 12.1, 12.2, 12.3, 12.4, 12.5, 12.6, 12.7, 12.8, 12.10, 12.11, 12.12_
  
  - [ ]* 15.7 Write unit test for price change calculations
    - **Property 21: Statistical Metric Calculations (price change component)**
    - **Validates: Requirements 12.5**
  
  - [ ] 15.8 Create Global Trade Impact page
    - Add KPI cards: Trade War, Trade Peace, Percentage Change, Most Affected Country
    - Add line chart for trade volume with war shading
    - Add map visualization showing trade volume by country
    - Add clustered column chart comparing war vs peace
    - Add scatter plot: war intensity vs trade volume
    - _Requirements: 13.1, 13.2, 13.3, 13.4, 13.5, 13.6, 13.7, 13.8, 13.9, 13.10_
  
  - [ ]* 15.9 Write unit test for trade volume change calculations
    - **Property 21: Statistical Metric Calculations (trade volume component)**
    - **Validates: Requirements 13.6**

- [ ] 16. Implement dashboard interactivity
  - [ ] 16.1 Create global filters
    - Add year range slicer (1950-2024)
    - Add country multi-select slicer with search
    - Add conflict type slicer (radio buttons)
    - Add decade slicer (buttons)
    - Sync slicers across all pages
    - _Requirements: 14.1, 14.2, 14.3, 14.4, 14.12_
  
  - [ ] 16.2 Configure cross-filtering
    - Enable cross-filtering between visuals on same page
    - Configure map to filter other visuals when country is clicked
    - Configure charts to filter when data points are clicked
    - _Requirements: 14.7_
  
  - [ ] 16.3 Configure drill-down functionality
    - Enable drill-down on time-based charts (decade → year)
    - _Requirements: 14.8_
  
  - [ ] 16.4 Create custom tooltips
    - Design tooltips showing: Year, Country, Conflict Status, Metric Value
    - Add sparklines to tooltips showing trends
    - _Requirements: 14.6_
  
  - [ ] 16.5 Add reset filters button
    - Add "Reset All Filters" button on each page
    - Configure button to clear all selections
    - _Requirements: 14.9_
  
  - [ ] 16.6 Add filter summary panel
    - Display currently active filters on each page
    - _Requirements: 14.11_

- [ ] 17. Implement dashboard performance and usability features
  - [ ] 17.1 Optimize dashboard performance
    - Test load time (<5 seconds) and filter response time (<2 seconds)
    - Optimize visuals and data model if needed
    - _Requirements: 16.1, 16.2, 16.3_
  
  - [ ] 17.2 Add loading indicators
    - Configure loading spinners for data refresh operations
    - _Requirements: 16.4_
  
  - [ ] 17.3 Configure responsive design
    - Test dashboard on 1920x1080 resolution
    - Adjust layouts for responsiveness
    - _Requirements: 16.5, 16.6_
  
  - [ ] 17.4 Add navigation and help
    - Add clear navigation buttons/tabs between pages
    - Add help tooltips (info icons) explaining metrics
    - _Requirements: 16.7, 16.8_
  
  - [ ] 17.5 Apply consistent styling
    - Apply consistent fonts (Segoe UI, titles: 16pt, labels: 10pt)
    - Apply consistent color palette across all pages
    - Add title banner with page name and last refresh timestamp
    - _Requirements: 16.9, 16.10, 16.11_

- [ ] 18. Final integration and testing
  - [ ] 18.1 Run end-to-end pipeline test
    - Execute complete pipeline from data ingestion to dashboard
    - Verify all intermediate files are created correctly
    - Verify unified dataset has expected structure and content
    - _Requirements: All_
  
  - [ ]* 18.2 Run all property tests
    - Execute all 27 property tests with 100 iterations each
    - Document any failures and fix issues
    - _Requirements: All testable properties_
  
  - [ ]* 18.3 Run all unit tests
    - Execute complete unit test suite
    - Verify >80% code coverage
    - _Requirements: All_
  
  - [ ] 18.4 Perform manual dashboard testing
    - Complete manual testing checklist for Power BI dashboard
    - Test all interactions, filters, and drill-downs
    - Verify performance requirements are met
    - _Requirements: 8.x, 9.x, 10.x, 11.x, 12.x, 13.x, 14.x, 16.x_
  
  - [ ] 18.5 Generate final documentation
    - Generate all reports: import summary, data quality, summary statistics
    - Generate data dictionary and data catalog
    - Generate README with complete instructions
    - _Requirements: 15.x, 17.x_

- [ ] 19. Final checkpoint - Complete system verification
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional property-based and unit tests that can be skipped for faster MVP
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation throughout implementation
- Property tests validate universal correctness properties with 100+ iterations
- Unit tests validate specific examples and edge cases
- The implementation uses R for all data processing and analysis, with Power BI for visualization
- All R scripts should include inline comments and follow tidyverse style guide
- All visualizations should follow the consistent theme and color palette defined in the design

