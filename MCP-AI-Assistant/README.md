# Asking a Power BI Model Questions in Plain English (Power BI Modeling MCP + Claude)

A hands-on project testing whether an AI assistant can answer business questions directly from a Power BI semantic model, using Microsoft's **Power BI Modeling MCP server**, and whether those answers can be trusted.

I connected Claude to a live Power BI Desktop model through MCP, asked eight business questions in plain English, and checked every answer against my own Power BI report. **All 8 answers matched.**

---

## Why this project

Model Context Protocol (MCP) lets an AI assistant use tools instead of guessing. With the Power BI Modeling MCP server, the assistant can read a semantic model, run DAX queries against it, and edit model metadata such as measure descriptions and formats.

I wanted to find out three things:

1. Can it turn a plain-English question into a correct DAX query?
2. What can it change safely, and what breaks?
3. Where does it stop, and what still needs a human in Power BI Desktop?

## Setup

| Part | What I used |
|---|---|
| Report | `DrinkNova_dashboard_AI.pbix`, a working copy of my DrinkNova beverage sales dashboard |
| Data | Excel sample data: 6,113 shipments, Feb 2023–Feb 2024, 22 products, 8 categories, 25 salespeople, 6 countries |
| Model | Tables `shipments`, `products`, `people`, `locations`, `calendar`, a measure table with 16 measures, and a field parameter (`Measure Selector`) |
| MCP server | Power BI Modeling MCP, connected to the local Power BI Desktop instance |
| Assistant | Claude, calling the MCP tools |

**Connection flow:** list the local Power BI Desktop instances → connect to the open model → run DAX with the query tool.

## Step 1: Documenting the model

Before asking questions, I used MCP to make the model easier to understand:

- Added a **description to all 16 measures**. For example, `LBS` is documented as *Low-Box Shipments: shipments with fewer than 50 boxes*.
- Fixed two **format strings**: the previous-month cost measure is shown in €, and Profit Target as `0%`.
- Ran a check query to confirm that the totals didn't change. Total Sales stayed at €34,042,511.25 and Profit % at 60.3%.

Descriptions matter because they are what an AI (or a new colleague) reads to understand what a measure means.

## Step 2: Eight business questions

Every answer came from a DAX query that Claude wrote and ran against the model. I then checked each one against the report.

| # | Question | Answer from the model | Check |
|---|---|---|---|
| 1 | Switch to the Product View bookmark and show the top 5 products by total sales | Pineapple Punch €2.11M, Virgin Mojito €2.03M, Apple Cider €1.98M, Hot Chocolate €1.84M, Masala Chai €1.83M | ✅ |
| 2 | Which products have the highest and lowest profit %? | Highest: Virgin Mojito 87.1%, Peach Iced Tea 84.4%, Sparkling Water 79.5%. Lowest: Strawberry Fizz 17.4%, Orange Mojito 26.7%, Mango Juice 27.2% | ✅ |
| 3 | Which products have high sales but low profit margins? | Mint Cooler (€1.61M at 38.7%), Vanilla Shake (€1.82M at 55.6%), Pineapple Punch (€2.11M at 57.3%) | ✅ |
| 4 | Compare sales and profitability across Germany, India and France | France €5.73M at 58.6%, India €5.70M at 62.4%, Germany €5.65M at 61.4% | ✅ |
| 5 | Which category contributes most to sales and profit? | Fizzy leads sales (€5.82M); Tea leads profit (€3.89M at 72.9%) | ✅ |
| 6 | Which salesperson generates the highest profit, and at what margin? | Kelci Walkden: €988,320 at 65.1% | ✅ |
| 7 | Which salespeople have rising sales but falling margins? | Van Tuxwell, Gunar Cockshoot, Marney O'Breen, Barr Faughny | ✅ |
| 8 | Switch to the Salesman View bookmark and show the top 5 salespeople by sales | Kelci Walkden, Rafaelita Blaksland, Husein Augar, Dotty Strutley, Oby Sorrel | ✅ |

**Definitions the assistant had to choose:**
- **Q3:** "High sales" means above the average product (€1.55M). "Low margin" means below the overall margin of 60.3%.
- **Q7:** compares Mar–Aug 2023 with Sep 2023–Feb 2024, two six-month periods. The data starts in Feb 2023, so that month is left out.

These are business choices, not facts in the data. A good analyst, human or AI, should state them openly.

All the queries are in [`queries.dax`](queries.dax).

## What I learned

**1. MCP works on the semantic model, not the report.**
The two "switch to the bookmark" questions show the limit. MCP can't click a bookmark, open a page or change a visual. It answered the data part of each question, and I compared that with the bookmarked view myself.

**2. Renaming through MCP can break the report.**
In an earlier attempt, I renamed the measure table and two measures through MCP. The model updated its own references, but the report visuals still pointed to the old names, and the KPI cards showed errors. Renaming the objects back didn't fix it. I had to discard the file and start again from a clean copy.
**Rule I now follow:** rename in Power BI Desktop. Use MCP for descriptions, format strings, queries and checks.

**3. Desktop doesn't always refresh after outside edits.**
The descriptions were saved in the model, which I confirmed by reading them back through MCP, but the hover tooltips didn't show them until I checked Model view → Properties or reopened the file.

**4. Check every answer.**
I checked all eight results against the report before trusting them. With the measures documented and clear definitions stated, the answers matched every time.

## How to repeat this

1. Open a **copy** of your `.pbix` in Power BI Desktop, never the original.
2. Set up the Power BI Modeling MCP server and connect your AI assistant to it.
3. Ask the assistant to list the local instances and connect to your model.
4. Start read-only: run a check query on your key totals.
5. Add measure descriptions, then ask your business questions.
6. Check each answer against your report, and save the file only when you're happy with it.

## Skills shown

Power BI semantic modelling · DAX (`SUMMARIZECOLUMNS`, `TOPN`, `CALCULATE` with date filters) · model documentation · AI-assisted analytics with MCP · checking answers against the report

---

*Author: Shashank Raman · Senior Data Analyst · Erlangen, Germany*
