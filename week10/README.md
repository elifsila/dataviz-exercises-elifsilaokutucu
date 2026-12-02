# Lecture 10 — Filters & Interactivity

**Live app:** https://dataviz-exercises-elifsilaokutucu-week10.streamlit.app

Deployed on Streamlit Community Cloud from this repo (`week10/lecture10_exercise.py`).

## What I added — KPI row above the charts
- **Total CO2 in the last year** of the selected range (sum across the selected countries)
- **% change** from the first to the last selected year, with a delta vs. all countries in the dataset over the same years — `delta_color="inverse"`, so a smaller increase (or a decrease) shows green
- **Highest emitter** in the last selected year, with its emissions

All KPIs react to the chained filters (region → countries) and the year slider. They always use total CO2 (Mt), independent of the metric toggle, because per-capita values cannot be summed across countries.

Also replaced the deprecated `use_container_width=True` with `width='stretch'`.

## Screenshots

**Default view — KPI row** (Australia, Brazil, Canada · 2000–2022)
![Default KPIs](screenshots/01_default_kpis.png)

**Default view — charts**
![Default charts](screenshots/02_default_charts.png)

**Chained filter — Europe, 2010–2022:** KPIs and charts update to the selection
![Europe filter](screenshots/03_europe_filter.png)

**Empty selection is handled** with `st.warning()` + `st.stop()` instead of empty charts
![Empty selection warning](screenshots/04_empty_selection_warning.png)

**Deployment settings on Streamlit Community Cloud**
![Deploy settings](screenshots/05_deploy_settings.png)