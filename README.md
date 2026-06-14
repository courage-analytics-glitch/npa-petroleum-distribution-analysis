# NPA Petroleum Distribution Analysis — Ghana (2025–2026)

## Project Overview
This project analyses Ghana's downstream petroleum distribution sector using real operational data from the National Petroleum Authority (NPA) BIDEC reporting system. The dataset covers 213 licensed Oil Marketing Companies (OMCs) across 17 petroleum product categories from January 2025 to April 2026 — a 16-month window capturing full-year 2025 performance and early 2026 trends.

Built as part of an MSc Applied Business Analytics portfolio at Glasgow Caledonian University.

## Tools Used
- Power BI Desktop (data modelling, DAX, dashboard design)
- Power Query (data cleaning, transformation, unpivoting)
- Microsoft Excel (raw data source)
- DAX (calculated measures and ranking logic)

## Data Source
National Petroleum Authority Ghana — BIDEC Distribution Data
Covers: January 2025 to April 2026
Scope: 213 active OMCs, 17 product categories

## Dashboard Pages

### Page 1 — NPA OMC Performance 2025
- Total volume distributed: 9.27 billion litres
- 213 active OMCs tracked
- Monthly volume trend line chart
- Top 10 OMC bar chart with conditional formatting
- Product mix donut chart
- Slicers: Month, Product, Company

### Page 2 — OMC Deep Dive
- Company-level monthly trend analysis
- Product breakdown per OMC
- Identifies distribution concentration at company level

### Page 3 — Market Share Rankings
- Full RANKX-based ranking of all 213 OMCs
- GOIL PLC ranked 1st with 8.44% market share
- HHI market concentration score: 377 (competitive market)

### Page 4 — 16-Month Trend (Jan 2025 to Apr 2026)
- Total volume across 16 months: 13 billion litres
- Active OMCs across 16 months: 223
- Period Number on X-axis for correct chronological sorting

### Page 5 — OMC Activity Analysis
- Identifies OMCs with fewer than 12 active months
- Companies like BIGEN PETROLEUM and FUELIT ENERGIES recorded only 1 active month
- 39% of licensed OMCs showed underutilisation

## Key Findings and Opportunity Spotting

### 1. August 2025 Volume Collapse
A sharp decline in total distribution volume occurred in August 2025. This anomaly warrants investigation into supply chain disruptions, import delays, or forex constraints affecting OMC procurement during that period. For investors and regulators, this flags a systemic vulnerability in Ghana's petroleum supply chain.

### 2. 39% OMC Licence Underutilisation
More than one third of licensed OMCs distributed zero or near-zero volumes across multiple months. This represents a regulatory and market efficiency issue. Companies holding licences without active distribution distort market share data and suggest barriers to entry are low but barriers to sustained operation are high.

### 3. RON 95 Adoption at 4.2%
Premium fuel (RON 95) accounts for only 4.2% of total distribution volume despite growing middle-class vehicle ownership in Ghana. This signals an untapped premium segment opportunity for OMCs investing in differentiated retail positioning.

### 4. GOIL PLC Market Dominance
GOIL holds 8.44% market share — the highest single-company share in a 213-player market. Combined with an HHI of 377, the market remains competitive but GOIL's state-backed infrastructure gives it a structural advantage that private OMCs cannot easily replicate.

### 5. Q1 2026 Growth Signal
Year-on-year comparison shows 14.7% volume growth in Q1 2026 versus Q1 2025. This growth trajectory, if sustained, positions Ghana's downstream sector for continued expansion — a positive signal for infrastructure investment and fuel retail development.

## DAX Measures Created
- Total Volume
- Active OMCs
- Market Share %
- OMC Rank (RANKX)
- Total Volume 16M
- Active OMCs 16M
- Months Active
- Months Zero Lift
- Activity Status
- ---

## Dashboard 2 — NPA OMC Performance Dashboard 2025

### Overview
This dashboard analyses the performance of all 213 active Oil Marketing Companies (OMCs) registered under the National Petroleum Authority of Ghana for the 2025 distribution year.

### Key Metrics
- Total Volume Distributed: 9.27 billion litres
- Active OMCs: 213
- Top Company: GOIL PLC (leading market share)
- Data Source: NPA BIDEC OMC Distribution Records 2025

### Dashboard Pages
- Page 1: OMC Performance Overview with KPI cards, monthly trend, top company bar chart, product donut chart
- Page 2: Company deep dive with monthly and product breakdown
- Page 3: Market share rankings across all 213 OMCs
- Page 4: 16-month trend analysis
- Page 5: OMC activity and licence utilisation analysis

### Files
- NPA_OMC_Dashboard_2025.pbix — Power BI source file
- NPA_OMC_Dashboard_2025.pdf — Exported dashboard (5 pages)

## Author
Richard Courage Cobbinah
- LinkedIn: [Richard Courage Cobbinah](https://www.linkedin.com/in/courage-cobbinah-56531255/)
- GitHub: [courage-analytics-glitch](https://github.com/courage-analytics-glitch)
