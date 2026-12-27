
# U.S. Domestic Flight Reliability Analysis (2021–2025)

![SQL](https://img.shields.io/badge/SQL-025E8C?style=flat-square)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat-square)
![ETL](https://img.shields.io/badge/ETL-Data_Engineering-555555?style=flat-square)

An end-to-end data analytics project investigating the factors associated with domestic flight reliability in the United States. Using over 33.65 million flight records, this project combines large-scale data integration, SQL-based statistical analysis, competitive performance benchmarking, and Tableau visualizations to identify patterns in airline and airport performance.

**[View Full Analytical Report](report/Flight_Reliability_Report.pdf)** | **[Access Complete Project Archive](YOUR_GOOGLE_DRIVE_LINK)**

## Project at a Glance

| Metric | Scale |
|---|---:|
| Flight records processed | 33,653,101 |
| Monthly source datasets | 60 |
| Study period | January 2021 – December 2025 |
| Reporting airlines analyzed | 17 |
| Qualifying departure airports | 66 |
| Qualifying directional routes | 2,220 |
| Matched-peer flight observations | 6,939,797 |
| National flight reliability | 77.97% |

## Project Objectives

Conventional airline performance rankings often overlook differences in route networks, departure schedules, and operating environments. This project investigates whether these characteristics are associated with meaningful differences in flight reliability.

The analysis addresses four primary questions:

- Which airlines demonstrate the highest overall reliability, and how do rankings change when comparing airlines under similar operating conditions?
- Which airports and directional routes exhibit the strongest and weakest performance?
- How does flight reliability vary across departure hours, weekdays, months, and seasons?
- How do reported causes of flight delays vary throughout the day?

## Technical Stack

| Tool | Application |
|---|---|
| Tableau Prep Builder | ETL, data integration, cleaning, and feature engineering |
| SQL | Data validation, aggregation, KPI calculation, benchmarking, and sensitivity analysis |
| SQLite | Storage and querying of large-scale relational datasets |
| Tableau Desktop | Exploratory data analysis and analytical visualizations |
| CSV | Data extraction, intermediate storage, and analytical outputs |

## Data Source

The project uses the **Reporting Carrier On-Time Performance** dataset published by the U.S. Department of Transportation's Bureau of Transportation Statistics (BTS).

- Coverage: January 2021 through December 2025
- Geographic scope: U.S. domestic flights
- Granularity: Individual flight records
- Source files: 60 monthly datasets

[Official Bureau of Transportation Statistics Data Source](https://www.transtats.bts.gov/)

## Data Pipeline

```mermaid
flowchart TD
    A[BTS Source Data - 60 Monthly Datasets] --> B[Tableau Prep Builder]
    B --> C[Data Integration and Cleaning]
    C --> D[Feature Engineering]
    D --> E[Cleaned Annual Datasets]
    E --> F[SQLite Database]
    F --> G[SQL Analysis and Validation]
    G --> H[Matched-Peer Benchmarking]
    G --> I[Exploratory Data Analysis]
    H --> J[Sensitivity Analysis]
    I --> K[Tableau Visualizations]
    J --> K
    K --> L[Analytical Report]
```

### Data Integration and Feature Engineering

Developed an ETL workflow to consolidate 60 monthly source datasets into a standardized analytical dataset containing 33.65 million flight records.

Engineered analytical variables including:

- Flight status and binary reliability indicators
- Directional origin-destination routes
- Scheduled departure hour and departure period
- Weekday and seasonal classifications
- Late-arrival indicators
- Positive arrival delay

### Data Quality and Validation

Implemented validation procedures to evaluate temporal completeness, missing outcomes, inconsistent flight statuses, and invalid date, time, and delay values.

| Validation Check | Result |
|---|---:|
| Expected monthly datasets | 60 |
| Represented monthly datasets | 60 |
| Date errors | 0 |
| Departure time errors | 0 |
| Flight disruption errors | 0 |
| Records with unknown outcomes | 4 |
| Records with known outcomes | 33,653,097 |
| Reported delay-cause completeness | 99.99994% |

The four records with unknown outcomes were retained for transparency but excluded from calculations requiring known flight outcomes.

## Analytical Methodology

### Flight Reliability KPI

Flight reliability was defined as the proportion of flights with known outcomes that successfully reached their scheduled destination less than 15 minutes after their scheduled arrival time.

Canceled and diverted flights were classified as unreliable, allowing the metric to capture overall service reliability rather than punctuality among completed flights alone.

Minimum observation thresholds were applied to airport and route comparisons to reduce the influence of low-volume groups.

### Matched-Peer Benchmarking

Developed a flight-volume-weighted benchmarking methodology to partially account for differences in airline operating environments.

Flights were grouped according to:

- Origin airport
- Destination airport
- Calendar year
- Calendar month
- Scheduled departure period

Each comparison group required at least two reporting airlines, each operating at least 30 flights with known outcomes. Airlines were additionally required to have at least 10,000 comparable flights across eligible groups.

Within each group, an airline's reliability was compared against the combined reliability of eligible competitors, excluding its own flights.

The resulting performance differences were weighted by flight volume:

$$
D_a = 100 \times
\frac{\sum_g N_{ag}(R_{ag}-P_{ag})}
{\sum_g N_{ag}}
$$

Where:

- $N_{ag}$ = number of flights operated by airline $a$ in group $g$
- $R_{ag}$ = observed airline reliability
- $P_{ag}$ = matched competitor reliability
- $D_a$ = weighted relative performance in percentage points

The methodology produced a matched analytical sample of approximately **6.94 million flights across 16 reporting airlines**.

## Key Findings

### 1. Airline Rankings Change Under Matched-Peer Comparisons

Overall airline reliability ranged from 69.57% to 84.77%. However, rankings changed substantially when airlines were evaluated against competitors operating within comparable routes and scheduling conditions.

- United Airlines improved from eighth in overall reliability to first in matched-peer performance, outperforming eligible competitors by 4.75 percentage points.
- Hawaiian Airlines ranked fourth overall but underperformed its matched competitors by 5.05 percentage points.
- Delta maintained third place across both comparisons.

These findings demonstrate how aggregate performance rankings can obscure differences in operating environments.

![Airline Reliability](figures/airline_reliability.png)

![Matched-Peer Reliability](figures/matched_peer_reliability.png)

### 2. Route-Level Reliability Exhibits Substantial Variation

Among 66 qualifying departure airports, reliability ranged from 72.36% to 83.93%.

Across 2,220 qualifying directional routes, reliability ranged from 61.40% to 93.39%, representing a difference of 31.99 percentage points.

| Category | Highest Reliability | Lowest Reliability |
|---|---|---|
| Departure airport | Boise (83.93%) | Fort Lauderdale (72.36%) |
| Directional route | Tucson–Salt Lake City (93.39%) | Aspen–Dallas/Fort Worth (61.40%) |

Salt Lake City appeared in nine of the ten highest-performing routes, while Aspen appeared in four of the ten lowest-performing routes.

These results highlight the importance of evaluating individual routes rather than relying exclusively on airport-level averages.

![Airport Reliability](figures/airport_reliability.png)

![Route Reliability](figures/route_reliability.png)

### 3. Departure Time Is Strongly Associated with Flight Reliability

Flight reliability peaked at 89.52% for departures scheduled at 5 AM and declined to 68.86% for departures scheduled at 7 PM.

This represents a **20.66-percentage-point difference** between the highest- and lowest-performing departure hours.

Early morning was the most reliable departure period in every year examined, while evening was consistently the least reliable.

The reliability gap between early morning and evening departures widened from approximately 13.4 percentage points in 2021 to 18.8 percentage points in 2025.

![Departure Hour Reliability](figures/departure_hour_reliability.png)

### 4. Flight Reliability Varies Seasonally

Pooled flight reliability was 82.57% during fall compared with 73.03% during summer, representing a difference of 9.54 percentage points.

Monthly and annual comparisons were used to examine whether reliability patterns persisted across different operating environments.

![Monthly Flight Reliability](figures/monthly_reliability.png)

### 5. Late-Arriving Aircraft Account for a Growing Share of Delay Minutes

The proportion of reported delay minutes attributed to late-arriving aircraft increased substantially throughout the day.

| Departure Period | Share of Reported Delay Minutes Attributed to Late Aircraft |
|---|---:|
| Early Morning | 20.55% |
| Evening | 47.17% |

Mean late-aircraft delay per analyzed delayed flight also increased from 14.42 minutes to 33.45 minutes.

These patterns are consistent with operational disruptions accumulating throughout the day, although the observational data do not establish a causal mechanism.

![Reported Delay Causes](figures/delay_causes.png)

## Sensitivity and Robustness Analysis

Conducted sensitivity analyses to evaluate whether matched-peer performance estimates were dependent on analytical assumptions.

### Minimum Flight Threshold

Repeated the benchmarking analysis using minimum comparison-group thresholds of 15, 30, and 60 flights per airline.

Nine of the ten airlines eligible under all three thresholds maintained the same direction of relative performance.

### Study Period

Repeated the matched-peer analysis after excluding 2021 to evaluate whether operating conditions during that year disproportionately influenced the results.

All 15 airlines eligible under both study periods retained the same direction of relative performance.

| Robustness Test | Directional Consistency |
|---|---:|
| Alternative minimum flight thresholds | 90% |
| Exclusion of 2021 | 100% |

These findings support the stability of many relative performance comparisons while acknowledging that individual rankings and estimated magnitudes remain sensitive to methodological choices.

![Sensitivity Analysis](figures/sensitivity_analysis.png)

## Practical Implications

The findings have potential applications for travelers, airline performance analysts, and transportation industry stakeholders.

- **Travel decision-making:** Consider departure time and route-specific reliability alongside airline reputation.
- **Competitive benchmarking:** Evaluate airline performance within comparable operating environments rather than relying solely on national averages.
- **Operational analysis:** Investigate the accumulation of late-aircraft delays throughout the day.
- **Performance reporting:** Incorporate cancellations and diversions into reliability KPIs to provide a more comprehensive measure of service performance.

## Limitations

- The analysis identifies observational associations rather than causal relationships.
- The matched-peer methodology only partially accounts for operating conditions.
- Unmeasured factors, including weather, aircraft type, and staffing, may influence reliability.
- The matched sample represents 20.62% of flights with known outcomes, with varying coverage across airlines.
- Reporting carriers may differ from marketed airline brands.
- Historical reliability does not guarantee future flight performance.

## Complete Project Files

Due to the scale of the underlying datasets and SQLite database, the complete project archive is hosted externally on Google Drive.

**[Download Complete Project Archive](YOUR_GOOGLE_DRIVE_LINK)**

The archive includes:

| Directory | Contents |
|---|---|
| 00 Proposal | Original project proposal and research objectives |
| 01 Raw Data | Original BTS source datasets |
| 02 Extracted Data | Extracted source files |
| 03 Cleaned Data | Processed analytical datasets |
| 04 SQL | SQL files and SQLite database |
| 05 Results | Analytical outputs and intermediate results |
| 06 Tableau | Tableau Prep workflows and Tableau Desktop workbooks |
| 07 Report | Final analytical report and supporting materials |

The complete archive preserves the original project workflow and supporting files. Local data source paths may require updating before executing Tableau workflows or opening workbooks.

## Skills Demonstrated

- Large-scale data processing
- ETL pipeline development
- Relational database management
- SQL-based data analysis
- Data cleaning and validation
- Feature engineering
- KPI development
- Exploratory data analysis
- Competitive performance benchmarking
- Statistical sensitivity analysis
- Data visualization and storytelling
- Technical documentation

## Author

**Nadia Woo**

B.S. Statistics and Data Science

Carnegie Mellon University

[LinkedIn](https://www.linkedin.com/in/nadia-woo-58a17330b/)
