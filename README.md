# Blinkit Sales Dashboard (Power BI)

## 1. Project Overview
This project presents an interactive Power BI sales dashboard analyzing Blinkit retail performance across item categories, fat content segments, and outlet types/sizes for stakeholders and mentors reviewing sales and customer ratings.

## 2. Dataset
- - **Source File:** `BlinkIT Grocery Data.xlsx` (currently at repository root; move to `data/` if reorganizing).
  

- **Scope:** Unedited raw dataset used as the source for Power BI modeling, KPI calculations, and slicer-driven exploration.

## 3. Data Preparation
- Loaded the raw dataset directly into Power BI without altering source records.
- Configured interactive slicers for `Outlet Type` (including Grocery Store and Supermarket tiers) and `Outlet Size`.
- Verified dashboard layout, label readability, and manual PNG export (`screenshots/dashboard.png`) alongside the PDF export (`screenshots/dashboard.pdf`).

## 4. KPI Definitions
- **Total Sales:** `1.20M` (overall revenue across the unfiltered dataset).
- **Average Sales:** `140.99` (average sales value per record/item).
- **Total Items:** `1.559K` (total item count tracked in the dashboard).
- **Average Rating:** `3.92` (mean customer rating across evaluated items).

## 5. Dashboard Preview
![Blinkit Sales Dashboard](screenshots/dashboard.png)

## 6. Key Findings & Recommendations
### Key Findings
1. **Unfiltered Baseline: ** Total Sales stands at '1.20M, Average Sales at '140.99, Total Items at '1.559K, and Average Rating at `3.92
2. **Category & Fat Content Mix:** Revenue concentration across item types and `Item Fat Content` split are visible in the bar and donut visuals.
3. **Outlet Segmentation: ** `Outlet Type and Outlet Size slicers enable direct comparison across store formats.

### Recommendations 
1. Prioritize stock availability and replenishment for high-performing item categories and Supermarket tiers.
2. Audit lower-performing Grocery Store segments to lift average order value and ratings.
3. Review fat-content labeling and targeted promotions in slower-moving segments.
  
