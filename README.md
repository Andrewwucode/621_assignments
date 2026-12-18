# Transportation Cost and Invoice Delay Analysis

**OM 621 — Visual Analytics and Data Storytelling**

## Executive Summary

This project demonstrates the application of data storytelling, exploratory data analysis, and interactive data visualization to investigate transportation costs and invoice delays.

The project consists of three stages:

- **Assignment 1:** Develop a business story and storyboard to communicate a transportation budgeting problem.
- **Assignment 2:** Conduct exploratory data analysis using Python to identify transportation activity, invoice delay patterns, and historical cost trends.
- **Assignment 3:** Develop an interactive Power BI dashboard to visualize transportation costs, analyze invoice delays, and forecast future transportation expenses.

The overall objective is to support data-driven transportation budgeting and business decision-making.

## Assignment 1 — Data Storytelling

### Business Problem

This assignment presents a hypothetical business scenario involving Spirit Halloween. Increasing demand for Marvel superhero costumes creates a need to evaluate transportation expenses and determine whether an increased transportation budget is necessary.

Delayed transportation invoices make it difficult to accurately estimate transportation expenses and plan future budgets.

### Objective

Develop a three-minute business story and storyboard for the Vice President of Supply Chain to communicate the business problem, identify data requirements, and recommend a data-driven approach to transportation budgeting.

### Proposed Solution

- Analyze historical transportation costs and invoice delays.
- Compare costs across transportation modes.
- Identify historical transportation cost trends.
- Evaluate whether projected customer demand supports an increased transportation budget.

### Three-Minute Business Story

_The following story is presented as part of a hypothetical business scenario._

Marvel movies are currently the hottest thing this year. Movies like Spider-Man have broken box office records this year, and the long-awaited Avengers: Doom’s Day is out in theaters at the end of the year. Costumes like Spider-Man and other superheroes have created a huge demand this year. Not only has Spider-Man broken records this year, but we are looking to break records of our own by selling more superhero costumes than in previous years. We are currently looking at a backlog for Marvel characters.

We are in dire need of ramping up our supply for all superhero costumes, and more specifically, we are not currently able to keep up with demand for Spider-Man costumes. However, by increasing our supply this late in the year, we may need to use faster and more expensive transportation methods to get these costumes to our stores on time. Since transportation invoices can be delayed for weeks or months, it will be difficult to track how much we are actually spending while these shipments are taking place. We need to estimate our transportation costs while still meeting the increased demand. It is crucial that we get these products to stores on time because Spirit Halloween is a seasonal business.

From here, I will use data visualizations to show Shawn the estimated transportation costs, historical transportation methods, historical invoice delays and superhero costume demand.

### Storyboard

![Transportation Budget Storyboard](plots/storyboard.png)

### Project Deliverable

[View Assignment 1 — Data Storytelling](<assignment1_621%20(1).pdf>)

## Assignment 2 — Exploratory Data Analysis

### Objective

Conduct exploratory data analysis using Python to investigate transportation activity, invoice delays, and historical transportation costs.

### Analytical Steps

1. **Data Availability and Quality:** Examine missing values, data types, and data quality.
2. **Transportation Activity Analysis:** Analyze transportation activity across manufacturing sites, regions, and transportation modes.
3. **Invoice Delay Analysis:** Examine invoice delay distributions and their relationship with invoice amounts.
4. **Invoice Delays by Transportation Mode:** Compare invoice delay patterns and variability across transportation modes.
5. **Transportation Cost Trends:** Analyze monthly transportation expenses and historical trends.

### Project Deliverable

[View Python Notebook](notebook/assignment_2.ipynb)

### Selected Visualizations

#### Transportation Activity by Mode

![Transportation Activity by Mode](plots/q2.3.png)

#### Invoice Delay Distribution by Region

![Invoice Delay Distribution](plots/q3_delay_histogram_region.png)

#### Invoice Delays by Transportation Mode

![Invoice Delays by Mode](plots/q4_delay_by_mode.png)

#### Monthly Transportation Cost Trends

![Monthly Transportation Costs](plots/q5_monthly_invoice_total.png)

## Assignment 3 — Interactive Power BI Dashboard

### Objective

Develop an interactive Power BI dashboard that builds upon the exploratory data analysis conducted in Assignment 2 to support transportation cost analysis, invoice delay analysis, and future transportation budgeting.

### Dashboard Features

- Interactive filtering and slicers.
- Transportation cost comparisons.
- Invoice delay analysis.
- Twelve-month transportation cost forecasting.
- Comparisons across manufacturing sites, divisions, regions, and transportation modes.

### Dashboard Pages

#### Overview

Provides a general overview of transportation costs and average invoice delays.

![Overview](plots/pbi_overview.png)

#### Delay Analysis

Examines invoice delay distributions and variability across transportation modes.

![Delay Analysis](plots/pbi_delay_analysis.png)

#### Forecast

Provides a twelve-month forecast of transportation expenses.

![Forecast](plots/pbi_forecast.png)

#### Comparison

Compares transportation performance across divisions and regions.

![Comparison](plots/pbi_comparison.png)

### Project Deliverable

[Download Power BI Dashboard](pbi/A3.pbix)

## Key Findings and Accomplishments

### Key Findings

- US77 had the highest transportation activity among manufacturing sites.
- Less-than-truckload (LTL) was the most frequently utilized transportation mode.
- Invoice delay distributions were right-skewed across all three regions.
- No clear relationship was observed between invoice delays and invoice amounts.
- Less-than-container-load (LCL) had the longest invoice delays and greatest variability.
- Monthly transportation costs demonstrated possible seasonal patterns that could support future cost forecasting.

### Accomplishments

- Developed a business story and storyboard for executive decision-making.
- Applied data cleaning, transformation, and exploratory data analysis using Python.
- Created effective visualizations using visual analytics and data storytelling principles.
- Developed an interactive Power BI dashboard with twelve-month forecasting.
- Integrated business storytelling, exploratory analysis, and interactive visualization into a cohesive analytics project.

## Tools and Technologies

- Python
- Pandas
- Plotnine
- Jupyter Notebook
- Microsoft Power BI
- GitHub

## Repository Structure

| Folder      | Description                                                 |
| ----------- | ----------------------------------------------------------- |
| `data/`     | Transportation, manufacturing site, and division datasets   |
| `notebook/` | Python exploratory data analysis notebook                   |
| `plots/`    | Storyboard, Python visualizations, and Power BI screenshots |
| `pbi/`      | Interactive Power BI dashboard                              |
