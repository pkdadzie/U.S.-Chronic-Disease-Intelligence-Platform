# Data Source Information

## CDC Chronic Disease Indicators (CDI)

### Download Options

**Option 1: Direct CSV Download**
https://data.cdc.gov/api/views/g4ie-h725/rows.csv?accessType=DOWNLOAD
File size: ~400 MB

**Option 2: Socrata API (Paginated)**
https://data.cdc.gov/resource/g4ie-h725.json?\$limit=50000&amp;\$offset=0
**Option 3: Dataset Page**
https://data.cdc.gov/Chronic-Disease-Indicators/U-S-Chronic-Disease-Indicators/g4ie-h725

### Why the CSV is not in this repo
The raw data file is ~400 MB, exceeding GitHub's file size limits.

### Column Reference

| # | Original Column | Renamed To | Type | Description |
|---|----------------|------------|------|-------------|
| 1 | YearStart | YearStart | Int | Reporting period start year |
| 2 | YearEnd | YearEnd | Int | Reporting period end year |
| 3 | LocationAbbr | LocationAbbr | Text | 2-letter state abbreviation |
| 4 | LocationDesc | LocationDesc | Text | Full state/territory name |
| 5 | DataSource | DataSource | Text | Originating survey/system |
| 6 | Topic | Topic | Text | Chronic disease category |
| 7 | Question | Question | Text | Specific indicator |
| 8 | Response | Response | Text | Response option (if applicable) |
| 9 | DataValueUnit | DataValueUnit | Text | Unit of measurement |
| 10 | DataValueType | DataValueType | Text | Statistical measure type |
| 11 | DataValue | DataValue | Text | Original text value |
| 12 | DataValueAlt | DataValueNumeric | Number | Numeric value for analysis |
| 13 | DataValueFootnote | DataValueFootnote | Text | Suppression/quality notes |
| 14 | DatavalueFootnoteSymbol | DatavalueFootnoteSymbol | Text | Footnote symbol |
| 15 | LowConfidenceLimit | LowConfidenceLimit | Number | Lower 95% CI |
| 16 | HighConfidenceLimit | HighConfidenceLimit | Number | Upper 95% CI |
| 17 | StratificationCategory1 | StratificationCategory1 | Text | Demographic dimension |
| 18 | Stratification1 | Stratification1 | Text | Demographic subgroup |
| 19 | GeoLocation | Latitude, Longitude | Number | Parsed from POINT format |
| 20 | TopicID | TopicID | Text | Topic identifier |
| 21 | QuestionID | QuestionID | Text | Question identifier |
| 22 | DataValueTypeID | DataValueTypeID | Text | Measure type identifier |
| 23 | StratificationCategoryID1 | StratificationCategoryID1 | Text | Strat category ID |
| 24 | StratificationID1 | StratificationID1 | Text | Stratification ID |
| 25 | LocationID | LocationID | Text | FIPS code |
