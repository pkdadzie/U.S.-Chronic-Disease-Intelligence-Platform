# 🏥 U.S. Chronic Disease Intelligence Platform

> A comprehensive Power BI analytics solution for exploring 7 years of U.S. chronic disease indicators across 50 states, 17 condition categories, and multiple demographic dimensions.

![Dashboard Preview](screenshots/01_executive_overview.png)

[![Power BI](https://img.shields.io/badge/Power%20BI-October%202025-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Data Source](https://img.shields.io/badge/Source-CDC%20Open%20Data-0078D4?style=for-the-badge)](https://data.cdc.gov/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)
[![DAX Measures](https://img.shields.io/badge/DAX%20Measures-80+-blueviolet?style=for-the-badge)](#-dax-measures)

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Dashboard Pages](#-dashboard-pages)
- [Data Architecture](#-data-architecture)
- [DAX Measures](#-dax-measures)
- [Data Source](#-data-source)
- [Project Structure](#-project-structure)
- [Methodology Notes](#-methodology-notes)
- [License](#-license)
- [Contact](#-contact)

---

## 🎯 Overview

This project transforms the CDC's Chronic Disease Indicators (CDI) dataset — containing **1.2M+ records** spanning **2001–2023** — into an interactive intelligence platform that enables public health analysts, researchers, and policymakers to:

- **Monitor** national and state-level chronic disease prevalence and mortality rates
- **Compare** states against national benchmarks with statistical significance testing
- **Identify** racial, ethnic, and gender health disparities with quantified disparity indices
- **Track** temporal trends including COVID-19 impact analysis
- **Assess** data quality and statistical reliability of reported indicators

### The Problem

The CDC CDI dataset is one of the richest public health datasets in the U.S., but its raw form — a flat CSV with 34 columns, mixed measure types, suppressed values, and complex stratifications — makes it nearly unusable for rapid analysis. No single view tells you which conditions are worsening, where disparities are worst, or which states are improving.

### The Solution

A star-schema-modeled Power BI platform with 80+ purpose-built DAX measures, 6 interactive pages, drillthrough navigation, custom tooltips, and row-level security — designed to surface actionable public health insights in seconds.

---

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| 🗺️ **Geographic Analysis** | Filled maps with conditional formatting, state rankings, percentiles, and quintile classification |
| 📊 **80+ DAX Measures** | Prevalence, rates, YoY change, CAGR, disparity indices, confidence intervals, statistical distribution |
| 🏥 **17 Condition Categories** | Cardiovascular, cancer, diabetes, respiratory, mental health, substance use, and more |
| 👥 **Health Equity Engine** | Racial Disparity Index, Black-White ratios, gender gap analysis, most/least affected group identification |
| 📈 **Time Intelligence** | Year-over-year, period change, COVID impact analysis, CAGR, small multiples trend view |
| 🔬 **Statistical Rigor** | 95% CI display, statistical significance testing vs. national benchmarks, data reliability scoring |
| 🎯 **Dynamic Measure Selection** | Disconnected slicer pattern — switch between prevalence, rates, counts, and means on the fly |

| 📱 **Custom Tooltips** | Rich hover cards with mini trend lines, rank, CI, quintile, and national comparison |


---

## 📄 Dashboard Pages

### Page 1: Executive Overview
> High-level national snapshot with geographic distribution, top conditions, and trend overview.

![Executive Overview](screenshots/01_executive_overview.png)

**Key Visuals:**
- 5 KPI cards (Indicators Tracked, States Reporting, National Average, YoY Change, Equity Status)
- U.S. filled map with custom state tooltip
- Top 10 conditions bar chart
- National trend line by disease category
- Condition landscape treemap

**Interactivity:** Click any state on the map → filters all visuals. Click a condition bar → drillthrough to Condition Detail.

---

### Page 2: Geographic Analysis
> State-by-state comparison with rankings, distribution statistics, and regional patterns.

![Geographic Analysis](screenshots/02_geographic_analysis.png)

**Key Visuals:**
- Diverging color map (green = better than national, red = worse)
- State ranking table with quintile badges
- Regional comparison bar chart
- Distribution statistics (median, IQR, std dev, CV)

---

### Page 3: Condition Deep-Dive (Drillthrough)
> Activated by right-clicking any condition on other pages. Comprehensive single-condition analysis.

![Condition Detail](screenshots/03_condition_detail.png)

**Key Visuals:**
- Condition-specific KPIs (national average, best/worst state, trend, disparity level)
- Multi-indicator trend lines
- Gender and race/ethnicity breakdown bars
- Full state detail table with 95% CI and statistical significance

**Technical Note:** This page uses Power BI's drillthrough feature on `fact_CDI[Topic]`. The back button auto-navigates to the source page.

---

### Page 4: Health Equity Analysis
> Quantified disparity measurement across racial/ethnic and gender dimensions.

![Health Equity](screenshots/04_health_equity.png)

**Key Visuals:**
- Racial Disparity Index card with severity classification
- Most/Least affected group identification
- Cross-condition racial comparison (grouped bars)
- Decomposition tree (what drives highest prevalence?)
- Disparity heatmap (matrix with conditional formatting)

**Methodology:** The Racial Disparity Index is calculated as `(MaxGroupValue - MinGroupValue) / MinGroupValue` across 5 major racial/ethnic groups, requiring ≥3 groups with valid data.

---

### Page 5: Trend Analysis
> Temporal patterns, improvement/worsening identification, and COVID impact assessment.

![Trend Analysis](screenshots/05_trend_analysis.png)

**Key Visuals:**
- Small multiples line charts (one per condition)
- Most improved / most worsened bar charts
- Growth rate table with CAGR and COVID impact columns

---

## 🏗️ Data Architecture

### Star Schema Design

The data model uses a star schema with a central fact table and four dimension tables:

- **fact_CDI**: Contains the measure values (DataValueNumeric), confidence intervals, and stratification keys
- **dim_Date**: Year, decade, analysis period, and COVID era classifications
- **dim_Location**: State/territory descriptors, geographic codes, and metadata
- **dim_Stratification**: Demographic group classifications (Overall, Gender, Race/Ethnicity, Age)
- **MeasureSelector**: Disconnected table enabling dynamic measure switching
### Relationships

| From (Many) | To (One) | Cardinality | Cross-Filter | Active |
|-------------|----------|-------------|--------------|--------|
| `fact_CDI[YearKey]` | `dim_Date[Year]` | Many:1 | Single | ✅ |
| `fact_CDI[LocationKey]` | `dim_Location[LocationAbbr]` | Many:1 | Single | ✅ |
| `fact_CDI[StratKey]` | `dim_Stratification[StratificationID1]` | Many:1 | Single | ✅ |
| `MeasureSelector` | *(none — disconnected)* | — | — | — |

> **Design Decision:** `dim_Topic` is used as a reference table without a direct relationship. The topic's composite grain (`QuestionID` + `DataValueTypeID`) doesn't map cleanly to a single foreign key in the fact table. Filtering is done directly on `fact_CDI[Topic]` and `fact_CDI[Question]`.
### Data Flow

The transformation pipeline follows this sequence:

1. **CDC CSV Download** → Raw data from data.cdc.gov
2. **Power Query (M)** → Data cleaning, transformation, and table structure
3. **Star Schema** → Normalized tables (fact + dimensions)
4. **DAX Measures** → 80+ calculated measures organized by category
5. **Visuals** → Six interactive dashboard pages with drillthrough navigation
---

## 📐 DAX Measures

### Measure Categories (80+ total)

<details>
📊 Base Measures (8)

| Measure | Description | Formula Summary |
|---------|-------------|-----------------|
| `Value` | Average of all numeric values in context | `AVERAGE(fact_CDI[DataValueNumeric])` |
| `Record Count` | Total rows in current filter context | `COUNTROWS(fact_CDI)` |
| `Records with Data` | Rows where DataValueNumeric is not null | `CALCULATE(COUNTROWS(...), HasData = TRUE)` |
| `Data Completeness` | % of records with actual values | `DIVIDE([Records with Data], [Record Count])` |
| `States Reporting` | Distinct states with data (excludes "US") | `DISTINCTCOUNT(LocationAbbr)` filtered |
| `Indicator Count` | Distinct QuestionIDs in context | `DISTINCTCOUNT(QuestionID)` |
| `Topic Count` | Distinct TopicIDs in context | `DISTINCTCOUNT(TopicID)` |
| `Years of Data` | Distinct years with data | `DISTINCTCOUNT(YearStart)` filtered |

</details>

<details>
📈 Prevalence Measures (10)

| Measure | Description | Key Pattern |
|---------|-------------|-------------|
| `Prevalence AgeAdj` | Age-adjusted prevalence average | Filters `DataValueType = "Age-adjusted Prevalence"` |
| `Prevalence Crude` | Crude prevalence average | Filters `DataValueType = "Crude Prevalence"` |
| `Prevalence Overall` | Age-adjusted + Overall stratification | Two-filter CALCULATE |
| `Prevalence National` | US-level benchmark | Uses `REMOVEFILTERS(dim_Location)` + `LocationAbbr = "US"` |
| `Prevalence vs National` | Absolute point difference from national | `State - National` |
| `Prevalence vs National Pct` | Relative % difference | `DIVIDE(difference, national)` |
| `Status vs National` | Traffic light classification | 5-level SWITCH on % difference |
| `Status vs National Score` | Numeric score (1-5) for conditional formatting | Maps to status levels |
| `Prevalence Display` | Formatted string with % symbol | `FORMAT(value, "0.0") & "%"` |

**Critical Pattern — `REMOVEFILTERS`:**
```dax
Prevalence National = 
CALCULATE(
    AVERAGE(fact_CDI[DataValueNumeric]),
    fact_CDI[DataValueType] = "Age-adjusted Prevalence",
    fact_CDI[Stratification1] = "Overall",
    fact_CDI[LocationAbbr] = "US",
    REMOVEFILTERS(dim_Location)  -- Without this, state slicers block the US row
)
```
</details>

<details>
<summary>📉 Rate Measures (7)</summary>

| Measure | Description |
|---------|-------------|
| `Rate AgeAdj` | Age-adjusted rate average |
| `Rate Crude` | Crude rate average |
| `Rate Overall` | Age-adjusted + Overall |
| `Rate National` | US benchmark with REMOVEFILTERS |
| `Rate vs National` | Absolute difference |
| `Rate vs National Pct` | Relative difference |
| `Rate Display` | Formatted "X.X per 100K" string |

</details>
<details>
<summary>⏰ Time Intelligence (16)</summary>

| Measure | Description | Key Pattern |
|---------|-------------|-------------|
| `Prevalence PY` | Previous year value | REMOVEFILTERS(dim_Date) + Year = Current - 1 |
| `Rate PY` | Previous year rate | Same pattern |
| `Prevalence YoY Change` | Year-over-year absolute change | Current - Prior |
| `Prevalence YoY Pct` | Year-over-year % change | DIVIDE(change, prior) |
| `Rate YoY Change / Pct` | Rate equivalents | Same patterns |
| `YoY Indicator` | Formatted "▲ +X.X (+X.X%)" string | SWITCH with Unicode arrows |
| `Trend Direction` | Numeric (-2 to +2) for conditional formatting | Maps change magnitude |
| `Prevalence CAGR` | Compound annual growth rate | POWER(end/start, 1/years) - 1 |
| `First/Latest Year Value` | Period endpoint values | MIN/MAX(Year) with REMOVEFILTERS |
| `Total Period Change / Pct` | Full-period absolute and % change | End - Start |
| `Pre/Post COVID Avg` | 2017-2019 vs 2020+ averages | Year range filters |
| `COVID Impact / Pct` | COVID era change | Post - Pre |

</details>
<details>
<summary>🏆 Ranking Measures (10)</summary>

| Measure | Description | Key Pattern |
|---------|-------------|-------------|
| `State Rank Worst` | Rank by highest prevalence (1 = worst) | Manual COUNTROWS + FILTER |
| `State Rank Best` | Rank by lowest prevalence (1 = best) | Inverse ranking |
| `State Rank Worst v2` | Simpler RANKX version | RANKX(ALL(...), ..., DESC, DENSE) |
| `Condition Rank` | Rank conditions by national prevalence | RANKX over ALL(Topic) |
| `State Percentile` | 0-100 percentile position | (Rank-1)/(Total-1) * 100 |
| `State Quintile` | Q1-Q5 categorical classification | SWITCH on percentile ranges |
| `Best/Worst State Name` | State with min/max prevalence | MINX/MAXX over ALL states |
| `Best/Worst State Value` | The actual min/max values | Companion to name measures |
| `Improvement Rank` | Rank by total period change | RANKX ASC on change |

</details>
<details>
<summary>⚖️ Health Equity & Disparity (14)</summary>

| Measure | Description |
|---------|-------------|
| `Prevalence Male/Female` | Gender-specific prevalence with REMOVEFILTERS(dim_Stratification) |
| `Gender Gap / Gap Abs` | Male - Female difference |
| `Gender Ratio` | Male / Female ratio |
| `Gender Higher Group` | Text classification of which gender is higher |
| `Racial Disparity Index` | (Max - Min) / Min across 5 racial groups |
| `Most/Least Affected Race` | Group identification via MAXX/MINX |
| `Disparity Severity / Score` | 5-level text and numeric classification |
| `Black White Gap / Ratio` | Specific Black NH vs White NH comparison |
| `Hispanic White Gap` | Hispanic vs White NH comparison |

</details>
<details>
<summary>📊 Confidence Intervals & Statistics (14)</summary>

| Measure | Description |
|---------|-------------|
| `Lower/Upper CI` | Average confidence limits |
| `CI Width` | Upper - Lower |
| `CI Error Below/Above` | Value - Lower, Upper - Value |
| `CI Relative Width` | Width / Value (precision indicator) |
| `Data Reliability` | 4-level classification based on CI width |
| `Statistically Different from National` | CI-based significance test |
| `Median/Min/Max State Value` | Distribution statistics |
| `State Range / Std Dev / CV` | Spread measures across states |
| `Geographic Variation` | 3-level classification based on CV |
| `State Q1/Q3/IQR` | Quartile-based distribution |

</details>
<details>
<summary>🔄 Dynamic Measures (7)</summary>

| Measure | Description |
|---------|-------------|
| `Selected Value` | Dynamic measure based on MeasureSelector slicer |
| `Selected Value Safe` | Fallback with partial string matching |
| `Selected Value National` | Dynamic national benchmark |
| `Selected vs National / Pct` | Dynamic comparison |
| `Selected Measure Name/Unit` | Label measures for titles |
| `Dynamic Title / Subtitle` | Context-aware page headers |

</details>
<details>
<summary>🧭 Navigation (8)</summary>

| Measure | Description |
|---------|-------------|
| `Title Executive/Condition/Geographic/Disparities` | Page-specific dynamic titles |
| `Subtitle Executive` | Record count + states + completeness summary |
| `Last Updated Text` | Data currency indicator |
| `Data Quality Warning` | Conditional warning when completeness < 50% |
| `Condition Subtitle` | ICD-10 chapter + HP2030 priority status |

</details>

## 📊 Data Source

| Attribute | Detail |
|-----------|--------|
| Dataset | U.S. Chronic Disease Indicators (CDI) |
| Provider | CDC National Center for Chronic Disease Prevention and Health Promotion |
| Portal | data.cdc.gov |
| Time Span | 2015–2023 |
| Geography | 50 states + DC + territories + national |
| Conditions | 17 chronic disease topics, 124+ indicators |
| Stratifications | Overall, Gender, Race/Ethnicity, Age groups |
| Update Frequency | Annual |
| License | Public domain (U.S. Government work) |
> 📄 Full data dictionary available in data/README.md

## 📚 Methodology Notes
### Age-Adjusted Rates
Age-adjusted rates use the 2000 U.S. standard population to enable fair comparison across states with different age distributions. Without age adjustment, a state with an older population (e.g., Florida) would appear to have higher disease rates simply due to demographics.
### Data Suppression
Values are suppressed by CDC when:
•	Sample size < 50
•	Relative standard error > 30%
•	Risk of individual identification (small cell sizes)
Suppressed records are excluded from analytical measures but counted in completeness metrics.
### Confidence Intervals
95% confidence intervals indicate the range within which the true population value likely falls. The platform uses CI overlap with the national value as a proxy for statistical significance:
•	Significantly Higher: State's lower CI bound > national value
•	Significantly Lower: State's upper CI bound < national value
•	Not Significantly Different: CI includes the national value
### Racial Disparity Index
RDI = (Highest Group Value - Lowest Group Value) / Lowest Group Value
Calculated across 5 major groups: White NH, Black NH, Hispanic, Asian/PI, AI/AN. Requires ≥3 groups with valid data to avoid misleading results from sparse data.

---

## 📜 License

This project is licensed under the MIT License — see the LICENSE file for details.
The underlying CDC data is in the public domain (U.S. Government work, 17 U.S.C. § 105).

## 📬 Contact

Paul Dadzie



