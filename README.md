# Employee Turnover & Engagement Analysis (IBM Workforce)

This project analyzes IBM workforce data to understand and predict voluntary attrition, identify the highest-risk employee segments, and quantify the business impact of targeted retention strategies. We combine segmentation, predictive modeling, and ROI scenario analysis to deliver executive-ready recommendations supported by Power BI dashboards.

---

## Project Goal
1. Diagnose the key drivers of attrition across roles and tenure  
2. Identify high-risk employee personas for targeted interventions  
3. Translate insights into retention strategies with measurable financial impact (ROI)

---

## Dataset
- **Source:** IBM HR / Workforce (public training dataset commonly used for attrition analysis)
- **Population:** **1,470 employees**
- **Target:** Attrition (Left vs. Stayed)
- **Baseline attrition rate:** **16.1% (237 leavers)**

---

## Methods
### 1) Exploratory Analysis & Segmentation
We explored attrition patterns across compensation, promotion timing, career level, overtime, travel, training, and engagement metrics to surface actionable trends.

### 2) Predictive & Diagnostic Modeling
- **Logistic Regression:** Quantified key drivers after controlling for role/level factors  
- **Decision Tree:** Built interpretable “attrition personas” to prioritize interventions with the highest leverage

### 3) ROI & Business Impact
We estimated annual attrition cost and evaluated two retention investment scenarios to compare net savings vs. ROI.

---

## Key Findings (Highlights)
- **Compensation & promotion timing** jointly shape attrition risk  
- **Overtime + early-career status** produces the highest-risk segment  
- **Frequent travel** materially increases attrition likelihood  
- **Engagement (job involvement) shows the steepest attrition gradient**, indicating strong upside for targeted interventions

---

## Recommendations (Actionable)
1. **Reduce structural overtime:** Audit high-overtime teams, rebalance capacity, and set overtime KPIs to reduce burnout  
2. **Mitigate high-travel risk:** Segment high-travel roles, rotate burden, add recovery buffers, and adjust incentives  
3. **Strengthen promotion & mobility:** Implement clear promotion criteria and standardized timelines supported by calibration reviews

---

## ROI Scenarios (Business Impact)
Using conservative assumptions and a replacement-cost approach:
- **Scenario A:** 15% attrition reduction with $0.1M investment → **~$1.3M net savings**, **~1300% ROI**
- **Scenario B:** 40% attrition reduction with $0.5M investment → **~$3.2M net savings**, **~640% ROI**

---

## Deliverables
- **Power BI Dashboard:** Attrition KPIs, personas, drivers, and intervention views  
- **Modeling Notebooks:** Logistic regression and decision tree workflows  
- **Presentation Deck:** Executive summary, findings, and ROI story

---

## Repository Structure
- `IBM Analytics.pdf` — final presentation deck (executive storyline + visuals)
- `DSO550 Final Project Powerbi File.pbix` — Power BI dashboard (interactive)
- `DSO550 Final Project Powerbi File.pdf` — exported dashboard views
- `Logistic Regression.ipynb` — logistic model, driver interpretation
- `Decision Tree.ipynb` — persona modeling and prioritization
- `Regressions Visuals.ipynb` — supporting visual analysis

---

## Tools
Python (pandas, scikit-learn), Excel, Power BI

---

## Team
People First Analytics Team: Chenduojia (Claudia) Lyu, Beibei (Kiki) Huang, Kailin Xu, Andre Kato, Simon (Xingyang) Chen
