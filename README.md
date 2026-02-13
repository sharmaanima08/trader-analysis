# Trader Behavior Analysis and Dashboard

## Overview
This repository contains analysis, predictive modeling, and dashboards for trader behavior based on market sentiment and trade data.

---

## Folder Structure

- `01_Data_Analysis/` → Jupyter notebook with exploratory data analysis (EDA), outliers, visualizations, and sentiment analysis.  
- `02_Machine_Learning/` → Jupyter notebook with predictive modeling for next-day profitability using sentiment + trader behavior features.  
- `03_Dashboard/` → Interactive dashboard files (Streamlit `dashboard.py` or Power BI `.pbix`).  
- `04_Insights_PPT/` → PowerPoint presentation summarizing findings and actionable insights.  
- `05_Data/` → Raw and cleaned datasets (optional).

---

## How to Run

1. **Data Analysis**  
   - Open `analysis.ipynb` in Jupyter Notebook.  
   - Run all cells to see charts, tables, and insights.

2. **Machine Learning**  
   - Open `ml_model.ipynb` in Jupyter Notebook.  
   - Run all cells to train the model and see predictions.

3. **Dashboard**  
   - **Streamlit:**  
     ```bash
     streamlit run dashboard.py
     ```  
   - **Power BI:** Open `.pbix` in Power BI Desktop.

---

## Key Findings

- Traders behave differently under Fear vs Greed regimes.  
- Trade size and frequency strongly affect profitability.  
- Top traders dominate market activity.  
- Sentiment-driven strategies can help optimize risk and trade decisions.

---

## Tools Used

- Python (Pandas, NumPy, Matplotlib, Seaborn, Plotly, Scikit-learn, Streamlit)  
- Power BI Desktop  
- Jupyter Notebook  
- Microsoft PowerPoint
