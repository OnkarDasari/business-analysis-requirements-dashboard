# Business Analysis & Requirements Management Dashboard

An end-to-end business intelligence portfolio project exploring requirements management, BRD review performance, and stakeholder engagement using Google BigQuery, SQL, Power BI, and DAX.

> **Data disclosure:** This project uses synthetically generated data for portfolio demonstration. Metrics and findings do not represent an actual company or its operations.

## Live dashboard

[Open the interactive Power BI dashboard](https://app.powerbi.com/view?r=eyJrIjoiMTg4MmRlODEtZjU3MS00ODVkLTliMGUtNzExNjQxOTM3YWFiIiwidCI6ImI4YzQzZjYxLWQ5MWEtNGU1MS04YTUyLWM0MDVkMzU5NGY5ZSJ9)

## Business problem

Requirements management involves coordinating business requests, prioritising work, tracking delivery progress, reviewing Business Requirements Documents (BRDs), and maintaining stakeholder alignment.

This project explores how operational data can be used to monitor these activities through an integrated business intelligence dashboard.

The analysis focuses on three questions:

1. **Requirements performance:** How much work is entering the system, where are requirements in their lifecycle, and how frequently does rework occur?
2. **Stakeholder engagement:** Which channels and stakeholder groups contribute most to requirements gathering, and how often do interactions require follow-up?
3. **BRD review performance:** How long do document reviews take, and how does turnaround vary across departments?

## Analytical approach

Google BigQuery and SQL are used to query and aggregate the underlying data. Power BI brings the resulting business metrics together in an interactive dashboard, while DAX defines the KPIs and calculations used throughout the report.

The project demonstrates the application of SQL, dimensional data modelling, DAX, and business-oriented analytical interpretation.

## Technology stack

- Google BigQuery
- SQL
- Microsoft Power BI
- DAX
- Dimensional data modelling

## Data model

The Power BI model contains three central fact tables:

- `fact_requirement`
- `fact_brd`
- `fact_interaction`

The model also includes descriptive dimensions such as `dim_date`, `dim_department`, `dim_state`, `dim_channel`, `dim_employee`, `dim_level`, `dim_stakeholder_role`, `dim_requirement_type`, and `dim_status`.

See [`docs/data_model.md`](docs/data_model.md) for a summary. The PBIX model is the source of truth for exact relationships and filter directions.

## Dashboard pages

1. **Business Analysis Overview** – headline requirements KPIs, monthly requirements, BRD document status, lifecycle stages, and engagement channels.
2. **Requirements Analysis** – rework by requirement type, state and department; priority distribution; and cycle time by department.
3. **Stakeholder & BRD Performance** – interactions by role and outcome, follow-up rate, interaction duration, BRD lifecycle, and review turnaround.

Dashboard screenshots will be added to [`screenshots/`](screenshots/).

## Analysis and findings

A summary of observations from the dashboard is maintained in [`docs/key_findings.md`](docs/key_findings.md). These are descriptive observations from synthetic data, not causal conclusions about a real organization.

## SQL

SQL scripts will be added to [`sql/`](sql/) after they are recovered from BigQuery query history or recreated and validated against the project schema. No original SQL scripts are currently included, and illustrative queries should not be mistaken for the exact queries used to build the model.

## DAX documentation

The exported model contains 19 measures, documented by category in [`powerbi/dax_measures/`](powerbi/dax_measures/). The original export is preserved as `all_measures.csv`.

## Repository structure

```text
business-analysis-requirements-dashboard/
├── README.md
├── .gitignore
├── data/
│   └── sample/
├── docs/
│   ├── data_model.md
│   ├── key_findings.md
│   └── methodology.md
├── powerbi/
│   └── dax_measures/
├── screenshots/
└── sql/
```

## Limitations

- Data is synthetic and intended only for portfolio demonstration.
- November 2026 is shown as a partial reporting period in the dashboard; interpret that month's trend with caution.
- Findings are descriptive. The dashboard does not establish causes for observed differences.
- SQL and DAX documentation will be marked as verified only after checking the actual saved queries and measures.

## Author

Onkar Dasari
