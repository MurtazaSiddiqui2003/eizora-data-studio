# Eizora Data Studio

**Understand your data. Discover what matters.**

Eizora Data Studio is a browser-based data analysis workspace for importing, cleaning, exploring, visualizing, and reporting on real datasets.

## Product principles

- Real data processing, not simulated dashboards.
- Local-first by default: user files stay in the browser unless the user explicitly exports or connects a service.
- Useful without paid APIs or AI services.
- Progressive complexity: approachable for business owners, capable enough for analysts.
- Transparent analysis: show how metrics and conclusions were calculated.

## MVP

1. **Data import** — CSV, XLSX, and JSON.
2. **Data explorer** — table preview, column types, row counts, and dataset profile.
3. **Data cleaning** — missing values, duplicates, type conversion, rename columns, and filtering.
4. **Analysis** — descriptive statistics, grouped summaries, trends, and correlations where appropriate.
5. **Visualization** — configurable charts based on actual dataset columns.
6. **Dashboard workspace** — arrange and save charts and KPI summaries.
7. **Export** — cleaned CSV and shareable report outputs.

## Initial validation workflow

Use a real e-commerce orders export:

1. Import the file.
2. Inspect its columns, quality, and date/number types.
3. Clean duplicates and missing or malformed values.
4. Calculate revenue, order count, average order value, and product performance only when the required fields exist.
5. Build a monthly performance chart.
6. Export the cleaned dataset and analysis.

The app must never invent missing business metrics. It should explain when a metric cannot be calculated from the available columns.

## Proposed technology

- Next.js + TypeScript
- Tailwind CSS
- DuckDB-WASM for analytical queries where suitable
- SheetJS for spreadsheet import
- Recharts for visualizations
- IndexedDB for local project persistence

Technology choices may be adjusted after validating browser compatibility and bundle size.

## Non-goals for the first release

- No fake/sample business dashboards presented as user data.
- No mandatory accounts or cloud database.
- No paid AI API dependency.
- No attempt to replace all of Excel or Power BI.
- No complex integrations before the core import-to-insight workflow works.

## Development milestones

- [ ] Product shell and responsive workspace
- [ ] CSV/XLSX/JSON import and parsing
- [ ] Data preview and dataset profiling
- [ ] Cleaning operations with preview and undo
- [ ] Analysis engine and metric validation
- [ ] Chart builder
- [ ] Save and reopen local projects
- [ ] Export and end-to-end testing

---

Built by **Eizora Labs**.
