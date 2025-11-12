
# 📊 Marketing Campaign Analytics & ROI Prediction Project

## 🎯 Overview
This project simulates a real-world marketing analytics pipeline integrating multiple data sources (Ads, CRM, and Website Traffic) to calculate marketing KPIs, analyze performance, identify customer patterns, and predict ROI using machine learning.

---

## 🧱 Project Workflow

### 1. Data Simulation & Integration
- Created three datasets: `ads_performance.csv`, `crm_customers.csv`, and `website_traffic.csv`.
- Joined datasets into a unified marketing table.

### 2. Data Cleaning & Validation
- Removed duplicates, handled missing values, corrected data types.
- Addressed outliers, invalid dates, and inconsistent text values.

### 3. KPI Engineering
- Calculated critical metrics:
  - **CTR (Click-Through Rate)** = Clicks / Impressions
  - **CPC (Cost Per Click)** = Spend / Clicks
  - **Conversion Rate** = Conversions / Clicks
  - **Engagement Score** = Weighted metric from session activity
  - **ROI (Return on Investment)** = (Revenue - Spend) / Spend

### 4. Visualization & Insights
- Built exploratory and comparative visuals:
  - ROI by Channel, Region, and Customer Segment
  - ROI Trends and Outlier Analysis
- Identified high-performing campaigns and low-efficiency areas.

### 5. Machine Learning
- Applied **KMeans Clustering** to segment campaigns based on KPIs.
- Trained a **Random Forest Regressor** to predict ROI.
- Evaluated feature importance to identify key ROI drivers.

### 6. Business Storytelling
Converted findings into actionable insights with visualization-backed narratives and recommendations.

---

## 🧠 Tools & Technologies
- **Python (Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn)**
- **Jupyter Notebooks**
- **Power BI / Streamlit** for dashboard visualization
- **GitHub / Markdown** for documentation

---

## 💼 Business Impact

| Impact Area | Description |
|--------------|--------------|
| **Marketing Optimization** | Identified top-performing campaigns and regions, enabling targeted budget reallocation. |
| **Cost Efficiency** | Highlighted channels with high CPC but low ROI, reducing wasted ad spend. |
| **Customer Insights** | Clustered customers by engagement and ROI contribution for smarter retargeting. |
| **Predictive Power** | Machine learning model provided ROI predictions to guide future campaign strategy. |
| **Data Maturity** | Established a reproducible ETL pipeline for continuous performance tracking. |

---

## 🧩 Deliverables
- Cleaned datasets (`ads_performance.csv`, `crm_customers.csv`, `website_traffic.csv`)
- Unified KPI dataset: `marketing_kpis.csv`
- Visualizations & insights (Power BI or Python)
- ML models (KMeans & Random Forest)
- Final report with recommendations

---

## ⚙️ Requirements

```
python==3.11
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
```
(Optional: Power BI or Streamlit for visualization)

---

## 🧾 Author
**Satish Nepal**  
_Data Scientist | Web Developer_  
