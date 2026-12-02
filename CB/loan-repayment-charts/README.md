# Loan Repayment Charts

**Calc Builder example** · [Live demo](https://demo.moonsoft.es/loan-repayment-charts) · [Import instructions](https://demo.moonsoft.es/loan-repayment-charts)

Excel-powered loan: balance curve and yearly principal vs interest, without PHP.

## Video walkthrough

[Watch the video](https://www.moonsoft.es/assets/videos/extensiones/calcbuilder/t6_cb_video_chart_loan_repayment_charts.mp4)

How the example is built, in under two minutes. English audio and subtitles.

## What it calculates

A visitor enters the amount, the interest rate and the term. The workbook returns:
- **Monthly payment, total repaid and total interest** — plus the share of interest.
- **Line chart** — how the outstanding balance goes down year after year.
- **Stacked bar chart** — how each year's payments are divided between principal and interest.

## How it’s built

There is **no PHP code**. The **Spreadsheet** screen holds the workbook, three input mappings (cells `B3` to `B5`) and four output mappings (cells `B7` to `B10`).

Both charts use *Spreadsheet cells* as data source, so they point straight at the yearly table: labels in `Loan!A14:A43` and values in columns B, C and D. They are read after the workbook has been recalculated.

The table reserves 30 rows. For shorter loans the remaining cells are empty, and Calc Builder ignores empty cells at the end of a range: the chart gets exactly one point per year.

**Charts** require the Calc Builder version that includes the *Charts* screen.

## Files in this folder

- `loan-repayment-charts_export.xml`
- `loan_repayment_chart_model.xlsx`
- `screenshots/` – images of the frontend and of the Calc Builder settings

## How to import

1. Open **Components › CalcBuilder › Import** in your Joomla administrator.
2. Upload the `*_export.xml` file of this folder.
3. If the folder contains an `.xlsx` model, upload it in the calculator's Excel settings.
4. Create a menu item of type *CalcBuilder* pointing to the imported calculator.

Full step-by-step instructions with the live result: **https://demo.moonsoft.es/loan-repayment-charts**

## Screenshots

![Loan Repayment Charts – screenshot](screenshots/loan-repayment-charts_fe_result.webp)
*Live result on the frontend*

![Loan Repayment Charts – screenshot](screenshots/loan-repayment-charts_fe_charts.webp)
*The charts as your visitors see them.*

![Loan Repayment Charts – screenshot](screenshots/loan-repayment-charts_be_charts.webp)
*The Charts screen: type, data source, labels and data series of each chart.*

![Loan Repayment Charts – screenshot](screenshots/loan-repayment-charts_be_exitlayout.webp)
*The Exit Layout: each ##chart_name## tag marks where a chart is drawn.*

![Loan Repayment Charts – screenshot](screenshots/loan-repayment-charts_be_spreadsheet.webp)
*The Spreadsheet screen: the workbook and the moment in which it is calculated.*

![Loan Repayment Charts – screenshot](screenshots/loan-repayment-charts_be_mapping.webp)
*Input mapping: each variable is written into a cell before the workbook recalculates.*

![Loan Repayment Charts – screenshot](screenshots/loan-repayment-charts_fe_form.webp)
*The input form, styled with the Form Layout.*

---
Part of [Moonsoft demos](../../README.md) · [moonsoft.es](https://www.moonsoft.es) · [demo.moonsoft.es](https://demo.moonsoft.es)
