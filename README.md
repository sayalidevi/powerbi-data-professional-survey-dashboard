# Data Professional Survey Dashboard — Power BI

An interactive Power BI dashboard analysing survey data from 600+ data professionals, covering salary, job roles, career paths, and job satisfaction. Built as part of [Alex The Analyst's](https://www.youtube.com/@AlexTheAnalyst) Power BI course final project.

![Dashboard Screenshot](image/powerbi_project1.jpg)

## About the Data
The dataset is a real survey of data professionals (collected by Alex The Analyst via LinkedIn), covering job title, country, salary, years of experience, programming languages used, and self-reported happiness with career switch, salary, and work-life balance.

## What I Did
- **Data cleaning & transformation** in Power Query: standardised inconsistent job title entries, split salary ranges into usable numeric fields, and handled missing/messy survey responses.
- **Data modelling**: built relationships between the survey table and supporting lookup tables (e.g. a custom sort-order table to control category ordering on visuals).
- **DAX measures**: calculated average salary, average age, and satisfaction scores broken down by job title and other dimensions.
- **Visualisation**: built clustered bar charts, gauges, treemaps, and donut charts, with conditional formatting to highlight key comparisons at a glance.

## Key Insights
- Average salary varies significantly by job title, with Data Scientists and Data Engineers at the top of the range.
- Most respondents report being satisfied with their work-life balance, though this varies by role.
- Python and SQL are the most commonly used languages across roles.
- A notable share of respondents switched into data from a different career path.

## Tools Used
Power BI (Power Query, DAX, Data Modelling)

## File
- [Power BI - Final Project.pbix](Power%20BI%20-%20Final%20Project.pbix)` — the full dashboard file (open in Power BI Desktop)

---
*Project completed as part of [Alex The Analyst's Power BI course](https://www.youtube.com/@AlexTheAnalyst). Dataset sourced from his Data Professional Survey.*
