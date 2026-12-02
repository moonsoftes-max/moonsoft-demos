# Appliance Energy Cost Ranking

**Calc Builder example** · [Live demo](https://demo.moonsoft.es/appliance-energy-cost-ranking) · [Import instructions](https://demo.moonsoft.es/appliance-energy-cost-ranking)

Yearly electricity cost per appliance, ranked in a horizontal bar chart with its data table.

## Video walkthrough

[Watch the video](https://www.moonsoft.es/assets/videos/extensiones/calcbuilder/t6_cb_video_chart_appliance_energy_cost_ranking.mp4)

How the example is built, in under two minutes. English audio and subtitles.

## What it calculates

A visitor enters the electricity price and the daily hours of use of six appliances. The calculator shows:
- **Yearly and monthly cost** — of all the appliances together.
- **Biggest consumer** — the appliance that costs the most.
- **Ranking chart** — horizontal bars sorted from the most to the least expensive, followed by the same figures in a table.

## How it’s built

The PHP Code computes the cost of each appliance, sorts the list and splits it into two arrays: `$names` and `$costs`. Because the arrays are sorted in PHP, the chart is always a ranking.

The chart `ranking` is of type *Horizontal bars*, which is the best choice for long category names. The option *Also show the data table* is enabled, so the exact figures appear under the chart.

It also has a custom series colour that matches the design of the calculator.

**Charts** require the Calc Builder version that includes the *Charts* screen.

## Files in this folder

- `appliance-energy-cost-ranking_export.xml`
- `screenshots/` – images of the frontend and of the Calc Builder settings

## How to import

1. Open **Components › CalcBuilder › Import** in your Joomla administrator.
2. Upload the `*_export.xml` file of this folder.
3. If the folder contains an `.xlsx` model, upload it in the calculator's Excel settings.
4. Create a menu item of type *CalcBuilder* pointing to the imported calculator.

Full step-by-step instructions with the live result: **https://demo.moonsoft.es/appliance-energy-cost-ranking**

## Screenshots

![Appliance Energy Cost Ranking – screenshot](screenshots/appliance-energy-cost-ranking_fe_result.webp)
*Live result on the frontend*

![Appliance Energy Cost Ranking – screenshot](screenshots/appliance-energy-cost-ranking_fe_charts.webp)
*The charts as your visitors see them.*

![Appliance Energy Cost Ranking – screenshot](screenshots/appliance-energy-cost-ranking_be_charts.webp)
*The Charts screen: type, data source, labels and data series of each chart.*

![Appliance Energy Cost Ranking – screenshot](screenshots/appliance-energy-cost-ranking_be_exitlayout.webp)
*The Exit Layout: each ##chart_name## tag marks where a chart is drawn.*

![Appliance Energy Cost Ranking – screenshot](screenshots/appliance-energy-cost-ranking_be_phpcode.webp)
*The PHP Code, which prepares the figures and the arrays used by the charts.*

![Appliance Energy Cost Ranking – screenshot](screenshots/appliance-energy-cost-ranking_fe_form.webp)
*The input form, styled with the Form Layout.*

---
Part of [Moonsoft demos](../../README.md) · [moonsoft.es](https://www.moonsoft.es) · [demo.moonsoft.es](https://demo.moonsoft.es)
