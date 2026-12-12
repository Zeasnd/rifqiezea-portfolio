# Telecom Churn Early-Warning & Proactive CRM Command Center

[![Live Dashboard](https://img.shields.io/badge/Live_Dashboard-GitHub_Pages-0F4C5C?style=for-the-badge&logo=github)](https://zeasnd.github.io/rifqiezea-portfolio/)
[![Program](https://img.shields.io/badge/GCI_World_April_2026-Matsuo--Iwasawa_Lab,_UTokyo-D97706?style=for-the-badge)](https://github.com/Zeasnd/rifqiezea-portfolio)

An end-to-end machine learning, behavioral segmentation, and proactive CRM retention decision system built on **100,000 wireless subscriber accounts** for the **Global Consumer Intelligence (GCI) World April 2026** program (Matsuo-Iwasawa Laboratory, The University of Tokyo).

👉 **Launch Interactive Command Center:** [https://zeasnd.github.io/rifqiezea-portfolio/](https://zeasnd.github.io/rifqiezea-portfolio/)

---

## Key Business & Modeling Highlights

| Metric / Dimension | Verified Result | Strategic Impact |
| :--- | :--- | :--- |
| **Subscriber Scope** | `100,000` accounts (`100` features) | `49.56%` baseline churn (`$2.87M/mo` or `$34.44M/yr` at risk @ `$57.91` ARPU) |
| **ML Model Performance** | **Random Forest (`62.43%` Accuracy)** | `+11.99 pp` lift over `50.44%` majority-class baseline on untouched `20%` hold-out set |
| **Top Behavioral Drivers** | `eqpdays` (`0.0308`) & `change_mou` (`0.0247`) | Isolates ageing handsets (`>400d`) and sudden usage/overage shocks (`>$14.23/mo`) |
| **Projected Year-1 ROI** | **`+$3.23M` Net Benefit (`1,540%` ROI)** | Conservative `10%` retention lift (`~4,956` users/mo) with **Month-1 Payback (`+$132K`)** |

---

## Interactive Dashboard Modules

1. **Strategic Overview & Population Sankey Flow:** End-to-end visual funnel tracing all `100,000` accounts from baseline exposure (`$34.44M/yr`) through 4-tier CRM routing to recovered annual revenue.
2. **Financial ROI & Sensitivity Simulator:** Real-time What-If sliders (Retention Lift %, ARPU, Setup & Maintenance Costs), Financial Waterfall bridge, 12-Month Cumulative Cash Flow chart, Sensitivity Matrix, and one-click **CSV Scenario Export**.
3. **Behavioral EDA & Random Forest Explainability Lab:** Cohort comparison (`Retained` vs. `Churned`) and filterable Top 10 Gini Importance rankings grouped by CRM lever.
4. **Live Subscriber Triage Sandbox & Batch CRM Queue:** Real-time risk scoring gauge, SHAP-style risk driver breakdown, behavioral radar comparison, and a 12-account interactive CRM queue routing subscribers into **Tier 1A**, **Tier 1B**, **Tier 2**, or **Tier 3**.
5. **Data Pipeline, 3-Month Rollout & Risk Governance:** 5-step zero-null preprocessing architecture (`random_state=42`) and phased rollout featuring a Month-2 `5,000-account` controlled A/B pilot.

---

## Tech Stack

* **Machine Learning & Data Pipeline:** Python 3, `pandas`, `scikit-learn` (`RandomForestClassifier`), `matplotlib` / `seaborn`
* **Interactive Web Command Center:** HTML5, Tailwind CSS, Alpine.js, Apache ECharts 5, Lucide Icons

---

**Author:** Rifqie Zeaurrakhman — Agricultural Engineering, Universitas Padjadjaran
