# Bike-sales-excel-dashboard

![Dashboard Preview](Screenshot 2026-12-12 131100.png)

This is an interactive Excel dashboard analyzing customer demographics, income, commute distance, and age brackets to help identify the key factors driving bike purchases.

## Project Overview
This project walks through a complete end-to-end data analysis workflow in **Microsoft Excel**, transforming a raw dataset of 1,026 customer records into a clean and interactive dashboard.

* **Total Records (Raw):** 1,026 rows, 13 columns
* **Total Records (Cleaned):** 1,000 unique customers, 14 columns (481 buyers / 519 non-buyers)
* **Tool Used:** Microsoft Excel (Data Cleaning, Formulas, Pivot Tables, Charts & Slicers)

## Workbook Structure
| Sheet | Description |
| :--- | :--- |
| `bike_buyers` | Original raw dataset (1,026 records). |
| `Working Sheet` | Cleaned dataset (1,000 unique records) with engineered features. |
| `Pivot Table` | Summary tables breaking down bike purchases by income, gender, commute distance, and age bracket. |
| `Dashboard` | Interactive visual dashboard with charts and slicers for filtering. |

## Data Cleaning & Preparation
1. **Removed Duplicates:** Eliminated 26 duplicate rows (1,026 → 1,000 unique entries).
2. **Standardized Labels:**
   * `Marital Status`: Converted `M` / `S` to `Married` / `Single`.
   * `Gender`: Converted `F` / `M` to `Female` / `Male`.
   * `Commute Distance`: Renamed `10+ Miles` to `More than 10 Miles` for cleaner chart ordering.
3. **Feature Engineering:** Created an `Age Brackets` column grouping customers into three segments:
   * **Adolescent:** 25–30 years (110 customers)
   * **Middle Age:** 31–54 years (701 customers)
   * **Old:** 55–89 years (189 customers)

## Key Insights
* **Income & Purchases:** Bike buyers earn more on average (**$57,963**) than non-buyers (**$54,875**).
  * *Male:* **$60,124** avg (buyers) vs. **$56,208** avg (non-buyers)
  * *Female:* **$55,774** avg (buyers) vs. **$53,440** avg (non-buyers)
* **Commute Distance:** Short commutes drive the majority of sales. Customers commuting **0–1 miles** recorded the most purchases (**200 buyers** vs. 166 non-buyers), followed by **2–5 miles** (**95 buyers** vs. 67 non-buyers).
* **Age Demographics:** **Middle Age (31–54)** is the only group where buyers outnumber non-buyers (**383 buyers** vs. 318 non-buyers), accounting for nearly 80% of all bike sales in the dataset.

## How to Use
1. Download the `.xlsx` file from this repository (click the file name, then click the **Download raw file** button).
2. Open it in **Microsoft Excel**.
3. Navigate to the **Dashboard** tab and use the interactive slicers to filter the visuals as shown in the video.
