# US Healthcare Cost & Resource Utilization Analysis

## Overview
Analyzed **10,000+ hospital admission records** (2018–2023) to uncover demographic disease patterns, healthcare billing drivers, and hospital workload trends for executive decision-making.

## Tools Used
- **Python (Pandas, Matplotlib, Seaborn)** – Data cleaning, EDA, and visualizations
- **SQL** – Aggregations, demographic segmentation, and billing analysis
- **Power BI / Excel** – Interactive dashboarding & KPI tracking

## Data Cleaning Highlights
- Removed 11 empty columns and standardized column headers.
- Fixed OCR errors (`'8I'` → `81` in Age for 158 rows; `'O'` → `'0'` in Billing Amount).
- Standardized inconsistent labels (`'M '` → `'Male'`, `'Emer '` → `'Emergency'`, casing in Medical Condition).
- Parsed mixed date formats and engineered `Age_Group` (MECE buckets) and `Length_of_Stay_Days`.

## Key Insights & Recommendations
1. **Demographics:** Asthma peaks in young adults 18–34 (26.7%), while Arthritis doubles in seniors 71+ (20.2%).
2. **Cost Optimization:** Cancer ($39.7K avg) and Diabetes ($30.1K avg) drive the highest bills; Emergency admissions average higher ($24.3K) than Elective ($23.0K).
3. **Resource Management:** Admissions peak Mon–Tue while Emergency cases stay steady (~35.9%) even on weekends.

## Visuals
![Demographics](Data%20Set.png)
![Billing](Data%20Set(1).png)
![Admissions](Data%20Set%202.png)
