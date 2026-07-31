# Career Progression & Promotion Gap Analysis — Palo Alto Networks

**Retention optimization through career trajectory intelligence.**

Traditional attrition models predict *who* might leave. This project explains *why* employees may eventually disengage — by uncovering promotion gaps, role stagnation, and manager-continuity signals across the workforce, before disengagement becomes visible in conventional attrition data.

Built as a data analytics internship project for **Unified Mentor**, by **Hemant Sharma**.

🔗 **Live dashboard app:** [https://paloaltoanalyticsappdashboard-5jugo6wwnxgx6ukjhgpqjt.streamlit.app/]

---

## 📊 Dashboard Preview

**Career Path Clustering** — five K-Means segments covering the full workforce, with tenure vs. promotion-recency benchmarking.

![Career Path Clustering Dashboard](Picture1.png)

**Promotion Gap Monitor** — high-gap employee identification by department and job role, with a live threshold slider.

![Promotion Gap Monitor](Picture2.png)

**Retention Opportunity Panel** — engaged-but-stagnating employees, distinct from conventional attrition risks, with suggested actions.

![Retention Opportunity Panel](Picture3.png)

**Managerial Insight Dashboard** — manager tenure vs. career growth gap, and team-level stability signals.

![Managerial Insight Dashboard](Picture4.png)

*The live, interactive version of this dashboard — built in Streamlit with filterable clusters, departments, and a promotion-gap threshold slider — is hosted separately. See the link at the top of this README.*

---

## 🎯 Problem Statement

Palo Alto Networks lacked a data-driven view of career progression patterns, a systematic way to identify employees experiencing promotion stagnation, and an early signal of retention opportunity that surfaces *before* disengagement. Without this, retention actions were generic rather than tailored to an individual's actual career condition.

This project addresses that gap with a **career trajectory intelligence framework**: employees are segmented by how their career is actually moving — not just whether they're at risk of leaving.

---

## 🧩 What the analysis covers

| Module | Purpose |
|---|---|
| **Career Path Clustering** | Segments all 1,470 employees into 5 trajectory types (Fast-Track Performer, Stable Long-Term Contributor, Early-Career Explorer, Promotion-Stalled, High-Risk Stagnation) via K-Means |
| **Promotion Gap Monitor** | Flags Low / Medium / High promotion-gap risk by department and role |
| **Retention Opportunity Panel** | Identifies engaged-but-stagnating active employees (514 flagged as High Opportunity) with suggested interventions |
| **Managerial Insight** | Surfaces manager-continuity risk — the strongest single correlate of attrition found in this dataset (24.9% attrition under frequent manager change vs. 10.8–14.4% elsewhere) |

---

## 🔍 Key findings

- **5 career clusters** identified, from Fast-Track Performers (35% of workforce) to High-Risk Stagnation Profiles (15%)
- **Manager stability**, not promotion timing alone, is the stronger correlate of attrition (correlation of only +0.032 between promotion gap ratio and attrition, vs. a clear split across manager-stability categories)
- **514 active employees (41.7%)** identified as high-priority retention opportunities — engaged, but structurally stagnating
- **49.4% of the workforce** flagged with a high training need relative to tenure

Full methodology, statistical results, and discussion are documented in the research paper included in this repository.

---

## 📁 Repository contents

| File | Description |
|---|---|
| `Career Progression & Promotion Gap Analysis.pbix` | Project brief / problem statement document defining scope, KPIs, and deliverables |
| `PaloAlto_Career_Analytics_Data_File.xlsx` | Cleaned and feature-engineered dataset (1,470 rows × 43 columns) used to build the dashboard |
| `PaloAlto_Research_Paper_Final.pdf` | Full research paper — methodology, results, discussion, and recommendations |
| `Picture1.png` – `Picture4.png` | Dashboard screenshots (Career Clustering, Promotion Gap Monitor, Retention Opportunity, Managerial Insight) |
| `README.md` | This file |

---

## 🛠️ Tech stack

- **Python** — pandas, numpy, scikit-learn (K-Means clustering, StandardScaler)
- **Streamlit + Plotly** — interactive live dashboard (hosted separately — see link above)
- **Power BI** — enterprise dashboard build (DAX measures, Power Query cleaning, 4-page report)
- **Excel / openpyxl** — data preparation and export

---

## 📈 Data pipeline (summary)

1. **Clean** — 1,470 rows, 31 native HR fields; 0 duplicates, 0 missing values confirmed; nothing dropped.
2. **Engineer** — 4 tenure-relative ratios: Promotion Gap Ratio, Role Stagnation Index, Training Intensity Score, Manager Stability Indicator.
3. **Cluster** — K-Means (k=5) on standardized career features → `CareerCluster`.
4. **Score** — rule-based Promotion Gap Score, Retention Opportunity Index, Training Need Indicator, Manager Stability Impact.
5. **Deploy** — Power BI-ready `.xlsx` export and a companion Streamlit app for live exploration.

---

## 👤 Author

**Hemant Sharma**
Data Analytics Intern — **Unified Mentor**
July 2026
