---
layout: single
author_profile: true
title: Safety Stock Calculation Project
toc: true
toc_label: "Contents"
toc_sticky: true
---

**[View the full project repository on GitHub](https://github.com/JAAM3/OM620_Assignments)**

## Project Overview
Managing on-hand stock at the right level is a constant challenge. Supply chain disruptions, backorders, and seasonal swings in demand make stockouts hard to prevent, and safety stock is the buffer companies hold to absorb that risk. The goal of this project was to calculate the appropriate safety stock for each make to stock (MTS) SKU, using order-quantity variability and lead time from a company's transaction data.

Getting there took two stages: preparing the transaction data so it could be trusted, then using it to calculate safety stock at several service levels.

## Part 1: Preparing the Data

### Step 1: Standardize the column names
The transaction data used inconsistent column naming, so the first step was renaming every column to follow the same convention as the metadata. This makes the rest of the code consistent and easier to read.

![Code standardizing transaction column names to match the metadata](<Screenshot 2026-11-20 at 5.21.10 PM.png>)

### Step 2: Find and correct anomalies
Summarizing the numeric columns revealed two problems. Some lead-time values appeared to have been multiplied by 100, so they were corrected back to a realistic scale. We also found 40,630 negative order quantities. These were kept, because they likely represent returns, cancellations, or inventory adjustments rather than errors.

![Summary statistics of numeric columns used to identify anomalies](<Screenshot 2026-11-20 at 5.21.46 PM.png>)

### Step 3: Handle missing values
Transactions without a SKU were removed, since they can't be tied to a product. Missing values were checked column by column. Missing classifications were labeled "unknown" instead of dropped, so useful transactions were not lost.

![Count of missing values by column and the treatment applied](<Screenshot 2026-11-20 at 5.16.52 PM.png>)

### Step 4: Add a country column
Each manufacturing site code begins with a country code, so we used `str.startswith()` to create a country column, plus a second column with each country's full name. This allows breakdowns by country later on.

![Code creating country columns from manufacturing site codes](<Screenshot 2026-11-20 at 5.18.49 PM.png>)

### Step 5: Explore the cleaned data
With the data clean, we looked at its scope: 612 unique SKUs across 19 known manufacturing sites and 54 known divisions. We also calculated total sales (order quantity × unit price) and reviewed the top and bottom 10 transactions by quantity and by sales.

![Unique SKUs, sites, and divisions in the cleaned data](<Screenshot 2026-11-20 at 5.19.44 PM.png>)

## Part 2: Calculating Safety Stock

### Step 6: Filter to MTS SKUs and summarize each one
Safety stock applies to products made ahead of demand and held in inventory, so we filtered the data to make-to-stock (MTS) SKUs, which left 482. For each one, we calculated the minimum, maximum, average, median, variance, and standard deviation of order quantity, along with average lead time. The standard deviation and lead time are the two inputs the safety stock formula needs.

![Descriptive statistics of order quantity and lead time for each SKU](<Screenshot 2026-11-20 at 5.27.12 PM.png>)

### Step 7: Calculate safety stock at three service levels
Safety stock was calculated for each SKU using the standard deviation of order quantity, average lead time, and the Z-score for each service level: 75%, 90%, and 95%. A higher service level means a lower chance of a stockout, but more stock to hold.

![Safety stock for each SKU at 75%, 90%, and 95% service levels](<Screenshot 2026-11-20 at 5.28.19 PM.png>)

### Step 8: Identify the highest, lowest, and average requirements
Using the 95% service level, we identified the SKUs with the highest and lowest safety stock and the average across all SKUs.

![SKU with the highest safety stock at 95% service level](<Screenshot 2026-11-20 at 5.29.20 PM.png>)
![SKU with the lowest safety stock at 95% service level](<Screenshot 2026-11-20 at 5.29.39 PM.png>)
![Average safety stock across all SKUs at 95% service level](<Screenshot 2026-11-20 at 5.30.14 PM.png>)

## Results
At the 95% service level, SKU `53767219` had the highest safety stock requirement at 372.58 units, while SKU `9BC2A5C4` had the lowest at 52.37 units. The average across all 482 MTS SKUs was 141.61 units.

Because the service level was held constant, these differences come from differences in order-quantity variability, average lead time, or both. SKUs at the top of the list are the ones where unpredictable demand or long lead times put the most stock at risk, and they are the first place to look when reviewing inventory policy.
