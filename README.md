# Angel W. Miller

**Data Engineering · Analytics Engineering · Business Intelligence**  
Panama City, Panama · [Versión en español](README.es.md)

[![Portfolio projects](https://img.shields.io/badge/Portfolio-Projects-0366D6?logo=github)](#data-engineering--analytics-engineering)

I have a background in Systems and Computer Engineering and a focus on building reliable data solutions, from source acquisition and ingestion to validation, warehouse modeling, automation, and analytical reporting.

My portfolio combines end-to-end data pipelines, cloud analytics, business intelligence, and reusable engineering tools. I prioritize reproducibility, explicit data-quality rules, documented decisions, and evidence of implementation.

## Data Engineering & Analytics Engineering

### [EnterpriseFlow — ERP Integration & Business Data Platform](https://github.com/angel-wm/EnterpriseFlow-ERP-Integration-Business-Data-Platform)

An end-to-end data platform that connects a synthetic distributor's operations in Odoo to a PostgreSQL warehouse, dbt models, and Power BI.

- Reconciled **24 months of synthetic data** covering 2,700 purchase orders and 2,361 sales orders across six warehouses.
- Delivered a five-page Power BI report and documented a clean-clone replay and extraction recovery checks.

**Stack:** Odoo · Python · PostgreSQL · dbt Core · Docker · Power BI

### [Urban Mobility Analytics Pipeline](https://github.com/angel-wm/urban-mobility-analytics)

An end-to-end pipeline for NYC Yellow Taxi trip data, from Parquet ingestion to PostgreSQL modeling and Power BI reporting.

- Processed **3,475,226 January 2025 source records** using reproducible, idempotent ingestion and explicit data-quality rules.
- Built SQL staging, analytical marts, a trip-level star schema, and measured query optimizations.
- Added 33 unit tests, 9 PostgreSQL integration tests, GitHub Actions CI, and a three-page Power BI report.

**Stack:** Python · PostgreSQL · SQL · Docker · pytest · GitHub Actions · Power BI

### [GridPulse — Electricity Demand & Forecast Accuracy](https://github.com/angel-wm/gridpulse-energy-analytics)

A cloud analytics engineering project using EIA-930 electricity data for the ERCO balancing authority in Texas (2023–2025).

- Prepared and validated **26,304 hourly records** for BigQuery Sandbox, with dbt staging, hourly fact models, and data-quality tests.
- Documented a reproducible historical load, query benchmarks, and recovery procedures.
- Delivered two Power BI report designs for demand and day-ahead forecast accuracy, plus a **three-page Looker Studio report** using the same verified export. GitHub Actions runs offline checks.

**Stack:** Python · SQL · Google BigQuery · dbt Core · GitHub Actions · Power BI · Looker Studio

### [Security Log Lake & Traffic Insights on AWS](https://github.com/angel-wm/security-log-lake-aws)

A collaborative, two-engineer serverless AWS pipeline processing **450,000 synthetic firewall, VPN, and VPC Flow events**.

- Implemented S3-triggered Lambda normalization with source-specific schema validation and metadata enrichment.
- Used Athena for nine security-analytics queries and Power BI for three reporting pages.

**Stack:** Python · AWS S3 · Lambda · Athena · IAM · CloudWatch · SQL · Power BI

### [PricePulse — Grocery Price Intelligence](https://github.com/angel-wm/pricepulse-retail-intelligence)

A data acquisition and historical price-analysis pipeline using official Croatian grocery price-list files.

- Implemented bounded Scrapy acquisition, source-specific parsing, PostgreSQL historical ingestion, and quality and recovery controls.
- Published a Tableau portfolio covering **165,322 listed prices** from three stores across two dates, with 13,700 searchable shared barcodes for the latest snapshot.
- Closed the reliability phase after confirming that the Windows task ran automatically when the PC was turned on after the scheduled time. [Validation record](https://github.com/angel-wm/pricepulse-retail-intelligence/blob/main/VALIDATION.md#phase-3-closeout-and-owner-confirmation)

**Stack:** Python · Scrapy · PostgreSQL · SQL · GitHub Actions · Tableau

## Business Intelligence & Automation

### [ProcureFlow — Procurement & Inventory Management](https://github.com/angel-wm/ProcureFlow)

An Excel 365 system for inventory, replenishment, supplier performance, quality control, and management reporting.

- Built Power Query ingestion, auditable business rules, a **1,800-row Product × Site replenishment model**, and a VBA-orchestrated refresh workflow.
- Documented acceptance of 32/32 criteria and 35 passing quality-control checks.

**Stack:** Excel · Power Query · VBA · Advanced Formulas · PivotTables

### [AdventureWorks — Excel Business Intelligence](https://github.com/angel-wm/AdventureWorks-Excel-Business-Intelligence)

An interactive Excel portfolio based on Microsoft AdventureWorks OLTP data, covering sales performance, descriptive customer RFM, and fixed-volume pricing scenarios. Includes documented KPI definitions, a dimensional data model, and reproducible validation. The workbook was accepted and published. [Workbook handoff](https://github.com/angel-wm/AdventureWorks-Excel-Business-Intelligence/blob/main/docs/HANDOFF.md)

**Stack:** Excel · Power Query · Power Pivot / Data Model · DAX · Python

### [UK Online Retail Sales Analysis](https://github.com/angel-wm/online-retail-sales-analysis)

A two-page Power BI report and semantic model for sales, product performance, customer coverage, and recorded transaction reversals. Includes documented DAX measures, an editable PBIP, a downloadable PBIX, and reproducible financial checks. [Power BI Desktop acceptance](https://github.com/angel-wm/online-retail-sales-analysis/blob/main/docs/VALIDATION.md#desktop-acceptance)

**Stack:** Power BI · Power Query · DAX · Data Modeling

## Developer Tools & Engineering Practices

- [**Codex Harness**](https://github.com/angel-wm/codex-harness) — Reusable Python/Git specification-driven development workflow with human approval gates, persistent project state, verification, and independent review.
- [**AI Repository Context**](https://github.com/angel-wm/ai-repository-context) — Open Markdown convention and template for mapping authoritative repository documentation and guiding progressive context loading.
- [**Repository Documentation Readability**](https://github.com/angel-wm/repository-documentation-readability) — Practical guide and reusable agent skill for clear, navigable, mobile-friendly technical documentation.

## Technical toolkit

- **Data engineering:** Python, SQL, pandas, Scrapy, ETL/ELT, Parquet, CSV, data-quality checks, idempotent ingestion.
- **Warehouses & modeling:** PostgreSQL, BigQuery, dbt Core, dimensional modeling, staging, analytical marts.
- **Cloud:** AWS S3, Lambda, Athena, IAM, CloudWatch; Google Cloud BigQuery Sandbox.
- **Engineering & validation:** Git, GitHub Actions, Docker, pytest, Ruff, reproducible workflows.
- **Analytics & BI:** Power BI, Tableau, Excel, DAX, Power Query, VBA, dashboards, KPIs.

## Education & selected training

**Systems and Computer Engineering** — Universidad Tecnológica de Panamá  
Coursework completed · **Expected graduation: 2027**

- AWS Academy — Data Engineering, Cloud Architecting, and Cloud Foundations.
- Stanford University — Code in Place 2026.
- Cisco Networking Academy / OpenEDG — Python Programming Essentials (PCAP).
- Additional training in Power BI, DAX, SQL, Python for Data Science, and Power Platform.

## Languages & contact

**Spanish:** Native · **English:** C2 Proficient

[LinkedIn](https://www.linkedin.com/in/angel-w-miller) · [GitHub](https://github.com/angel-wm) · [Email](mailto:awmiller.mazzitelli@outlook.com)
