# Marketing Performance & Budget Optimization Dashboard
Problem: A marketing team is running campaigns across multiple paid channels, but leadership does not know which
campaigns are truly profitable and which are wasting budget. The current decisions are based on traffic volume rather than
financial efficiency. In this project, you will act as the marketing analyst responsible for evaluating campaign performance
by calculating key KPIs such as CTR, conversion rate, CPA, ROAS, and ROI. Your task is to identify which channels
generate efficient returns, which ones underperform, and how budget should be redistributed. The goal is to deliver a clear
data-backed recommendation on where to scale, optimise, or cut spend to maximise marketing profitability.

📊 Project Overview
This project provides a comprehensive analysis of multi-channel marketing performance across the United States. By integrating Python for data orchestration and Power BI for advanced visualization, I transformed raw campaign data into a decision-making tool that identifies high-value customer segments and optimizes advertising spend.

🛠️ Tech Stack
Data Cleaning & Processing: Python (Pandas, NumPy, Seaborn)

Business Intelligence: Power BI Desktop

Data Source: Multi-channel Marketing CSV (12,000+ records)

Concepts: ROAS, CPA, CVR, Attribution Modeling, Data Normalization.

🚀 Key Features
Executive Summary Layer: High-level KPI cards with automated trend insights (e.g., "Google Ads Highest CPC").

Normalized Performance Tracking: A custom "Average Daily Revenue" trend line that corrects for calendar artifacts (like the February dip).

Hierarchical Deep-Dives: Matrix views allowing stakeholders to drill down from broad demographics (Age) to specific personas (Tech Enthusiasts).

Geographic Heatmaps: Performance-coded mapping to identify profitable markets vs. high-cost regions.

📈 Top Insights & Recommendations
Scale the "Power Persona": Women aged 35-44 (Tech Enthusiasts) represent our highest efficiency with an 8.12% CVR and 6.04x ROAS.

Budget Reallocation: Identified Houston as a high-potential market where CPA is $10 lower than the New York average.

Efficiency Caps: Recommended a $645 CPA ceiling for the Men 25-34 Health segment to protect net margins.

Targeting Audit: Data proved that "All Ages" broad targeting is significantly underperforming compared to niche demographic segments.

🐍 Data Transformation (Python)
To ensure data integrity, I utilized a Python pipeline to:

Handle missing values (NaN and NaT) to prevent visual artifacts in Power BI.

Validate data types for financial metrics.

Generate high-density Seaborn heatmaps to cross-validate conversion clusters.
<img width="965" height="751" alt="image" src="https://github.com/user-attachments/assets/0713b976-1479-41dd-9716-32c1f0ae8349" />

