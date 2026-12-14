# BrightTV | Subscriber Growth Analytics

**Business intelligence · Audience segmentation · Viewing behaviour · Content performance**

`Excel` · `Data Studio` · `Databricks` · `SQL` · `Power BI` · `Miro` · `Lovable`

## Project overview

The CEO of BrightTV seeks to increase the subscription base. This portfolio project translates that objective into a structured analysis of who watches, what they watch, when they watch and how much they consume. Four complementary dashboards support audience targeting, content prioritisation and campaign planning.

## Executive scorecard

| KPI | Result |
|---|---:|
| Viewing records | 10,000 |
| Distinct subscribers | 4,386 |
| Total viewing hours | 1,523.00 |
| Average viewing session | 9.14 minutes |
| Viewing time per subscriber | 20.83 minutes |
| Distinct channels | 17 |
| Average channels per subscriber (reported) | 1.7 |
| Leading channel by hours | ICC Cricket World Cup 2011 |
| Leading region | Gauteng |
| Leading age group | Young adults |
| Peak month | March |
| Peak period | Evening |

## Planning and analytical methodology

The Miro plan connects the business problem to analytical questions, dimensions, measures, derived KPIs, dashboard implementation and potential business responses. A proposed four-week Gantt schedule supports implementation planning.

![Business problem and analytical objective](assets/miro-1.png)
![Analytics journey](assets/miro-4.png)

The prepared dataset includes subscriber IDs, demographics, regions, channel names, viewing timestamps, duration in hours and seconds, time-of-day classifications and weekday/weekend classifications. The analysis uses distinct subscriber counts, record counts, duration aggregations and calculated engagement measures. Excel pivot tables, Data Studio calculated fields, Databricks SQL and Power BI measures provide complementary reporting views.

## Dashboard portfolio

### 1. Excel — Executive Overview

Executive KPIs, monthly viewing trends, top channels, regional and demographic analysis, and interactive slicers.

| Month | Viewing hours |
|---|---:|
| January | 291.17 |
| February | 392.90 |
| March | 838.76 |
| April (limited records) | 0.16 |

March accounted for approximately 55% of all viewing hours. Viewing hours increased by 188% between January and March; this is consumption growth, not proof of subscriber acquisition.

### 2. Data Studio — Subscriber Profile & Segmentation

![Subscriber profile](assets/data-studio-1.png)
![Subscriber engagement](assets/data-studio-2.png)

Young adults (2,521 unique subscribers; 905.42 hours) and adults (1,346; 480.64 hours) together generated approximately 91% of viewing hours. Gauteng (1,607 unique subscribers; 553.58 hours) and Western Cape (770; 300.32 hours) generated approximately 56% of consumption. Eastern Cape recorded 25.62 minutes per subscriber, compared with 20.83 minutes overall. Kids recorded 34.29 minutes per subscriber, but the segment contained only 37 subscribers.

### 3. Databricks — Viewing Behaviour & Consumption Drivers

![Viewing behaviour dashboard](assets/databricks-1.png)

| Period | Viewing hours |
|---|---:|
| Midnight | 86.61 |
| Morning | 322.00 |
| Afternoon | 546.87 |
| Evening | 567.52 |

Afternoon and evening accounted for 73.2% of consumption. March was the peak month. The dashboard also examines weekday/weekend patterns, duration buckets and average duration by age group. These are descriptive associations rather than causal drivers.

### 4. Power BI — Content & Channel Performance

![Channel performance](assets/power-bi-1.png)
![Channel reach and engagement](assets/power-bi-2.png)

| Channel | Viewing hours | Unique subscribers |
|---|---:|---:|
| ICC Cricket World Cup 2011 | 412.13 | 1,054 |
| Live Events | 318.49 | 1,258 |
| Channel O | 192.76 | 739 |
| Trace TV | 191.92 | 724 |
| SuperSport Blitz | 90.68 | 731 |

ICC Cricket World Cup 2011 and Live Events contributed approximately 48% of total viewing hours. Live Events achieved the greatest reach, while cricket generated the most viewing hours. This distinction supports separate reach and engagement strategies.

## Business recommendations

| Evidence | Proposed action | Success measure |
|---|---|---|
| Young adults and adults generate 91% of viewing hours | Test targeted acquisition campaigns for these segments | Conversion rate, acquisition cost |
| Gauteng and Western Cape generate 56% of hours | Test regional campaigns and investigate underrepresented markets | Incremental subscriptions by region |
| Eastern Cape shows above-average consumption per subscriber | Pilot engagement-led acquisition campaigns | Conversion and retention |
| Afternoon and evening generate 73.2% of hours | Test promotions and content scheduling during these periods | Campaign response, viewing engagement |
| Live Events leads reach; cricket leads hours | Test event-led acquisition and sports content promotions | Unique reach, paid conversions, retention |

Recommendations are hypotheses to test, not demonstrated growth outcomes.

## Data quality and limitations

- The dataset contains 10,000 viewing records and 4,386 distinct subscribers; these measures are not interchangeable. Some Data Studio demographic charts appear to use record counts. The Excel distinct gender counts are 3,723 male, 488 female and 175 unknown.
- Average session duration (9.14 minutes) differs from cumulative viewing per subscriber (20.83 minutes).
- The Databricks peak-hour card reports 20:00, but the hourly chart appears to peak earlier; reconcile the aggregation before using an exact hour operationally.
- April contains limited records and is not comparable with the main January–March reporting period.
- Viewing activity does not establish paid subscription growth, churn, profitability or causation. Acquisition, cancellation, revenue and campaign data would be required to validate growth strategies.

## Skills demonstrated

Project scoping and planning, KPI design, data transformation, SQL aggregation, Excel pivot tables and slicers, Data Studio reporting, Databricks dashboards, Power BI measures and visualisation, audience segmentation, cross-platform validation and business storytelling.

## Author

**Katlego Leroala | AGA(SA)**

Finance, Audit, Risk & Data Analytics Professional

Portfolio project — Advanced Data Analytics with Machine Learning.
