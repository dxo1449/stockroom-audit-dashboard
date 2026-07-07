# IT Stockroom Audit Dashboard

An inventory health dashboard built in Excel (with formula-driven KPIs and native charts), designed to plug straight into Power BI for an interactive version. Simulates a 150-device stockroom across 4 locations and 7 departments — the same kind of reconciliation and reporting an ITAM/stockroom audit requires.

## What it shows

- **Total Assets, Assigned, Available, In Repair, Missing** — live counts via `COUNTIF`, not hardcoded
- **Total Inventory Value** — `SUM` across the asset list
- **Overdue Refresh count** — flags any device assigned longer than the 4-year refresh cycle
- **Assets by Status** (bar chart)
- **Assets by Category** (bar chart) — laptops, monitors, phones, docking stations, keyboards, headsets
- **Assets by Department** (pie chart)

Everything on the Dashboard tab is a formula referencing the `Inventory` tab — change a device's status or assignment date on `Inventory` and every KPI and chart updates automatically. No pivot table setup required to see it work, though the data is pivot/Power-BI ready as-is.

## Files

```
stockroom-audit-dashboard/
├── Stockroom_Audit_Dashboard.xlsx   # Inventory data + formula KPIs + charts
├── inventory_data.csv                # Same data, flat CSV (for Power BI import)
└── README.md
```

## How to open

Just open `Stockroom_Audit_Dashboard.xlsx` in Excel — the **Dashboard** tab is first, the raw data is on the **Inventory** tab.

## Turning this into a Power BI dashboard

Power BI files (`.pbix`) are a binary format built inside the Power BI Desktop app itself — they can't be generated from a script, so this step is done by hand in the app (10–15 minutes):

1. Install **Power BI Desktop** (free, Microsoft Store on Windows; Mac users can use Power BI in a Windows VM or use the Excel dashboard as the deliverable instead — see note below).
2. Open Power BI Desktop → **Get Data** → **Excel workbook** → select `Stockroom_Audit_Dashboard.xlsx` → check the **Inventory** table → **Load**.
3. On the report canvas, build these visuals (drag fields from the right-hand pane):
   - **Card** visuals for Total Assets, Overdue Refresh count (drag `Asset Tag` → Count)
   - **Stacked bar chart**: Axis = `Status`, Value = Count of `Asset Tag`
   - **Bar chart**: Axis = `Category`, Value = Count of `Asset Tag`
   - **Pie chart**: Legend = `Department`, Value = Count of `Asset Tag`
   - **Table**: `Asset Tag`, `Device`, `Assigned To`, `Refresh Status` filtered to `Refresh Status = Overdue`
4. **File → Save As** → `ITAM_Dashboard.pbix`.
5. Add a `screenshots/` folder to the repo with 1–2 PNG exports of the finished report (**File → Export → PDF**, or a screenshot) so it renders visually on GitHub even though `.pbix` files don't preview in the browser.

**Note:** If you don't have access to Power BI Desktop, the Excel dashboard alone is a complete, legitimate deliverable — it has the same KPIs and charts, just built with Excel formulas instead of DAX. Say so plainly in interviews: "I built the reporting logic in Excel and mapped out how I'd extend it into Power BI." That's an honest, still-impressive answer.

## Why this exists

Reconciling physical inventory against system-of-record data, and reporting on inventory health (missing devices, refresh cycles, assets by department) is called out directly in the job description under stockroom audits and reporting. This project demonstrates that reporting workflow end-to-end using tools (Excel/Power BI) that are standard in almost every corporate IT environment.

---
Built by Dalmar Osman as part of hands-on prep for IT Asset Management / stockroom operations roles.
