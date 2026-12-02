# Monthly Budget Breakdown

**Calc Builder example** · [Live demo](https://demo.moonsoft.es/monthly-budget-breakdown) · [Import instructions](https://demo.moonsoft.es/monthly-budget-breakdown)

Where your income goes, drawn as a doughnut chart.

## Video walkthrough

[Watch the video](https://www.moonsoft.es/assets/videos/extensiones/calcbuilder/t6_cb_video_chart_monthly_budget_breakdown.mp4)

How the example is built, in under two minutes. English audio and subtitles.

## What it calculates

A visitor enters a monthly income and five spending categories. The calculator shows:
- **Money left each month** — income minus all spending.
- **Savings rate** — the share of income that is not spent.
- **Doughnut chart** — one slice per category, plus what is left to save.

## How it’s built

The PHP Code builds two arrays: `$labels` with the category names and `$amounts` with the values.

On the **Charts** screen there is one chart called `budget`, of type *Doughnut*, with *PHP variables* as data source, `labels` as labels and one series whose values are `amounts`.

In the Exit Layout, the tag `##chart_budget##` marks the place where the chart is drawn. Nothing else is needed: no JavaScript and no chart library to install.

**Charts** require the Calc Builder version that includes the *Charts* screen.

## Files in this folder

- `monthly-budget-breakdown_export.xml`
- `screenshots/` – images of the frontend and of the Calc Builder settings

## How to import

1. Open **Components › CalcBuilder › Import** in your Joomla administrator.
2. Upload the `*_export.xml` file of this folder.
3. If the folder contains an `.xlsx` model, upload it in the calculator's Excel settings.
4. Create a menu item of type *CalcBuilder* pointing to the imported calculator.

Full step-by-step instructions with the live result: **https://demo.moonsoft.es/monthly-budget-breakdown**

## Screenshots

![Monthly Budget Breakdown – screenshot](screenshots/monthly-budget-breakdown_fe_result.webp)
*Live result on the frontend*

![Monthly Budget Breakdown – screenshot](screenshots/monthly-budget-breakdown_fe_charts.webp)
*The charts as your visitors see them.*

![Monthly Budget Breakdown – screenshot](screenshots/monthly-budget-breakdown_be_charts.webp)
*The Charts screen: type, data source, labels and data series of each chart.*

![Monthly Budget Breakdown – screenshot](screenshots/monthly-budget-breakdown_be_exitlayout.webp)
*The Exit Layout: each ##chart_name## tag marks where a chart is drawn.*

![Monthly Budget Breakdown – screenshot](screenshots/monthly-budget-breakdown_be_phpcode.webp)
*The PHP Code, which prepares the figures and the arrays used by the charts.*

![Monthly Budget Breakdown – screenshot](screenshots/monthly-budget-breakdown_fe_form.webp)
*The input form, styled with the Form Layout.*

---
Part of [Moonsoft demos](../../README.md) · [moonsoft.es](https://www.moonsoft.es) · [demo.moonsoft.es](https://demo.moonsoft.es)
