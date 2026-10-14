# AI Decision Support for ERP/MES Production Data (Capstone)

## What this project is
Prototype decision-support layer for ERP + MES style production data:
- Computes KPIs (OEE, downtime, scrap rate, cycle time, throughput)
- Detects anomalies (IsolationForest)
- Predicts high downtime risk for the next shift (RandomForest)
- Provides an Alerts Center with an action queue and downtime-reason Pareto

## Tech stack
- Python, pandas, scikit-learn
- SQLite (capstone_demo.db)
- Streamlit dashboard

## How to run (Windows)
```powershell
cd C:\capstone-ai-erp-mes
.venv\Scripts\Activate.ps1
streamlit run dashboard\streamlit_app.py