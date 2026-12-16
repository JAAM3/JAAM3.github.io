---
layout: single
author_profile: true
title: Transportation Cost Estimation and Forecasting
toc: true
toc_label: "Contents"
toc_sticky: true
---

**[View the full project repository on GitHub](https://github.com/jaam3/OM-621-Assignments)**

### Executive Summary
A company's divisions ship products both to customers and internally through third-party logistics providers, but invoices for those shipments arrive weeks to months after the shipment occurs. Until the bill arrives, the cost is invisible, so budgets and division cost allocations are always working from an incomplete picture. This project follows that problem from framing to forecast across three assignments.

I began by building a storyboard, using a local company as a practice case, to define who needs this analysis (the Director of Supply Chain), what decisions they face, and how data could support the solution.

![Post-it note storyboard outlining the audience, issue, and recommendation](https://raw.githubusercontent.com/jaam3/OM-621-Assignments/main/docs/storyboard.png)

Next, I moved from the big idea into the data. Invoice delay depends on how goods move: container shipments wait one to two months to be billed, while parcels are billed almost immediately. Costs also follow a yearly cycle, building toward a late-year peak.

![Box plot showing container modes have the longest invoice delays](https://raw.githubusercontent.com/jaam3/OM-621-Assignments/main/plots/invoice_delay_by_mode.png)

[View the analysis notebook](https://github.com/jaam3/OM-621-Assignments/blob/main/notebooks/assignment_2.ipynb)

Finally, I built an interactive dashboard in Power BI that breaks down cost and delay by site, mode, and division, and forecasts monthly cost 12 months ahead from shipping dates, with 12-month seasonality built in.

![Power BI forecast of monthly transportation cost](https://raw.githubusercontent.com/jaam3/OM-621-Assignments/main/pbi/Forecast.png)

[Download the Power BI file (.pbix)](https://github.com/jaam3/OM-621-Assignments/blob/main/pbi/OM621_Assignment3.pbix) ·
[View it live in Power BI Service](https://app.powerbi.com/links/s19d27rkgN?ctid=128753ab-cb28-4f82-9733-2b9b91d2aca9&pbi_source=linkShare) *(CSUSM sign-in required)*

The result: the business can anticipate transportation costs when goods ship instead of reacting after they are invoiced.

### Breakdown by Assignment

#### Framing the Problem
***Assignment 1***

As an introductory exercise, I used a local company of my choosing, HRE Performance Wheels, to practice framing the problem before any data was available. HRE designs and manufactures wheels and also runs accessories and apparel divisions, each with its own transportation needs. The framing follows *Storytelling with Data* by Cole Nussbaumer Knaflic.

**Who, What, and How**
- **Who:** The Director of Supply Chain, with executive leadership and division managers as key stakeholders, since transportation costs hit their budgets directly.
- **What:** A reliable way to estimate transportation costs before invoices arrive, so leadership can set and adjust division budgets from expected costs.
- **How:** Stakeholder interviews, data requests, and data cleaning, followed by an analysis of historical shipment and invoice data to find cost and delay patterns and build a reliable forecast.

**Data Needs**
- **Exploratory:** shipping and invoice dates, mode, carrier/3PL, origin and destination, division, and invoice amount, to find where delays and costs come from.
- **Explanatory:** budget vs. actual cost by division, and estimated vs. invoiced cost, to show leadership the gap and measure forecast accuracy.

**The 3-Minute Story**

HRE relies on third-party logistics providers to move products for each of its divisions, but invoices for those shipments can arrive weeks or months after the goods ship. Until invoices are sent, management is budgeting with an incomplete picture: a division can't finalize a budget when costs are unpredictable.

By studying past shipments and invoices, HRE can learn what drives transportation costs and estimate them as soon as goods ship, assigning them to the right division immediately. As invoices arrive, comparing them to the estimates shows how accurate the forecast is and helps make it better over time.

The goal is to move HRE from reacting to transportation costs after they are invoiced to anticipating them, so each division can budget for its transportation costs in advance.

#### Finding the Gap
***Assignment 2***

With the data in hand, I used Python (pandas and plotnine) to explore it. Because the data did not include a delay column, I created one by converting the shipping and invoice dates to datetime and subtracting them. Every chart was then refined from a "before" to an "after" version, removing clutter and adding color only where it pointed to the finding.

**What the data did and did not include**
The data covered site, mode, region, destination, shipping and invoice dates, and invoice amount, but not the carrier/3PL information I had planned to request, and "division" was not defined. Missing site and mode values were labeled "Unknown" rather than dropped.

**Key findings**
- **Volume:** Site US77 placed the most transportation tasks in every region. Less-than-truckload and full truckload were the most-used modes, nearly tied.
- **Delay is not the same everywhere:** Delays are right-skewed and look very similar across regions and sites, but they differ sharply by mode. Container shipments take the longest to be invoiced (less-than-container load has a median of about 60 days), while parcels are billed almost immediately.
- **Delay and cost:** Longer delays are loosely associated with larger invoices, but delay alone does not explain the amount.
- **Seasonality and growth:** Monthly costs build through each year to a late-year peak, then drop. Total spend grew from about $716M in 2022 to $1,062M in 2024 while the number of shipments stayed flat at about 69,500 a year, so the average cost per shipment is rising.

![Monthly invoice totals by transportation mode, showing a yearly cycle and growth](https://raw.githubusercontent.com/jaam3/OM-621-Assignments/main/plots/monthly_invoice_totals_by_mode.png)

These patterns shaped the dashboard: mode explains when costs will be billed, and the yearly cycle explains when they will be high, which is why the forecast uses 12-month seasonality.

[View the full notebook](https://github.com/jaam3/OM-621-Assignments/blob/main/notebooks/assignment_2.ipynb)

#### Closing the Gap
***Assignment 3***

The final step turned the analysis into a tool managers can use. Using a similar but separate dataset (transportation invoices plus site and division tables), I built a Power BI dashboard through the full process of extracting and transforming the data, modeling it, and visualizing it:

- **Transform:** Replaced coded mode names (e.g., `less_container_load`) with readable labels, and showed sites by city name instead of site code.
- **Model:** Connected the invoice, site, and division tables in a schema, and added a DAX `Delay` column (days between shipping and invoice dates).
- **Time:** Built the year slicers and monthly forecast on **shipping dates**, so costs are counted when they are incurred, not when they are billed.

**Overview:** Total cost and average delay by site, and cost by mode and region.
![Overview page](https://raw.githubusercontent.com/jaam3/OM-621-Assignments/main/pbi/Overview.png)

**Delay Analysis:** Average delay by mode with standard-deviation error bars, and delay histograms for each mode.
![Delay Analysis page](https://raw.githubusercontent.com/jaam3/OM-621-Assignments/main/pbi/Delay_Analysis.png)

**Forecasting by Mode:** Monthly cost history with a 12-month forecast and 12-month seasonality, filterable by site, division, and mode.
![Forecasting by Mode page](https://raw.githubusercontent.com/jaam3/OM-621-Assignments/main/pbi/Forecast.png)

A fourth page, *Data, Terms, and Definitions*, holds the project overview, data sources, glossary, and contact information, and can be reached from an information button on every page.

[Download the Power BI file (.pbix)](https://github.com/jaam3/OM-621-Assignments/blob/main/pbi/OM621_Assignment3.pbix) ·
[View it live in Power BI Service](https://app.powerbi.com/links/s19d27rkgN?ctid=128753ab-cb28-4f82-9733-2b9b91d2aca9&pbi_source=linkShare) *(CSUSM sign-in required)*

### Repository Structure
- `data/`: Assignment 2 dataset (`tr_data_22_24.csv`)
  - `tcef/`: Assignment 3 datasets (invoices, sites, divisions)
- `notebooks/`: Python analysis notebook and references
- `plots/`: refined charts from the Python analysis
- `pbi/`: Power BI dashboard file and page screenshots
- `docs/`: Assignment 1 report and storyboard

### Data
All data was provided as course files for OM 621. The Assignment 2 and Assignment 3 invoice files share the name `tr_data_22_24.csv` but contain different data, so they are kept in separate folders.

### References
Bobbitt, Z. (2024, April 26). *How to use geom_text() in R.* Statology. https://www.statology.org/r-geom_text/

HRE Performance Wheels. (n.d.). *About HRE.* https://www.hrewheels.com/corporate/company

HRE Performance Wheels. (n.d.). *Frequently asked questions.* https://www.hrewheels.com/faqs

Kanerika. (n.d.). *Small multiples for new card visuals in Power BI.* https://kanerika.com/blogs/small-multiples-for-new-card-visual-in-power-bi/

KarinSzilagyi. (2025). *Where is the multi-row card?* [Online forum post]. Microsoft Fabric Community. https://community.fabric.microsoft.com/t5/Desktop/Where-is-the-Multi-Row-card/m-p/4897470

Knaflic, C. N. (2015). *Storytelling with data: A data visualization guide for business professionals.* Wiley.

Microsoft. (n.d.). *Create a card visual in Power BI.* Microsoft Learn. https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-card

The pandas development team. (n.d.). *pandas.Grouper.* pandas documentation. https://pandas.pydata.org/docs/reference/api/pandas.Grouper.html

The pandas development team. (n.d.). *pandas.Series.dt.days.* pandas documentation. https://pandas.pydata.org/docs/reference/api/pandas.Series.dt.days.html