# Electric vs Petrol Car Cost

**Calc Builder example** · [Live demo](https://demo.moonsoft.es/electric-vs-petrol-car-cost) · [Import instructions](https://demo.moonsoft.es/electric-vs-petrol-car-cost)

Total cost of ownership: break-even line, stacked cost breakdown, CO2 chart and PDF report.

## Video walkthrough

[Watch the video](https://www.moonsoft.es/assets/videos/extensiones/calcbuilder/t6_cb_video_chart_electric_vs_petrol_car_cost.mp4)

How the example is built, in under two minutes. English audio and subtitles.

## What it calculates

A visitor picks a car size, the yearly distance, the years of ownership and the energy prices. The report shows:
- **Cheaper option and saving** — total cost of ownership with the resale value deducted.
- **Break-even point** — the year in which the cumulative spend of the electric car drops below the petrol one.
- **Three charts** — cumulative spending lines, a stacked cost breakdown with its table and a CO2 comparison.
- **PDF report** — the visitor can download the result as a PDF, charts included.

## How it’s built

The form mixes radio buttons, option lists and number fields. The PHP Code holds a small catalogue of typical figures for each car size and fills the arrays used by the charts inside a loop, so the number of points follows the years chosen.

`cumulative` is a line chart with two series. `breakdown` is a bar chart with *Stacked series* and *Also show the data table* enabled. `emissions` is a simple bar chart.

The *PDF* button is enabled: the same charts are drawn in the PDF document, with no extra configuration.

**Charts** require the Calc Builder version that includes the *Charts* screen.

## Files in this folder

- `electric-vs-petrol-car-cost_export.xml`
- `screenshots/` – images of the frontend and of the Calc Builder settings

## How to import

1. Open **Components › CalcBuilder › Import** in your Joomla administrator.
2. Upload the `*_export.xml` file of this folder.
3. If the folder contains an `.xlsx` model, upload it in the calculator's Excel settings.
4. Create a menu item of type *CalcBuilder* pointing to the imported calculator.

Full step-by-step instructions with the live result: **https://demo.moonsoft.es/electric-vs-petrol-car-cost**

## Screenshots

![Electric vs Petrol Car Cost – screenshot](screenshots/electric-vs-petrol-car-cost_fe_result.webp)
*Live result on the frontend*

![Electric vs Petrol Car Cost – screenshot](screenshots/electric-vs-petrol-car-cost_fe_charts.webp)
*The charts as your visitors see them.*

![Electric vs Petrol Car Cost – screenshot](screenshots/electric-vs-petrol-car-cost_be_charts.webp)
*The Charts screen: type, data source, labels and data series of each chart.*

![Electric vs Petrol Car Cost – screenshot](screenshots/electric-vs-petrol-car-cost_be_exitlayout.webp)
*The Exit Layout: each ##chart_name## tag marks where a chart is drawn.*

![Electric vs Petrol Car Cost – screenshot](screenshots/electric-vs-petrol-car-cost_be_phpcode.webp)
*The PHP Code, which prepares the figures and the arrays used by the charts.*

![Electric vs Petrol Car Cost – screenshot](screenshots/electric-vs-petrol-car-cost_fe_form.webp)
*The input form, styled with the Form Layout.*

---
Part of [Moonsoft demos](../../README.md) · [moonsoft.es](https://www.moonsoft.es) · [demo.moonsoft.es](https://demo.moonsoft.es)
