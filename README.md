
<h1 align="center">🚀 Career Progression & Promotion Gap Analysis</h1>
<h3 align="center">Proactive Workforce Intelligence for Palo Alto Networks</h3>

<div align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI"/>
  <img src="https://img.shields.io/badge/scikit_learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" alt="Scikit-Learn"/>
</div>

<br>

> **"Moving from predictive attrition modeling to proactive career trajectory optimization."**  
> *Author:* **Hemant Sharma** | *Institution:* **Unified Mentor**

---

## 🌐 Live Dashboard
Explore the interactive data application here:  
👉 **[Career Progression & Promotion Gap Analysis](https://paloaltoanalyticsappdashboard-5jugo6wwnxgx6ukjhgpqjt.streamlit.app/)**

---

## 🎯 Project Overview

Many employees leave an organization not because of immediate dissatisfaction, but due to long gaps between promotions, role stagnation, and weak managerial continuity. Traditional attrition models predict *who* might leave, but fail to explain the structural career issues driving that decision. 

This project addresses this gap by introducing **Career Trajectory Intelligence**. By focusing on engineered career metrics, machine learning clustering, and proactive retention KPIs, this analysis helps Palo Alto Networks identify employees who are not yet disengaged but show clear signals of career stagnation.

---

## 📊 Power BI Dashboard Pages

<div align="center">
  <h3>1. Workforce Overview & Career Clustering</h3>
  <img src="Picture1.png" alt="Page 1: Workforce Overview" width="800"/>
  <br><br>

  <h3>2. Promotion Gap & Stagnation Monitor</h3>
  <img src="Picture2.png" alt="Page 2: Promotion Gap Monitor" width="800"/>
  <br><br>

  <h3>3. Proactive Retention Opportunities</h3>
  <img src="Picture3.png" alt="Page 3: Retention Opportunities" width="800"/>
  <br><br>

  <h3>4. Managerial Continuity & Impact</h3>
  <img src="Picture4.png" alt="Page 4: Managerial Insight" width="800"/>
</div>

---

## 🧠 Data Science Methodology

<details>
  <summary><b>1. Feature Engineering</b> (Click to Expand)</summary>
  
  Transformed baseline tenure variables into dynamic velocity metrics:
  *   **Promotion Gap Ratio:** `YearsSinceLastPromotion / YearsAtCompany`
  *   **Role Stagnation Index:** `YearsInCurrentRole / YearsAtCompany`
  *   **Training Intensity Score:** `TrainingTimesLastYear / YearsAtCompany`
  *   **Manager Stability Indicator:** `YearsWithCurrManager / YearsAtCompany`
</details>

<details>
  <summary><b>2. Unsupervised Learning (K-Means Clustering)</b> (Click to Expand)</summary>
  
  Segmented the workforce into 5 behavioral typologies based on progression data:
  1.  **Fast-Track Performer:** Low tenure, extremely low promotion gap.
  2.  **Stable Long-Term Contributor:** Long tenure, consistent promotions, high managerial stability.
  3.  **Early-Career Explorer:** Minimal tenure, near-zero promotion gap.
  4.  **Promotion-Stalled (Early Stage):** High gap ratio relative to short tenure.
  5.  **High-Risk Stagnation Profile:** Long-tenured employees with deep engagement decay.
</details>

<details>
  <summary><b>3. Proactive KPIs & Retention Index</b> (Click to Expand)</summary>
  
  Created a custom index filtering out already departed employees to focus purely on salvageable talent. Employees were categorized into **High, Medium, and Low Opportunity** based on a synthesis of their structural stagnation and ongoing engagement scores.
</details>

---

## 💻 Dashboard Modules

The Power BI Dashboard features four interactive modules designed for HR stakeholders:

1.  🍩 **Career Path Clustering:** Macro-level view of workforce distribution and career patterns.
2.  📈 **Promotion Gap Monitor:** Localized drilling into department and role-level stagnation insights with adjustable threshold sliders.
3.  🎯 **Retention Opportunity Panel:** A tactical, actionable interface identifying specific individuals requiring intervention, paired with algorithmically suggested actions (e.g., *Enroll in training + promotion review*).
4.  👥 **Managerial Insight:** Leadership metrics regarding team-level stagnation signals correlated with manager tenure.

---

## 🛠️ Tech Stack

*   **Data Processing & Engineering:** Python, Pandas, NumPy
*   **Machine Learning:** Scikit-Learn (StandardScaler, KMeans)
*   **Business Intelligence:** Microsoft Power BI (DAX, Power Query)

---


<div align="center">
  <i>Built with data-driven passion by Hemant Sharma for the Unified Mentor x Palo Alto Networks Career Intelligence Project.</i>
</div>
