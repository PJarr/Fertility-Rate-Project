# Fertility Rate Dashboard w/ Power Bi

## Introdution

This dashboard was created to explore the **key factors influencing fertility rates** and to better understand why fertility is declining in many countries despite increasing wealth and economic prosperity.

The dataset primarily covers *the period from the 1990s to 2023*, with selected indicators available as early as the 1950s.

The project is structured into four intuitive pages, enabling users to analyze global trends, explore country-specific dynamics, and examine the economic, social, and policy drivers shaping fertility patterns across the world.


## 🛠 Skills Showcased

This project demonstrates a wide range of Power BI and data analysis skills applied to a real-world demographic problem. Below is an overview of the key capabilities utilized:

- ⚙️ Data Transformation (ETL) with Power Query: Cleaned, standardized, and integrated multiple datasets (World Bank, UN) by handling missing values, aligning country naming conventions, and reshaping data into a consistent analytical format.

- 🧠 Data Modeling (Star Schema): Designed an optimized data model with a central fact table and dimension tables (Country, Date, Indicator), enabling scalable analysis and efficient filtering.

- 📐 DAX & Advanced Measures: Developed dynamic measures for KPIs such as Fertility Rate, GDP per Capita, and Female Labor Force Participation, including:
  - Year-over-Year calculations
  - Period-based comparisons
  - Cross-country correlation metrics (e.g., GDP vs Fertility)

- 📊 Analytical Visualizations: Built advanced and insight-driven visuals, including:
  - Quadrant scatter plots (economic vs demographic positioning)
  - Time-series analysis (country-level trends)
  - Animated maps (global fertility transition)
  - Comparative charts (region and income group analysis)

- 🌍 Geospatial Analysis: Used map visualizations to explore global fertility patterns and regional disparities.

- 📈 KPI & Insight Design: Created intuitive KPI cards with contextual metrics (e.g., end-of-period values, long-term change), focusing on clarity and business readability.

- 🎨 Dashboard Design & Storytelling: Designed a clean, consulting-style layout with a strong focus on:
  - visual hierarchy
  - consistency in naming and formatting
  - data storytelling across multiple pages

- 🖱 Interactive Reporting:
  - Slicers: Enabled dynamic filtering by country, year, region, and income group
  - Drill-through: Provided seamless navigation from global view to country-level analysis
  - Tooltips: Enhanced context with additional metrics and explanations
  - Cross-filtering: Allowed intuitive exploration across visuals

- 🔍 Statistical Analysis: Implemented correlation analysis (Pearson coefficient) to evaluate relationships between fertility and socio-economic indicators.

- 🧩 UX & Analytical Thinking: Applied best practices in dashboard usability, ensuring that each visual provides context, comparison, or trend insight.

## Dashboard Overview

![alt text](Dashboard_overview.gif)

The dashboard is structured into four dedicated pages, each designed to answer a different analytical question and guide the user from global trends to deeper insights.

[View interactive dashboard here on the Power BI Service](https://app.powerbi.com/view?r=eyJrIjoiYTQyYzliZjUtMjlhMy00OGJkLTljMjctN2RiMzQ0NDViMjhiIiwidCI6ImRmODY3OWNkLWE4MGUtNDVkOC05OWFjLWM4M2VkN2ZmOTVhMCJ9)


### 🌍 Global Fertility Overview
![alt text](<Global Fertility Overview.png>)
This page provides a high-level perspective on global fertility trends and demographic shifts.

It highlights key indicators such as global fertility rate, the share of countries below the replacement level, median age, and population growth. These KPIs are complemented by historical comparisons to show long-term changes.

The map visualization enables users to explore the geographical distribution of fertility rates across countries, while the time-series chart illustrates the global decline in fertility over the past decades. A comparative chart further breaks down fertility levels across regions.

👉 Key questions answered:

How has global fertility changed over time?
Which regions have the highest and lowest fertility rates?
How widespread is below-replacement fertility?

### 🧭 Country Profile
![alt text](<Country Profile.png>)
This page focuses on a single country, allowing users to analyze its demographic and economic evolution over time.

Users can select a country and a time range to explore how key indicators such as fertility rate, GDP per capita, median age, and female labor force participation have changed.

The visualizations emphasize trends over time, helping to understand how economic growth, urbanization, and demographic changes interact within a specific country.

👉 Key questions answered:

How has fertility evolved in a given country?
How does economic growth relate to demographic change?
What structural shifts (aging, labor participation) are occurring?

### 📉 Drivers of Fertility
![alt text](<Drivers of Fertility.png>)
This page explores the relationships between fertility and key socio-economic factors across countries.

The central visualization is a quadrant scatter plot (GDP vs Fertility), which categorizes countries into different development stages. Additional scatter plots analyze relationships between fertility and female labor participation, urbanization, and unemployment.

KPI cards display correlation coefficients, quantifying the strength and direction of these relationships.

👉 Key questions answered:

What factors are most strongly associated with fertility rates?
How does economic development impact fertility?
Do urbanization and female workforce participation influence fertility?

### 👨‍👩‍👧 Family Policy
![alt text](<Family Policy.png>)
This page examines the potential impact of family-related policies on fertility.

It focuses on maternity and paternity leave, comparing their availability across regions and income groups. Scatter plots are used to explore whether longer leave policies are associated with higher fertility rates.

The page combines policy indicators with demographic data to provide a broader context for understanding fertility patterns.

👉 Key questions answered:

Do family policies influence fertility levels?
How do maternity and paternity leave vary across regions?
Are policy interventions associated with higher fertility?

## 📌 Conclusions

This analysis highlights several key patterns and insights into global fertility trends:

🌍 Global fertility is consistently declining
Over the past decades, fertility rates have decreased across most regions, with a growing number of countries falling below the replacement level of 2.1.
💰 Economic development is strongly associated with lower fertility
The negative correlation between GDP per capita and fertility suggests that as countries become wealthier, fertility rates tend to decline.
🏙 Urbanization and lifestyle changes play a significant role
Higher levels of urban population are linked to lower fertility, likely due to shifting lifestyles, higher living costs, and changing social norms.
👩‍💼 Female labor force participation shows a moderate relationship with fertility
While the relationship is weaker than GDP or urbanization, increased participation of women in the workforce is associated with structural changes affecting fertility patterns.
⚖️ Family policies alone do not fully explain fertility differences
Although maternity and paternity leave vary across countries, the analysis does not indicate a strong direct relationship with fertility rates, suggesting that broader socio-economic factors play a more dominant role.
🌐 Countries follow different development paths
The quadrant analysis shows distinct groups of countries, from developing economies with high fertility to advanced economies with aging populations, highlighting different stages of demographic transition.

## 🎯 Final Takeaway

Fertility trends are shaped by a complex interaction of economic development, social transformation, and demographic structure.
No single factor explains the decline — instead, it is the combined effect of modernization, urbanization, and shifting societal roles.