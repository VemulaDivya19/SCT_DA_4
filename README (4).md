# Task 04: Business Insights Report (Exploratory Data Analysis)

**SkillCraft Technology – Data Analyst Internship**

## Overview
This project performs **Exploratory Data Analysis (EDA)** on a multi-channel **Marketing Campaign Dataset** (`208` cleaned campaigns across 6 channels). Rather than building a predictive black-box model, the analysis focuses on **"The Why"**—diagnosing conversion funnel drop-offs, evaluating Customer Acquisition Cost (CAC) and Return on Investment (ROI), and delivering an executive **1-page Business Insights Summary Report** with budget reallocation recommendations.

## Key Findings & Budget Recommendations
- **Scale Budget (+30%) — Email Marketing & Content/SEO:** Highest ROI performers (**+1896.6%** and **+1317.3% ROI**) with the lowest acquisition costs (**$8.30** and **$13.15 CAC**).
- **Scale Profitably (+15%) — Paid Search (Google Ads):** Highest revenue-generating channel (**$1,663,096**) delivering a strong **+744.4% ROI**.
- **Optimize Mid-Tier Channels — Social Media & Influencer Partnerships:** Profitable (**+292.0%** and **+162.0% ROI**), requiring tighter audience retargeting to reduce mid-funnel drop-off.
- **Cut & Reallocate (-50%) — Display Ads:** Negative ROI (**-50.2%**) and high CAC (**$281.77**). Shifting half of Display budget into Email, SEO, and Paid Search boosts overall portfolio ROI.

## Repository Files
- `Marketing_Campaign_Raw_Data.csv` — Raw marketing dataset prior to cleaning
- `Cleaned_Marketing_Campaign_Data.csv` — Cleaned, standardized dataset with calculated funnel & ROI columns
- `SCT_DA_4.ipynb` — Jupyter Notebook with complete Python cleaning and EDA code
- `Business_Insights_Summary_Report.pdf` — Executive 1-page Business Insights & Budget Recommendation Report
- `Marketing_Funnel_ROI_EDA.png` — Visual dashboard showing the conversion funnel, channel ROI, spend vs. revenue, and CAC
- `README.md` — Project overview and documentation

## Visual Analysis
![Marketing Funnel and ROI EDA](Marketing_Funnel_ROI_EDA.png)
