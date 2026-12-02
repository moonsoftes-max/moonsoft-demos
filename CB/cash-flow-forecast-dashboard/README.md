# Cash Flow Forecast Dashboard

**Calc Builder example** · [Live demo](https://demo.moonsoft.es/cash-flow-forecast-dashboard) · [Import instructions](https://demo.moonsoft.es/cash-flow-forecast-dashboard)

12-month forecast from a two-sheet Excel model with three charts.

## Video walkthrough

[Watch the video](https://www.moonsoft.es/assets/videos/extensiones/calcbuilder/t6_cb_video_chart_cash_flow_forecast_dashboard.mp4)

How the example is built, in under two minutes. English audio and subtitles.

## What it calculates

A visitor enters the opening cash, first month sales, growth, gross margin and fixed costs. The dashboard shows:
- **Cash after 12 months** — with the lowest balance reached during the year.
- **Net result and first profitable month** — taken from the monthly detail.
- **Three charts** — monthly sales against costs, the cash balance and net cash flow lines with their data table, and a pie with the cost structure.

## How it’s built

The workbook has two sheets: **Summary** (inputs and results) and **Forecast** (month by month detail). Mappings use cells of the first sheet, and chart ranges can point at any sheet by its name, for example `Forecast!F4:F15`.

The chart `pnl` compares three series (sales, cost of goods and fixed costs), `runway` draws two lines and shows its data table, and `costs` is a pie chart built from two cells of the Summary sheet.

As in the loan example, there is no PHP code: change a formula in Excel, upload the workbook again and the figures and charts follow.

**Charts** require the Calc Builder version that includes the *Charts* screen.

## Files in this folder

- `cash-flow-forecast-dashboard_export.xml`
- `cash_flow_forecast_model.xlsx`
- `screenshots/` – images of the frontend and of the Calc Builder settings

## How to import

1. Open **Components › CalcBuilder › Import** in your Joomla administrator.
2. Upload the `*_export.xml` file of this folder.
3. If the folder contains an `.xlsx` model, upload it in the calculator's Excel settings.
4. Create a menu item of type *CalcBuilder* pointing to the imported calculator.

Full step-by-step instructions with the live result: **https://demo.moonsoft.es/cash-flow-forecast-dashboard**

## Screenshots

![Cash Flow Forecast Dashboard – screenshot](screenshots/cash-flow-forecast-dashboard_fe_result.webp)
*Live result on the frontend*

![Cash Flow Forecast Dashboard – screenshot](screenshots/cash-flow-forecast-dashboard_fe_charts.webp)
*The charts as your visitors see them.*

![Cash Flow Forecast Dashboard – screenshot](screenshots/cash-flow-forecast-dashboard_be_charts.webp)
*The Charts screen: type, data source, labels and data series of each chart.*

![Cash Flow Forecast Dashboard – screenshot](screenshots/cash-flow-forecast-dashboard_be_exitlayout.webp)
*The Exit Layout: each ##chart_name## tag marks where a chart is drawn.*

![Cash Flow Forecast Dashboard – screenshot](screenshots/cash-flow-forecast-dashboard_be_spreadsheet.webp)
*The Spreadsheet screen: the workbook and the moment in which it is calculated.*

![Cash Flow Forecast Dashboard – screenshot](screenshots/cash-flow-forecast-dashboard_be_mapping.webp)
*Input mapping: each variable is written into a cell before the workbook recalculates.*

![Cash Flow Forecast Dashboard – screenshot](screenshots/cash-flow-forecast-dashboard_fe_form.webp)
*The input form, styled with the Form Layout.*

---
Part of [Moonsoft demos](../../README.md) · [moonsoft.es](https://www.moonsoft.es) · [demo.moonsoft.es](https://demo.moonsoft.es)
