# Loan Default Analysis Dashboard (E2E Power BI Dataflow Project) 💰📊
**Project Overview**
This project implements an end-to-end (E2E) loan data analysis solution centered on Power BI Dataflows ☁️ as the core data source concept. The objective was to build a secure, validated, and scalable data pipeline from Microsoft SQL Server 🏦 to Power BI for analyzing borrower risk, financial metrics, and loan default rates 📉.

The final three-page dashboard provides bank officials with critical insights into applicant demographics, financial risk, and year-on-year performance to aid informed lending decisions.

**Key Architecture & Technologies ⚙️**

1)Data Source/Pipeline:	Power BI Dataflows (Gen 1),	Established an advanced E2E pipeline where data is cleaned and stored at the service layer, enabling data reusability and acting as a single source of truth.

2)Database:	Microsoft SQL, Server	Used SSMS to create a database, import the raw loan data, and serve as the initial source for the Power BI Dataflow.

3)Data Transformation:	Power Query Online (M) & DAX,	Data profiling and type conversion were done in Power Query. Extensive DAX measures were created for complex calculations (Default Rate, YOY Change, YTD Loan Amount).

4)Feature Engineering:	DAX,	Created new categorical columns and measures: Age Groups, Credit Score Bins, and Income Bracket.

5)Deployment:	Power BI Service ☁️,	Configured and managed Scheduled Refresh and Incremental Refresh for the Dataflow and published the report.

**Dashboard Structure & Key Insights 📈**
The report is structured into three main pages, all featuring rigorous data validation against the original source:

1)Loan Default & Overview: Focuses on high-level default rates, loan amounts by purpose, and average income.

2)Applicant Demographics & Financial Profile: Deep dives into borrower characteristics.

3)Financial Risk Metrics: Analyzes trends and risk indicators, featuring Year-on-Year (YOY) and Year-To-Date (YTD) analysis.

**Validation & Quality Assurance ✅💯**
A critical component of this project was data validation. All complex DAX measures were rigorously cross-validated using Power Query Editor, dedicated table visuals, and external Excel Pivot Tables to ensure 100% accuracy before reporting to stakeholders.


Reporting & Validation: Designed a multi-page interactive dashboard covering Loan Default Overview, Applicant Demographics, and Financial Risk Metrics. Guaranteed report accuracy through rigorous cross-validation against the source data using Power Query and Excel.

Deployment: Configured both Scheduled and Incremental Refresh on the Dataflow and published the final dashboard to Power BI Service for sharing and consumption.
