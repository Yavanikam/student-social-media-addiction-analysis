# Student Social Media Addiction Analysis (Excel)

An end-to-end Microsoft Excel project exploring student social media usage patterns and their relationship with addiction scores, academic impact, sleep, mental-health scores, and other student characteristics.

> **Project context:** This project was completed as part of an Excel learning module. The dataset was provided by the instructor/training centre; it was not downloaded from Kaggle. The analysis and dashboard were created for learning and portfolio demonstration.

## Dashboard Preview

![Excel dashboard overview](Screenshots/dashboard_overview.png)

![Excel dashboard analysis](Screenshots/dashboard_analysis.png)

## Project Overview

The workbook contains the original student data, exploratory analysis, Pivot Tables, and an interactive dashboard. It demonstrates a practical Excel workflow from working with raw data to summarising findings visually.

## Dataset

- **Records:** 705 students
- **Original fields:** 13
- **Source:** Dataset shared by the instructor for the training module.
- **Important:** The dataset is not represented as a public Kaggle dataset. Please obtain permission before redistributing the source data or publishing any identifiable/confidential information.

The workbook's source-data worksheet is named `Students Social Media Addiction`.

## Tools and Excel Features

- Microsoft Excel
- Data cleaning and organisation
- Formatting and data preparation
- Exploratory data analysis (EDA)
- Pivot Tables
- Pivot Charts
- Slicers for interactive filtering
- KPI cards and dashboard layout

## Questions Explored

- What is the overall level of reported academic impact?
- How does average addiction score vary across social-media usage groups?
- How does average sleep duration vary across usage groups?
- How do addiction scores vary across mental-health score categories?
- How does reported academic impact vary across selected social-media platforms?
- How do student characteristics such as gender, academic level, age group, and relationship status segment the results?

## Selected Findings

The following figures are visible in the completed analysis:

| Metric | Result |
|---|---:|
| Students in the dataset | 705 |
| Average daily social-media usage | 4.92 hours |
| Students reporting academic impact | 64.26% |
| Average sleep duration | 6.87 hours |
| Average addiction score | 6.44 |

Average addiction score by usage group:

| Usage group | Average addiction score |
|---|---:|
| Low Usage | 4.76 |
| Moderate Usage | 6.53 |
| High Usage | 8.15 |

Average sleep by usage group:

| Usage group | Average sleep |
|---|---:|
| Low Usage | 8.03 hours |
| Moderate Usage | 6.79 hours |
| High Usage | 5.72 hours |

These are descriptive findings from this dataset. They show associations, not proof of causation. Platform-level comparisons should also be interpreted with care because group sizes may differ.

## Workbook Contents

The completed workbook includes these worksheets:

- `Students Social Media Addiction` — source data
- `EDA` — exploratory data analysis
- `Pivot_Tables` — Pivot Table summaries
- `Yavanika_Dashboard` — dashboard visualisations and slicers

## Repository Structure

```text
student-social-media-addiction-analysis/
├── README.md
├── Excel_Dashboard/
│   └── Student_Social_Media_Addiction_Dashboard.xlsx
├── Screenshots/
│   ├── dashboard_overview.png
│   └── dashboard_analysis.png
└── Documentation/
    └── key_insights.md
```

## How to View

1. Download the Excel workbook from `Excel_Dashboard/`.
2. Open it in Microsoft Excel (desktop version recommended).
3. If prompted, enable editing and allow workbook features as appropriate.
4. Use the dashboard slicers to explore different student groups.
5. If Pivot Table data has been changed, refresh the Pivot Tables before reviewing the dashboard.

## Learning Outcome

This project provided practical experience in organising and analysing tabular data, creating Pivot Table summaries, using slicers, and communicating findings through an Excel dashboard.

## Data and Privacy Note

The dataset was supplied for instructional use. This repository does not claim ownership of the dataset. Before making the repository public, confirm that the instructor/training centre permits public redistribution of the dataset embedded in the workbook. If permission is not available, keep the repository private or publish a redacted/sample workbook that does not expose the source records.
