# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Power BI Development Rules

- Always use `clusteredBarChart` for bar charts in PBIR format. Never use `stackedBarChart` — it causes CustomVisualNotFound errors.
- When editing TMDL files, keep simple DAX expressions on a single line, and complex ones on multiple lines with logical structure. Multi-line VAR/RETURN syntax gets stripped by the TMDL parser.
- For drillthrough pages, the working config requires `howCreated` property and `pageBinding` with `fieldExpr`. Do not use `isDrillthrough` schema.
- When working with Power BI visuals, always verify the visual type string against known valid types: clusteredBarChart, clusteredColumnChart, donutChart, lineChart, pieChart, etc. Never guess visual type names.
- When asked to add DAX measures, use RANKX for ranking/top-N scenarios (not TOPN filtering). For percentage-of-parent calculations, confirm the exact DAX pattern with the user before implementing if unsure.
- When working with Power BI files, always edit TMDL/PBIR files directly. Never suggest manual Power BI Desktop UI steps unless the operation is genuinely impossible via file edits.

## Environment Notes

- This is a Windows environment. LibreOffice is not available. Do not attempt PDF/thumbnail generation via LibreOffice. For PowerPoint QA, use text extraction or code-based review instead.

## Project Overview

Power BI case study project for ABC Inc. — a BI assessment demonstrating executive-level reporting, data storytelling, and Power BI design. The deliverable is an interactive Power BI solution analyzing sales performance vs. budget across products and territories.

## Key Files

- `CTC_CaseStudy_WillXu.pbix` — Compiled Power BI Desktop file (open this to view/interact with the report)
- `CTC_CaseStudy_WillXu.pbip` — Project manifest for git-integrated development
- `CTC_PowerBI_CaseStudy.xlsx` — Source data (all raw data sheets)
- `CTC Power BI Case Study.pdf` — Requirements document and case study brief

## Project Structure

The project uses Power BI's **PBIP (git-integrated) format**, which decomposes the .pbix into text-editable files:

- **SemanticModel/** — Data model in TMDL (Tabular Model Definition Language)
  - `definition/tables/*.tmdl` — Table definitions with M (Power Query) ETL and column metadata
  - `definition/model.tmdl` — Model-level config (culture, data source references)
  - `definition/database.tmdl` — Compatibility level (1600)
- **Report/** — Report/visual definitions
  - `definition/pages/*/page.json` — Individual report page layouts and visual configurations
  - `definition/report.json` — Report-level settings and theme references

## Data Model

Star schema with:

- **Fact tables**: Sales, Budget
- **Dimension tables**: Customers, Products, Calendar, Territory, BudgetPeriod, dimProductCategory, dimProductSubCategory
- Key columns use `Key` suffix (e.g., `ProductKey`, `CustomerKey`)
- All tables use import mode, sourced from the Excel workbook via M transformations

## Working with This Project

- **Open in Power BI Desktop**: Use the `.pbix` file, or load from `.pbip` for developer mode
- **Edit semantic model**: Modify `.tmdl` files directly — they are text-based and version-control friendly
- **Edit report visuals**: Modify `page.json` files in the Report directory
- **Data refresh**: Data loads from `CTC_PowerBI_CaseStudy.xlsx`; refresh in Power BI Desktop
- **No CLI build/test/lint**: Validation is done visually in Power BI Desktop and through DAX/M formula checking

## Conventions

- Dimension tables prefixed with `dim` (e.g., `dimProductCategory`) or PascalCase (e.g., `Customers`)
- M queries use `Table.PromoteHeaders()` and `Table.TransformColumnTypes()` for ETL
- Localization set to en-CA
- `.pbi/localSettings.json` and cache files are git-ignored
