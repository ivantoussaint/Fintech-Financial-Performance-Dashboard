# Fintech Financial Performance Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-005A9E?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)

## Project Overview

An end-to-end financial analytics and business intelligence dashboard developed using Microsoft Power BI to evaluate and compare Robinhood, Block, and SoFi Technologies. The project transforms publicly available financial statements into actionable business insights through interactive visualizations, financial modelling, dynamic DAX calculations, and comparative performance analysis.

## Business Problem

Financial information is often distributed across extensive annual reports and regulatory filings, making historical performance analysis and cross-company comparisons time-consuming. This project consolidates financial information into a centralized, interactive reporting solution for assessing profitability, operational efficiency, financial health, and cash flow performance.

## Dashboard Preview

### 1. Executive Overview

<img width="1277" height="730" alt="Screenshot 2026-12-26 170339" src="https://github.com/user-attachments/assets/a45eaa10-afdb-4bf1-ba56-13b6365719f0" />


Provides a high-level assessment of revenue, net income, growth indicators, historical trends, peer benchmarking, and dynamic financial insights.

### 2. Profitability Analysis

<img width="1293" height="731" alt="image" src="https://github.com/user-attachments/assets/ebe63fc0-95ca-40de-82a8-ac74446c6aa6" />


Evaluates earnings and operating efficiency through net profit margin, pre-tax margin, efficiency ratio, net income, and year-over-year performance.

### 3. Financial Health

<img width="1307" height="732" alt="image" src="https://github.com/user-attachments/assets/d787b293-4ee9-48ec-82fb-4ef8a1720ed2" />


Examines balance sheet strength, capital structure, total assets, total liabilities, shareholders' equity, and liabilities-to-equity ratio.

### 4. Cash Flow Analysis

<img width="1301" height="735" alt="image" src="https://github.com/user-attachments/assets/b9df9be0-e6b0-484f-ac63-5c4b9f5a3c10" />


Evaluates operating, investing, financing, and free cash flow to assess cash generation and financial sustainability.

## Technical Architecture

```mermaid
flowchart TD
    A[Annual Reports and SEC Filings] --> B[Financial Data Collection]
    B --> C[Power Query - ETL]
    C --> D[Financial Data Model]
    D --> E[DAX Measures and Financial Calculations]
    E --> F[Interactive Power BI Dashboard]
    F --> G[Business Insights and Peer Benchmarking]
```

## Project Methodology

### Data Collection

Collected historical financial information from publicly available annual reports and SEC filings, focusing on income statements, balance sheets, and cash flow statements.

### Data Cleaning and Transformation

Used Power Query to standardize reporting structures, correct data types, review missing values, consolidate company-specific datasets, and standardize financial reporting units.

### Data Modelling and DAX

Developed reusable DAX measures for financial ratios, year-over-year growth, percentage-point comparisons, dynamic KPI formatting, conditional colours, cross-company benchmarking, rule-based financial narratives, and missing-value handling.

## Financial Metrics

| Metric | Calculation |
|---|---|
| Revenue Growth | (Current Revenue - Prior Revenue) / Prior Revenue |
| Net Income Growth | (Current Net Income - Prior Net Income) / Prior Net Income |
| Net Profit Margin | Net Income / Revenue |
| Pre-Tax Margin | Income Before Taxes / Revenue |
| Efficiency Ratio | Operating Expenses / Revenue |
| Liabilities-to-Equity | Total Liabilities / Shareholders' Equity |
| Free Cash Flow | Operating Cash Flow - Capital Expenditures |
| Cash Flow YoY Change | Current Cash Flow - Prior Cash Flow |

## Key Features

- Four interactive financial analytics pages.
- Dynamic company and fiscal year filtering.
- Sidebar page navigation.
- Reusable DAX financial measures.
- Year-over-year performance tracking and historical trends.
- Cross-company financial benchmarking.
- Dynamic conditional formatting and rule-based financial insights.
- Dedicated data validation page.
- Consistent professional dashboard design.

## Key Analytical Findings

Robinhood FY2025 results as displayed in the dashboard:

| Financial Metric | Result |
|---|---:|
| Total Revenue | $4.47B |
| Revenue Growth | 51.58% |
| Net Income | $1.88B |
| Net Income Growth | 33.45% |
| Net Profit Margin | 42.10% |
| Pre-Tax Margin | 47.13% |
| Efficiency Ratio | 50.64% |
| Total Assets | $38.14B |
| Total Equity | $9.15B |
| Liabilities-to-Equity Ratio | 3.17x |
| Operating Cash Flow | $1.64B |
| Free Cash Flow | $1.58B |

### Business Insights

- Revenue and net income increased despite a decline in net profit margin.
- Operating expenses consumed a smaller proportion of revenue under the dashboard's efficiency ratio definition.
- Liabilities grew faster than equity, contributing to increased financial leverage.
- Operating cash flow and free cash flow transitioned from negative to positive.
- Differences in company size and business models highlight the importance of combining absolute metrics with relative performance ratios.

## Technical Challenges and Solutions

| Challenge | Solution |
|---|---|
| Inconsistent financial reporting structures | Standardized datasets using Power Query |
| Dynamic financial calculations | Developed reusable DAX measures |
| Maintaining peer comparisons | Configured visual interactions and filter behaviour |
| Negative cash flow comparisons | Used absolute dollar changes instead of misleading percentage growth |
| Financial reporting units | Standardized currency scaling and formatting |
| Complex financial interpretation | Developed dynamic plain-language narratives |
| Missing historical information | Implemented blank-value checks and conditional logic |

## Data Validation and Quality Assurance

Validation procedures included source statement reconciliation, financial ratio verification, balance sheet accounting equation checks, review of missing and negative values, year-over-year calculation checks, and testing of filters and dynamic insights.

## Tools and Technologies

| Technology | Application |
|---|---|
| Microsoft Power BI | Dashboard development and business intelligence |
| Power Query | Data extraction, cleaning and transformation |
| DAX | Financial calculations and analytical measures |
| Microsoft Excel | Financial data preparation |
| SEC EDGAR | Financial statement sourcing |

## Repository Structure

```text
Fintech--Financial-Performance-Dashboard/
├── README.md
├── dashboard/
│   ├── Fintech_Financial_Performance.pbix
│   └── Fintech_Financial_Performance.pdf
├── screenshots/
│   ├── executive-overview.png
│   ├── profitability-analysis.png
│   ├── financial-health.png
│   └── cash-flow-analysis.png
└── data/
```

## Explore the Dashboard

- [Download Power BI Dashboard](https://github.com/ivantoussaint/Fintech-Financial-Performance-Dashboard/raw/refs/heads/main/Fintech%20Equity%20Research%20Dashboard.pbix)
- [View PDF Report]([Fintech Equity Research Dashboard-PDF.pdf](https://github.com/user-attachments/files/36877770/Fintech.Equity.Research.Dashboard-PDF.pdf)
)


To explore the interactive report locally, download the PBIX file, open it in Microsoft Power BI Desktop, select a company and fiscal year, and navigate between the four analytical pages.

## Data Sources

- [SEC EDGAR](https://www.sec.gov/edgar/search/)
- [Robinhood Investor Relations](https://investors.robinhood.com/)
- [Block Investor Relations](https://investors.block.xyz/)
- [SoFi Investor Relations](https://investors.sofi.com/)

## Business Value

The dashboard demonstrates how business intelligence can transform complex financial information into accessible, structured insights. Potential applications include financial performance monitoring, executive reporting, competitive benchmarking, profitability assessment, and equity research support.

## Limitations

The dashboard focuses on historical financial performance rather than real-time market data or forward-looking equity valuation. Differences in accounting classifications, revenue recognition, and business models may affect direct comparisons, particularly efficiency ratios and free cash flow. Displayed figures should be interpreted alongside the original financial disclosures.

## Future Enhancements

- Automated financial data extraction using Python and SEC APIs.
- SQL-based financial data warehouse and automated ETL pipelines.
- Automated data quality checks and quarterly analysis.
- Return on Equity (ROE) and Return on Assets (ROA).
- Equity valuation, market performance metrics, and forecasting.
- Scheduled data refreshes through Power BI Service.

## Skills Demonstrated

Business intelligence, financial analysis, data analysis, data modelling, ETL, DAX programming, data visualization, financial reporting, data validation, analytical problem-solving, and business storytelling.

## Author

**Ivan Toussaint**

Independent financial analytics and business intelligence portfolio project.

[GitHub Profile](https://github.com/ivantoussaint)

---

*Developed for educational and portfolio purposes using publicly available financial information. Not investment advice.*
